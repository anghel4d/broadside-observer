---
title: "Reducing KV Cache Restoration Stalls in LLM Serving"
authors:
  - "Hyunmok Choi"
  - "Younghun Go"
  - "Jaerim Park"
  - "Minchul Kang"
  - "Chuck Yoo"
  - "Gyeongsik Yang"
year: 2026
venue: "arXiv:2612.29939, December 2026"
arxiv: "2612.29939"
doi: null
source: "https://arxiv.org/abs/2612.29939"
version_reviewed: "arXiv abstract and selected passages of the HTML full text"
topics:
  - "llm-serving"
  - "kv-cache"
  - "gpu"
  - "dma"
seed_rank: 2937
seed_batch: "frontier-2026-12-22"
reviewed: "2026-12-22"
pool: "agents"
relevance_score: 8
cites: []
see: []
---

# Reducing KV Cache Restoration Stalls in LLM Serving

## One-sentence takeaway

Perry removes stalls when restoring KV cache from CPU memory by separating model-input copies from bulk transfers and batching small copies into large DMA transfers with GPU-side scatter; mean TTFT drops 15-96% against prior methods.

## Why it matters here

Long agent sessions lean on cached prefixes. The CPU/DMA/compute contention analysis is also a useful lesson for streaming uploads in a Vulkan engine.

## Key ideas

- Three stall sources: CPU copy-submission overhead, DMA head-of-line blocking, and streaming-multiprocessor contention.
- A DMA-bypass kernel reads page-locked CPU memory directly over PCIe for latency-critical inputs.
- Stage-then-scatter: one large DMA transfer, then a small GPU kernel places the pieces.
- About 1K lines of Python and Triton on vLLM; reaches 95% of available PCIe bandwidth.

## Caveats

Evaluated on two small-to-mid models (Qwen2.5 7B, Phi-3 14B) on H100s with a long-context workload.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.29939
- PDF: https://arxiv.org/pdf/2612.29939
