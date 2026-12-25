---
title: "One Ring to Shuffle Them All: Scalable Intra-Process Data Redistribution with Ring-Buffer Shuffle in Redpanda Oxla"
authors:
  - "Adam Szymański"
  - "Tyler Akidau"
year: 2026
venue: "VLDB 2026 Industrial Track / arXiv:cs.DB"
arxiv: "2605.29099"
doi: null
source: "https://arxiv.org/abs/2605.29099"
topics:
  - "lockfree-game-parallelism"
  - "ecs-data-oriented-simulation"
  - "relational-ecs-queries"
seed_rank: 2965
seed_batch: "craft-2026-12-25"
reviewed: "2026-12-25"
pool: "systems"
relevance_score: 9
lineage: lock-free-queues
cites: []
see: []
---

# One Ring to Shuffle Them All: Scalable Intra-Process Data Redistribution with Ring-Buffer Shuffle in Redpanda Oxla

## One-sentence takeaway

A lock-free ring-buffer streaming shuffle using atomic slot acquisition over fixed-size batch groups achieves amortized O(1) synchronization per batch and O(M) memory, outperforming channel-based streaming by over 100% and batch partitioning by over 300% at 192 cores.

## Why it matters here

Both Anoptic's lock-free job/message buses and `ano`'s columnar/relational execution engine need to redistribute batches across worker threads without materializing whole tables or paying per-channel contention. This VLDB 2026 industrial paper gives concrete, production-tested numbers—including the exact chiplet L3 caveat where a single shared atomic counter breaks down.

## Key ideas

- Batch partitioning avoids hot-path synchronization but materializes all intermediate data, introduces a global producer/consumer barrier, and hurts cache locality; channel-based streaming avoids materialization but suffers per-channel synchronization scaling collapse at high core counts.
- Redpanda Oxla's ring-buffer streaming shuffle uses lock-free atomic slot acquisition into fixed-size batch groups, giving amortized O(1) synchronization cost per batch and bounded O(M) memory independent of input size.
- Battle-tested in production for two years powering Redpanda SQL queries, and benchmarked head-to-head against both baselines on 72-core NVIDIA GraceHopper, 192-core dual-socket AWS Graviton4, and 96-core (192-thread) AMD EPYC.
- On 72-core single-socket GraceHopper, ring-buffer shuffle beats channel streaming by up to 44% and batch partitioning by up to 79%; at 192 cores (Graviton4), gains grow to >100% over channel streaming and >300% over batch partitioning.
- Crucially for systems craft: on chiplet CPUs (AMD EPYC) with many partitioned L3 caches, the shared atomic counter becomes a cross-die cache-coherency bottleneck where channel-based streaming remains competitive.

## Caveats

- End-to-end TPC-H (21 queries) and ClickBench (43 queries) gains on Graviton4 are workload-shape-dependent; shuffle-light queries see smaller net speedups.
- On multi-CCD / chiplet desktop and server CPUs (e.g., Ryzen / EPYC), a single global atomic head/tail counter incurs cross-CCX bouncing—sharding per-CCD or falling back to channels is needed.
- Reviewed from the arXiv abstract; exact memory-ordering fences, backpressure protocol, and batch-group sizing constants should be read from the full VLDB paper.

## Links

- arXiv: [2605.29099](https://arxiv.org/abs/2605.29099)
- PDF: https://arxiv.org/pdf/2605.29099
