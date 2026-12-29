---
title: "Aggregating Funnels for Faster Fetch&Add and Queues"
authors:
  - "Younghun Roh"
  - "Yuanhao Wei"
  - "Eric Ruppert"
  - "Panagiota Fatourou"
  - "Siddhartha Jayanti"
  - "Julian Shun"
year: 2024
venue: "PPoPP 2025 (full version on arXiv:cs.DC)"
arxiv: "2411.14420"
doi: null
source: "https://arxiv.org/abs/2411.14420"
version_reviewed: "arXiv v2 abstract (full version of the PPoPP 2025 paper)"
topics:
  - "lockfree-game-parallelism"
  - "ecs-data-oriented-simulation"
seed_rank: 2990
seed_batch: "craft-2026-12-29"
reviewed: "2026-12-29"
pool: "systems"
relevance_score: 8
lineage: concurrent-data-structures
cites: []
see: []
---

# Aggregating Funnels for Faster Fetch&Add and Queues

## One-sentence takeaway
Aggregating Funnels relieve a contended fetch-and-add hot spot by batching operations: one hardware F&A on the main counter serves a whole batch, and each thread derives its own result from a second F&A on a different location. Dropping this into the fastest known concurrent queue removes its bottleneck.

## Why it matters here
Job systems, ECS command buffers, frame allocators and lock-free MPMC queues in Anoptic and the GRID COMMAND sim all end at one shared atomic counter (a tail index, bump pointer or ticket). When many cores hit it at once, that one counter limits the whole system. This is a drop-in pattern to try before redesigning those structures.

## Key ideas
- Spread F&A traffic over several aggregator locations, so a batch is applied to the real counter with a single hardware F&A.
- Each operation in the batch gets a correct, linearizable result from an F&A on its aggregator, with no locks and no per-operation hit on the hot line.
- Higher throughput than Combining Funnels and earlier combining schemes, and much better scaling than hardware F&A on one location.
- Using it for the F&A inside a state-of-the-art concurrent queue greatly raises overall queue throughput.

## Caveats
- Batching only pays off under high contention. At low thread counts plain `lock xadd` may be as fast or faster, so measure first.
- Results are on many-core x86 servers. Our consumer CPUs and core counts are smaller.
- Only the abstract was read for this card. Memory-ordering details and the code release were not checked.

## Links
- arXiv: https://arxiv.org/abs/2411.14420
- PDF: https://arxiv.org/pdf/2411.14420
