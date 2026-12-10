---
title: "Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code Mode"
authors:
  - "Max Reischl"
  - "Alexander Feurer"
year: 2026
venue: "arXiv preprint, cs.SE, v1 9 Dec 2026 (first announced in the Thu 10 Dec 2026 listing); independent researchers, Vienna"
arxiv: "2612.15434"
doi: null
source: "https://arxiv.org/abs/2612.15434"
version_reviewed: "arXiv v1 PDF read 2026-12-10: abstract, introduction and contributions, related work, study design (3.1 harnesses and arms, 3.2 models, providers and cache regimes with Table 1, task suites, 3.4 gateway measurement), bill validation, Pitfalls 1–6 (Tables 2–5 as quoted in text), the re-run, the checklist (Table 10), the AI-use statement, limitations and conclusion. Appendices (amendment log, withdrawn figures, artifact) were not read beyond their mentions in the body"
topics:
  - "model-vs-harness"
  - "agent-tokenization-and-caching"
  - "agent-evaluation-methodology"
  - "agent-harness-runtime"
  - "cost-measurement"
  - "code-mode"
seed_rank: 2849
seed_batch: "frontier-2026-12-10"
reviewed: "2026-12-10"
pool: "agents"
relevance_score: 8
lineage: agent-harness-runtime
cites:
  - title: "A Large-Scale Characterization of Human-Driven Agentic Workloads"
    url: "https://arxiv.org/abs/2612.11778"
    year: 2026
    arxiv: "2612.11778"
    doi: null
  - title: "Executable Code Actions Elicit Better LLM Agents"
    url: "https://arxiv.org/abs/2402.01030"
    year: 2024
    arxiv: "2402.01030"
    doi: null
  - title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
    url: "https://arxiv.org/abs/2310.06770"
    year: 2023
    arxiv: "2310.06770"
    doi: null
  - title: "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"
    url: "https://arxiv.org/abs/2405.15793"
    year: 2024
    arxiv: "2405.15793"
    doi: null
  - title: "AutoCodeRover: Autonomous Program Improvement"
    url: "https://arxiv.org/abs/2404.05427"
    year: 2024
    arxiv: "2404.05427"
    doi: null
  - title: "CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion"
    url: "https://arxiv.org/abs/2405.16444"
    year: 2024
    arxiv: "2405.16444"
    doi: null
see:
  - "2848-a-large-scale-characterization-of-human-driven-agentic-workloads"
  - "084-swe-bench-can-language-models-resolve-real-world-github-issu"
  - "001-swe-agent-agent-computer-interfaces-enable-automated-softwar"
  - "183-autocoderover-autonomous-program-improvement"
  - "185-cacheblend-fast-large-language-model-serving-for-rag-with-ca"
---

# Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code Mode

## One-sentence takeaway

In a pre-registered study of code mode (programmatic tool calling, PTC) against native tool calling, the authors metered every request at a gateway that records each provider's own usage and cache split: six models, five providers, ten harness arms, two task suites, 8,520 planned cells. At six points a standard cost-measurement shortcut would have flipped or mis-sized the result: ignoring cache accounting, cache-breakpoint placement, missing cache splits, run order, cost without quality, and a single suite with no noise floor. The code-mode answer itself is mixed: savings of about 17–22% for DeepSeek and gpt-6-luna on the second suite, reproduced by a counterbalanced re-run, and nothing significant on the first suite.

## Why it matters here

Broadside compares models and harnesses on cost. This paper says such comparisons are fragile unless they are priced from the provider's usage block with the cache split, treat cache configuration as part of the treatment, randomize and record run order, and report cost per solved task with an A/A noise floor. It pairs naturally with 2848, which it cites (as Nixon et al., 2026): 2848 shows that cached prefix reads dominate agent cost in production, and this paper shows that the same cache accounting decides the sign of controlled cost comparisons. Its Pitfall 2 is the cost side of the prefix-stability story in 2831 and 2848: a breakpoint placed so that one arm's prefix falls under a provider's minimum cacheable length silently turns caching off for that arm. These bridges are this card's reading. The Table 10 checklist is directly reusable for any Broadside harness bake-off.

