---
title: "RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement"
authors:
  - "Tianyuan Wu"
  - "Wei Gao"
  - "Ruibo Fan"
  - "Chaokun Chang"
  - "Hanfeng Lu"
  - "Yuechen Tao"
  - "Yinghao Yu"
  - "Wei Wang"
year: 2026
venue: "arXiv preprint (cs.DC)"
arxiv: "2612.05815"
doi: null
source: "https://arxiv.org/abs/2612.05815"
version_reviewed: "v1 (3 Dec 2026), arXiv HTML read (introduction, overview, experimental setup, limitations)"
topics:
  - "agentic-llm-serving"
  - "recursive-self-improvement"
  - "autoresearch-experiment-selection"
  - "live-update"
  - "serving-engine-architecture"
seed_rank: 2803
seed_batch: "frontier-2026-12-04"
reviewed: "2026-12-04"
pool: "agents"
relevance_score: 8
cites:
  - title: "RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement"
    url: "https://arxiv.org/abs/2612.05815"
    year: 2026
    arxiv: "2612.05815"
    doi: null
  - title: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: "10.1145/3600006.3613165"
  - title: "SGLang: Efficient Execution of Structured Language Model Programs"
    url: "https://arxiv.org/abs/2312.07104"
    year: 2024
    arxiv: "2312.07104"
    doi: null
see:
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "083-sglang-efficient-execution-of-structured-language-model-prog"
  - "2567-the-rsi-tax-when-recursive-self-improvement-is-not-worth-the-cost"
---

# RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

## One-sentence takeaway

When a coding agent rewrites schedulers, caches and kernels on a live serving engine every few minutes, vLLM/SGLang-style engines force 1–15.5 minute restarts and in-place patches silently replay stale CUDA graphs, so RSInfer splits resident state units from stateless logic units behind a microkernel, turns GPU bindings into statically checked contracts with a TLA+-checked multi-rank transaction, and pairs canonical state identities with cold-start verification, committing 1-GPU edits in 1.00–2.22 s (32–99× faster than warm restarts) and yielding evolved engines with 19.0–31.8% higher output throughput than SGLang and prefix-cached DeepInfer on unseen 256K AgentX traces.

## Why it matters here

This is agentic LLM serving from the other side: the agent is not the workload but the engineer, and the engine must be redesigned so an unreviewed trial-and-error loop can run safely. For Broadside's rehearsal/practice-loop thread, its "accountable" requirement is the systems version of the measurement worry in 2800 and 2567: if residual warm state survives between trials, the loop measures patch history rather than the active code. The state/logic split and versioned, residue-free revert also echo arena/region thinking in Anoptic. These bridges are this card's reading.

## Key ideas

- **Three faults in existing engines.** Shared worker lifetimes force a full restart on any code edit (64–104 s in SGLang and vLLM on one SM100 GPU even from host RAM without CUDA graphs); in-place patching fails silently (captured graphs replayed stale code or read freed memory with zero CUDA errors); repeated patches leave residual state that leaks memory and masks bugs.
- **Fast.** A stable, domain-agnostic microkernel separates resident state units (weights, pools, communicators) from stateless logic units so serving code reloads in place in seconds; 4-GPU graph reloads take a 5.18 s median.
- **Safe.** Typed GPU bindings (live, by-address, by-value) drive minimal rebuilds via an action ladder, with static boundary checks and an epoch-aligned multi-rank transaction verified offline in TLA+.
- **Accountable.** Canonical state identities give residue-free reverts; asynchronous cold-start verification catches bugs that warm state hides. Candidates must pass numerical-equivalence gates before promotion.
- **Campaigns.** Three 4–12 h autonomous campaigns driven by an external coding agent: hybrid linear-attention Qwen3.8 on one GPU, DS4.1 (sparse MLA, NVFP4 MoE) on four GPUs, MiMo2.6 (SWA, MXFP4 MoE) on four GPUs. The system blocked 12 silent-corrupting kernels, reverted regressions with zero HBM residue, and caught a warm-masked cold-start bug; 1.74× higher peak throughput on colocated 1.0T MoE traffic.

## Caveats

Targets cooperative, single-node deployments, not hitless, sandboxed or cluster-scale serving; updates above the lowest rungs drain in-flight requests, and topology, native-extension or microkernel edits still restart processes or the engine. Static checks catch accidental coupling by cooperative agents, not adversarial code or out-of-bounds GPU writes in the shared CUDA context; silent HBM corruption detection relies on cold checks that need spare GPUs or time-sharing. Throughput gains come from the agent-evolved engines and are specific to the three model/hardware pairs; model and engine names are as reported in the paper.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.05815
- PDF: https://arxiv.org/pdf/2612.05815
- Code (named in the paper): https://github.com/open-agent-infra/RSInfer
