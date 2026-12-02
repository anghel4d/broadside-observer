---
title: "PrefixChain: Compact Prefix Caching for Hybrid LLMs"
authors:
  - "Genglin Wang"
  - "Wangsong Yin"
  - "Liekang Zeng"
  - "Yeerzhati Abudunuer"
  - "Haoxuan Xu"
  - "Zhenyu Yan"
  - "Guoliang Xing"
year: 2026
venue: "arXiv preprint (cs.DC)"
arxiv: "2611.40264"
doi: null
source: "https://arxiv.org/abs/2611.40264"
version_reviewed: "v1 (30 Nov 2026), arXiv HTML read (motivation, design overview, setup, compression and serving results, discussion)"
topics:
  - "agent-tokenization-and-caching"
  - "agentic-llm-serving"
  - "prefix-caching"
  - "hybrid-linear-attention"
  - "state-checkpoint-compression"
seed_rank: 2780
seed_batch: "frontier-2026-12-02"
reviewed: "2026-12-02"
pool: "agents"
relevance_score: 8
cites:
  - title: "PrefixChain: Compact Prefix Caching for Hybrid LLMs"
    url: "https://arxiv.org/abs/2611.40264"
    year: 2026
    arxiv: "2611.40264"
    doi: null
  - title: "Marconi: Prefix Caching for the Era of Hybrid LLMs"
    url: "https://arxiv.org/abs/2411.19379"
    year: 2025
    arxiv: "2411.19379"
    doi: null
  - title: "Kimi Linear: An Expressive, Efficient Attention Architecture"
    url: "https://arxiv.org/abs/2510.26692"
    year: 2025
    arxiv: "2510.26692"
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
---

# PrefixChain: Compact Prefix Caching for Hybrid LLMs

## One-sentence takeaway

Hybrid linear/full-attention LLMs break prefix caching because recurrent states are overwritten in place, so PrefixChain stores prefix checkpoints like video frames (anchor I-states plus low-rank residual P-states in closed-loop chains), shrinking checkpoints 31.3–55.7× with LongBench scores mostly within a point of BF16 and cutting mean TTFT by up to 5.03× against SGLang, vLLM and Marconi.

## Why it matters here

Agent sessions are the canonical prefix-reuse workload (shared system prompt + tool schemas, forked branches, append-heavy turns), and the frontier model families are moving to hybrid linear attention (the paper names Qwen3.8, Kimi Linear, Kimi K3). With pure KV caches you can slice any shorter prefix; with recurrent states you must have saved a checkpoint at that exact position, which makes rollback and branching expensive. PrefixChain is the first design in the library that makes *state-checkpoint* prefix caching cheap enough to keep dense coverage (every 256 tokens), and two of its four workloads are agentic (ToolMind sessions, SWE-agent tasks). It extends the PagedAttention/SGLang radix-cache line (002, 083) into the hybrid era and pairs with 2758 (TRACE) on the "what to keep in the cache for agents" question. These bridges are this card's reading.

## Key ideas

- **Problem.** Each linear-attention layer keeps a fixed-size recurrent state that is updated in place; restoring an earlier prefix requires a stored checkpoint, and storing uncompressed checkpoints caps slot counts once working sets exceed GPU memory (the paper's explanation of Marconi's underperformance).
- **Insight.** Successive states are highly redundant because each step decays the prior state and adds an incremental update, so the inter-state residual is low-rank.
- **Codec.** Closed-loop chains of anchor I-states and low-rank residual P-states (closed-loop coding prevents error accumulation along the chain), with per-head ranks allocated by offline readout-error profiling (one fixed rank table per model, calibrated on WikiText-2 training segments). Checkpoints every 256 tokens, I-states every 4,096.
- **Serving.** Layer-grouped encoding pipelined asynchronously off the forward path, multi-step chain reconstruction in one fused GPU kernel, and dependency-aware eviction coordinated with the KV cache in a radix tree.
- **Results.** Qwen3.5-9B, Qwen3.8-27B (GDN) and Kimi-Linear-48B-A3B (KDA) on ShareGPT, ToolMind, LooGLE and SWE-agent workloads: 13 of 15 LongBench scores within one point of BF16 (worst drops 1.6 and 1.2 points), stable RULER from 8K to 32K, and the lowest TTFT whenever state capacity or checkpoint coverage limits reuse. Moving a whole 16-checkpoint chain over PCIe takes 0.353 ms against 10.741 ms for a 16K-token KV cache, which makes CPU offload an easy extension.

## Caveats

Lossy compression: quality is reported on RULER, LongBench and perplexity-style checks, not on long multi-turn agent task success. The gains are largest when state capacity or checkpoint coverage is the bottleneck; on three of four Kimi-Linear workloads four GPUs already hold the working set and PrefixChain only matches SGLang. All results are on A800 GPUs; GPU-resident design only (offload and codec offload are discussed, not evaluated end to end), and encoding still uses SMs shared with inference. Model names are the versions the paper reports. No code link was given on the abstract page.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.40264
- PDF: https://arxiv.org/pdf/2611.40264
- Related baseline (Marconi): https://arxiv.org/abs/2411.19379
