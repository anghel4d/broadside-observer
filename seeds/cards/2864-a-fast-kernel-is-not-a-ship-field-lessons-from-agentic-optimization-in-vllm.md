---
title: "A Fast Kernel Is Not a Ship: Field Lessons from Agentic Optimization in vLLM"
authors:
  - "Jin Huang"
  - "Shuai Zhang"
  - "Jiading Gai"
  - "Vihang Patil"
  - "Kailash Budhathoki"
  - "Ashish Khetan"
  - "Onkar Dabeer"
year: 2026
venue: "arXiv preprint, cs.DC, v1 (the PDF stamp and the abs page read 20 Aug 2026; first announced in the Fri 11 Dec 2026 listing); Amazon Web Services"
arxiv: "2612.15505"
doi: null
source: "https://arxiv.org/abs/2612.15505"
version_reviewed: "arXiv v1 PDF read 2026-12-12: abstract, introduction and contributions, 2 (application, users, deployment status), 3 (conjunctive acceptance, Eq. 1, three failure causes), 4.1–4.4 (six mechanisms, loop, agent roles, control plane, Figure 1), 5 (Table 1 PRs, rejection ledger, measurement policy, cost and payoff, Figure 2), 6 (guardrails priced by yield, lessons L1–L5) and 7 (limitations). Appendix tables 2–3, the per-campaign cost breakdown (C) and the ablation appendix (D) were read only as quoted in the body"
topics:
  - "agent-harness-runtime"
  - "autoresearch-experiment-selection"
  - "agent-failure-localization"
  - "agentic-llm-serving"
  - "gpu-kernels"
seed_rank: 2864
seed_batch: "frontier-2026-12-12"
reviewed: "2026-12-12"
pool: "agents"
relevance_score: 8
lineage: agent-harness-runtime
cites:
  - title: "KernelBench: Can LLMs Write Efficient GPU Kernels?"
    url: "https://arxiv.org/abs/2502.10517"
    year: 2025
    arxiv: "2502.10517"
    doi: null
  - title: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: null
  - title: "Language Model Harnesses are Compositional Generalizers (blog post, July 2026)"
    url: "https://alexzhang13.github.io/blog/2026/harness/"
    year: 2026
    arxiv: null
    doi: null
  - title: "Faith and Fate: Limits of Transformers on Compositionality"
    url: "https://arxiv.org/abs/2305.18654"
    year: 2023
    arxiv: "2305.18654"
    doi: null
see:
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "2706-language-model-harnesses-can-be-compositional-generalizers"
  - "1021-a-contract-grade-verifier-for-llm-generated-gpu-kernels"
  - "2849-six-pitfalls-in-measuring-the-cost-of-coding-agents-evidence-from-a-cross-provider-study-of-code-mode"
---

# A Fast Kernel Is Not a Ship: Field Lessons from Agentic Optimization in vLLM

## One-sentence takeaway

AMMO is an AWS loop built on top of Claude Code (also ported to Codex) that turns GPU-kernel ideas into deployment-measured vLLM changes. A candidate ships only if it passes a conjunctive, machine-checkable gate: kernel correct, full model still correct, the kernel actually dispatches on the compiled CUDA-graph path, and the end-to-end metric beats the incumbent by a set threshold. Isolated kernel speedup is deliberately not a term. Four campaigns produced four public vLLM PRs, none merged, with end-to-end gains of 1.7% to 35.4%. The rejection ledger shows that isolated speedup does not track realized value.

## Why it matters here

This is the field report Broadside's autoresearch and harness notes have been missing: a long-horizon engineering agent judged on a terminal system metric, not on a local proxy. The design rules carry over to any Broadside agent loop that edits engine or serving code. Keep the contract, incumbent, attempts and obligations in external state, not in context. Make progression depend on artifacts and hooks, not on what the agent says. Keep a dated rejection ledger so dead ends stay dead. Price each guardrail by what it actually catches. It pairs with 1021 (a verifier that rejects kernels KernelBench-style allclose accepts) at the "is the kernel right" level, and with 2849 at the "what did it cost" level. 2706 (Zhang, Chakraborty and Khattab) is the arXiv version of the harness-as-composition argument the paper builds on; the paper cites its July 2026 blog post. These bridges are this card's reading.

## Key ideas

