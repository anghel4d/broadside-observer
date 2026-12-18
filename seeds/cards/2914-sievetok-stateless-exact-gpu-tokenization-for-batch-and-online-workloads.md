---
title: "SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads"
authors:
  - "Zhenyu Zhang"
  - "Zhichao Cao"
year: 2026
venue: "arXiv preprint, cs.CL / cs.DC / cs.LG, v1 (17 Dec 2026); Arizona State University"
arxiv: "2612.28884"
doi: null
source: "https://arxiv.org/abs/2612.28884"
version_reviewed: "arXiv v1 PDF read 2026-12-18: abstract, 1 (introduction), 6 (evaluation summary and Figures 6–7), 7 (discussion, limitations and operational boundaries, conclusion), and related work. Implementation subsections 3–5 and appendices were skimmed"
topics:
  - "agent-tokenization-and-caching"
  - "agentic-llm-serving"
seed_rank: 2914
seed_batch: "frontier-2026-12-18"
reviewed: "2026-12-18"
pool: "agents"
relevance_score: 8
cites:
  - title: "Formalizing BPE Tokenization"
    url: "https://arxiv.org/abs/2309.08715"
    year: 2023
    arxiv: "2309.08715"
    doi: null
see:
  - "2316-delta-tokenizer-reference-identical-tokenization-of-session-deltas"
  - "2317-online-tokenization-with-optimal-delay-in-linear-time"
  - "2407-finitely-verifiable-segmentation-decidability-for-every-tokenizer"
  - "1154-single-pass-parallel-prefix-scan-with-decoupled-look-back"
---

# SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads

## One-sentence takeaway

SieveTok is a stateless, bit-for-bit exact GPU BPE tokenizer that resolves the >90% single-token regex pieces in an offline-verified L2 vocabulary sieve and harvests PCIe-feed-idle SMs into isolated online request lanes, exceeding 100 GB/s per GPU (13.5–19.5× faster than the prior exact GPU kernel) with sub-millisecond median latency up to 1 MiB prompts.

## Why it matters here

Prefix-aware routers and token-indexed KV caches hash exact token IDs, so approximate GPU tokenizers that alter regex splitting break cache reuse silently, while fast CPU tokenizers saturate host memory channels, retain unbounded per-worker caches (tens of GB on a 128-core host), and stall megabyte-scale agent prompts for milliseconds before KV lookup even begins. SieveTok complements the incremental/stateful session tokenizers already in the library (2316, 2317) by solving the stateless megabyte-prompt and bulk-corpus regimes on the GPU without stealing host CPU cores from the serving harness. Its intra-GPU isolation analysis—showing that SM partitioning alone fails without isolating work-queue connections and DMA engines—is also a sharp systems craft reference for GPU-driven runtimes. The Broadside reading is this card's, not the paper's.

## Key ideas

- **Two structural observations.** Over 90% of regex-split pieces are already single vocabulary tokens resolvable in one lookup, and once merge loops are skipped for those hits, a GPU tokenizes text roughly 3× faster than PCIe can feed it—leaving roughly two-thirds of its SMs idle and available for low-latency online requests.
- **Bit-parallel exact pipeline.** SieveTok splits UTF-8 text with bit-parallel regex masks and decoupled look-back, resolves common hits in a static, offline-verified L2 vocabulary sieve, and deduplicates remaining misses per batch for length-grouped warp merges across 16,384-position windows, cutting profiled warp instructions per byte by ~8× while matching plain-text reference token IDs bit-for-bit across six BPE families.
- **Three-axis intra-GPU isolation.** Co-locating online requests beside 192 MiB batch streams requires isolating not only SMs (Green Contexts) but also CUDA work-queue connections (8 vs. 32 connections drops 4 KiB tail latency from 5.2 ms to 0.37 ms) and host I/O (replacing shared DMA with direct lane-SM mapped host I/O drops 4 KiB tail latency from 10.9 ms to 0.33–0.35 ms).
- **Throughput and latency numbers.** Single-GPU kernels exceed 100 GB/s on modern data-center and workstation GPUs (13.5–19.5× faster than TokTier's exact GPU kernel across seven GPU models) with sub-millisecond median latency up to 1 MiB prompts; an 8-GPU server sustains 195–326 GB/s (42–71 billion tokens/s) host-to-host (8.1–13.5× a 128-core CPU node), while isolated request lanes serve ~40,000 4 KiB requests/s alongside batch traffic.

## Caveats

- **Small warm requests still favor CPU.** At 4 KiB, a single warm CPU thread (Gigatoken) is still faster than a GPU lane (27 µs vs. 73–100 µs solo), with GPU co-resident lanes matching CPU latency near 64 KiB and pulling ahead on larger prompts.
- **Long-piece adversarial inputs.** Inputs dominated by very long unbroken pieces—such as long repeated runs or unpunctuated CJK text spanning hundreds of bytes under Llama-3.1's regex—bypass the L2 fast path and drop throughput to 0.4–0.7 GB/s.
- **Operational boundaries.** Supporting a new regex family requires compiling new bitmasks and running differential oracle checks; invalid UTF-8 or over-bound look-behind walks (e.g., Kimi K3) fall back to CPU per request; multi-node ingress/routing is out of scope; and the authors leave one server's (S1) continuous-load slowdown unexplained.

## Links

- [arXiv abstract](https://arxiv.org/abs/2612.28884)
- [arXiv PDF](https://arxiv.org/pdf/2612.28884.pdf)
