---
title: "Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving"
authors:
  - "Euijun Chung"
  - "Jae Hyung Ju"
  - "Junhyeok Park"
  - "Moinuddin Qureshi"
  - "Hyesoon Kim"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.38927"
doi: null
source: "https://arxiv.org/abs/2612.38927"
version_reviewed: "arXiv v1 PDF. Abstract, introduction, background, methodology excerpts, evaluation and real-server validation excerpts, related work, conclusion"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
  - "kv-cache"
  - "admission-control"
  - "metastability"
seed_rank: 2952
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "systems"
relevance_score: 9
---

# Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving

## One-sentence takeaway

A short arrival burst can push an agentic LLM server into a metastable state (evicted prefixes force recomputation, which keeps the collapse going after the burst ends), and RampMeter prevents it by gating new sessions on the KV cache open sessions are expected to need.

## Why it matters here

Anyone running long-lived agent sessions is exposed: free GPU memory and current KV occupancy look healthy while the server is close to a cliff. The lesson generalizes to any system where eviction turns a cache hit into much more work: admit by future demand, not current occupancy.

## Key ideas

- For non-agentic serving, an analytical model shows active KV demand grows superlinearly with request load; in the paper's example a 38% higher request rate needs 2.8x the KV.
- Agentic sessions resend their history each call, so LRU eviction of idle prefixes turns into recomputation and longer latency, a positive feedback loop.
- RampMeter estimates the KV demand of open sessions and delays only new sessions, running in front of vLLM with no engine change.
- Evaluated on two production agentic traces in a calibrated simulator, restoring almost 90% of calls within SLOs; on a real H200 server running Qwen3-30B-A3B the baseline collapsed after a 10x, 20-minute burst and RampMeter did not.
- Companion observation worth reading: arXiv 2612.37815 reproduces the same failure on vLLM with 2-4K-token prompts.

## Caveats

- Much of the evidence is simulation calibrated to measurements.
- Burst sessions pay for protection with long first-call waits (22-35 minutes median in the reported case).
- At host tiers of 1x GPU KV budget or smaller, one workload stayed up to 35 points below the no-burst level.

## Links

- Abstract: https://arxiv.org/abs/2612.38927
- PDF: https://arxiv.org/pdf/2612.38927