- **Ship condition (Eq. 1).** A candidate c is promoted only if P^ker_correct ∧ P^sys_correct ∧ P^sys_dispatch ∧ P^sys_speedup holds under the fixed deployment contract D and against the incumbent I_t. No term compensates for another. A fast kernel is an input to candidate selection and Amdahl projection, never a promotion requirement. Failed candidates are kept on file, so a later round can tell "untried" from "measured dead end".
- **Three failure causes from early, less structured campaigns.** (1) Proxy drift and self-confirmation: a fast kernel won on a path that never dispatched, backed by tests that only checked the code against its own assumptions. (2) Instruction dilution as context grows. (3) Production-parity pressure: worktree benchmarks quietly picked up the wrong build. Six mechanisms answer them: one objective, empirical grounding, separated judgment, non-discretionary progression, external memory (immutable target manifest, round-scoped state.json, artifact tree, resume from the last completed gate), and production parity (CUDA graphs and torch.compile always on).
- **Roles.** An orchestrator owns state and gates but writes no optimization code. A researcher profiles. Two to four champions debate (propose, critique, rebut). Implementation champions work in isolated git worktrees with reserved GPUs. A live transcript monitor and a cold-reconstructing auditor hold no write authority. Hooks and a transition validator reject illegal moves. Stop rule: end the campaign when the top addressable end-to-end share falls below 0.5%.
- **Field results (Table 1, states frozen 22 June 2026).** Campaigns: GPT-OSS-120B on 2×H100 (backbone Opus 4.6), then Qwen3.5, Kimi-K2.6 and gemma-4 NVFP4 on B300 (Opus 4.8). PR #39714 (2×H100, TP=2): TPOT 5.4–9.7% lower, throughput 9.2–27.3% higher. #45717 (B300, TP=1, behind three flags): a 4.2–5.4× kernel giving 1.7–5.4% lower end-to-end latency. #45452 (4×B300, TP=4): 2.5–6.0% lower end-to-end latency. #45450 (B300, TP=1, MTP, structural guard): 35.4% lower end-to-end latency and 74.5 → 320.6 output tokens/s at "27k/BS1". That last gain came not from a new kernel but from rescuing a dispatch path: the incumbent fell back to a slow 2D kernel for whole long-context speculative-verify steps. #45717's shared-expert-gate kernel is 5.4× faster in isolation but worth single-digit percent end to end. The paper's text does not tie each PR to a model, so this card doesn't either.
- **The rejection ledger is the lesson.** The Qwen campaign ran 18 rounds, kept 4 optimizations and closed 38 candidates, each with a measured reason. OP-011 was bit-exact and 1.8× faster but worth at most +0.01% end to end, because the work was already hidden behind memory-bound MoE GEMMs. OP-009's 2× was a serialized-timing artifact. An FP8 quantization kernel matched the reference 99.8% bitwise yet flipped nearly all GSM8K answers (one-ULP drift compounded over 40 layers), which is why full-model correctness is a separate physical measurement. Figure 2 plots 23 candidates: isolated speedup is not monotone with end-to-end value.
- **Priced oversight.** An independent adversarial validator changed zero shipping decisions across 32 dispatches and sat a median 8.16 minutes on the critical path, so it was retired. The transcript monitor roughly doubles the cost of the stage it watches. It earns that on implementation (catching gate-gaming and dead implementers) and nothing on debate, so it is kept only on implementation. Ablation: removing the monitor raised the gate-passing ship rate 6/22 → 7/22 but lowered audited ships 5 → 4. Full supervision cost about 1.6× the GPU-hours of the unsupervised arm. Three campaigns cost about $10,000 over 10.8B tokens (public prices), about 75% of it cache reads and writes. Lessons L1–L5: ground every claim in a recheckable artifact; one terminal metric; adversarial audit with rebuttal; hooks are enforcement and prompts are suggestions; preserve negative evidence and provenance.

## Caveats

This is an applications paper from the system's authors, not a validated general method. Each campaign is one trajectory of an adaptive search, so the claim is evidence verifiability, not reproducibility. There is no bare-harness or human-engineer baseline; the weakest ablation arm still gets the loop's state and gates, and its 3-of-21 ship rate is only an upper bound for a bare harness. Ablation cells have n ≤ 5, and the authors call the results directional. None of the four PRs was merged at the paper's dated snapshot (22 June 2026). Humans did infrastructure, line-by-line review and sign-off. Everything is vLLM on NVIDIA Hopper/Blackwell. The arXiv stamp (20 Aug) predates the 11 Dec announcement by almost four months. The appendix evidence manifests were not read for this card.

## Links

- arXiv: https://arxiv.org/abs/2612.15505
- PDF: https://arxiv.org/pdf/2612.15505
- Code: https://github.com/amazon-science/ammo