## Key ideas

- **Design.** Ten arms ran on every model. Six are conditions of DeepSeek Harness (DSH 0.1.7-rc.2): native (24 tool schemas, one tool per request) or PTC (one `run_code` tool over a generated TypeScript SDK), crossed with context policy and a terseness instruction. The other four are OpenCode 1.18.30, Cline 3.0.65, OpenHands 1.16.0 and Goose 1.52.0 on their defaults. The six models are DeepSeek V4.1 Flash, GLM-5.3-Flash, Qwen3.8-Flash, gpt-6-luna, Claude Haiku 4.5 and Claude Sonnet 5.5, each with its provider's cache regime. Batch 1 has 31 tasks (3,720 planned cells). The replication suite, tasks-b, has 40 tasks with hidden graders (4,800 planned cells). The gateway cost matched one 62-run Anthropic pilot's credit delta to 0.023% ($35.5718 computed against $35.58).
- **Pitfalls 1–2: tokens are not cost, and cache configuration is part of the treatment.** Pricing tokens without cache accounting reverses the point-estimate sign of the code-mode effect for three of six models. In a Haiku pilot, the gateway's breakpoint at the end of the tool list left PTC's one-tool prefix under Haiku's 4,096-token minimum. PTC's hit rate was 0.0% against native's 27.6%. Switching to the top-level cache field gave 99.9% hits for both arms and made the 62 runs 3.4× cheaper ($34.96 → $10.42).
- **Pitfall 3: missing accounting.** Anthropic's OpenAI-compatible endpoint returned 6,669 requests and 128.1M input tokens with no cache split. One of the study's own tools priced them at zero, and the shipped panel priced them at the miss rate and reported $266.87, against $144.33 actually charged. Only the provider ledger exposed the error.
- **Pitfall 4: execution order.** One configuration's cost varied 1.75–3.82-fold with its slot in the run order. A counterbalanced re-run did not restore a reversed GLM saving, which stayed within the −8.1% to +8.0% drift of the native arm.
- **Pitfalls 5–6: quality and noise.** On one model, PTC looked 54% dearer per task but was 101% dearer per solved task, because it solved 46 of 62 tasks against 60. In the re-run it solved 48 against 62 and cost +130.5% per solved task. A byte-identical A/A collection differed by −5.75% (95% CI −15.6% to +3.4%). An interleaved A/A differed by −5.3% with an interval half-width of 11.6% at 31 tasks. The pre-registered replication on the second suite failed for all four providers.
- **Checklist (Table 10).** Price from the provider's usage block and report billed and cold-cache cost side by side. Report each arm's cache regime and breakpoint placement. Reconcile against the provider ledger and make cost tools fail on missing cache splits. Randomize and counterbalance run order and record the slot. Report cost per solved task and on commonly solved tasks, graded by suites the agent cannot edit. Size the task set from an interleaved A/A floor and replicate on a second suite.

## Caveats

The code-mode contrast runs inside one harness (DSH) whose study conditions the authors wrote and which they use daily. Model, provider and cache regime are confounded except within Anthropic. The pre-registration was amended 23 times, so its freeze is nominal. The sample is below what the measured noise floor calls for, and both floors were measured on one model. Haiku's second-suite row covers only 18 of 40 tasks. The Pitfall 2 pilots and the Pitfall 3 incidents come from the development record, not the checksummed artifact. An earlier, larger panel was destroyed with its logs. The authors state that LLM assistants substantially rewrote and expanded the manuscript. The model names and prices are as given in the paper (2026 price cards).

## Links

- arXiv: https://arxiv.org/abs/2612.15434
- PDF: https://arxiv.org/pdf/2612.15434
- Gateway, logs and analysis code: https://github.com/Max6617/agent-cost-pitfalls
