---
title: "FPSQ: Flexible and Performant Segmented Queues with Lock-Free and Wait-Free Progress and Two-Level Index Access"
authors:
  - "Xi Wang"
  - "Ruslan Nikolaev"
year: 2026
venue: "arXiv preprint (cs.DC), 7 Dec 2026"
arxiv: "2612.11697"
doi: null
source: "https://arxiv.org/abs/2612.11697"
version_reviewed: "v1"
topics:
  - "lock-free-queues"
  - "wait-free"
  - "mpmc-queue"
  - "ring-buffers"
  - "fetch-and-add"
  - "bounded-memory"
  - "thread-local-caching"
seed_rank: 2841
seed_batch: "craft-2026-12-09"
reviewed: "2026-12-09"
pool: "systems"
relevance_score: 7
lineage: concurrent-data-structures
cites:
  - title: "Fast Concurrent Queues for x86 Processors"
    url: "https://doi.org/10.1145/2442516.2442527"
    year: 2013
    arxiv: null
    doi: "10.1145/2442516.2442527"
  - title: "A Scalable, Portable, and Memory-Efficient Lock-Free FIFO Queue"
    url: "https://arxiv.org/abs/1908.04511"
    year: 2019
    arxiv: "1908.04511"
    doi: "10.4230/LIPIcs.DISC.2019.28"
  - title: "wCQ: A Fast Wait-Free Queue with Bounded Memory Usage"
    url: "https://arxiv.org/abs/2201.02179"
    year: 2022
    arxiv: "2201.02179"
    doi: "10.1145/3490148.3538572"
  - title: "The State-of-the-Art LCRQ Concurrent Queue Algorithm Does NOT Require CAS2"
    url: "https://doi.org/10.1145/3572848.3577485"
    year: 2023
    arxiv: null
    doi: "10.1145/3572848.3577485"
  - title: "A Wait-free Queue As Fast As Fetch-and-add"
    url: "https://doi.org/10.1145/2851141.2851168"
    year: 2016
    arxiv: null
    doi: "10.1145/2851141.2851168"
see:
  - "423-morrison-afek-lcrq-fast-concurrent-queues-x86"
  - "428-nikolaev-scq-scalable-portable-lock-free-fifo"
  - "243-wcq-a-fast-wait-free-queue-with-bounded-memory-usage"
  - "429-romanov-koval-lprq-portable-lcrq"
---

# FPSQ: Flexible and Performant Segmented Queues with Lock-Free and Wait-Free Progress and Two-Level Index Access

## One-sentence takeaway

FPSQ keeps SCQD's portable design: an index ring of allocated slots (aq), a ring of free indices (fq), and a data buffer, with no double-width CAS in the lock-free version. It takes the free-index ring off the hot path with a *thread-local index cache* backed by a small internal SCQD that moves indices between threads in blocks. Per-operation cost is then dominated by one ring instead of two. On a 256-thread EPYC it matches LCRQ/LPRQ throughput, beats SCQD by up to 2.1× and SCQ2 by up to 1.3×, and gives a wait-free variant on wCQ that matches YMC, with a tighter memory bound than SCQD, LCRQ or LPRQ.

## Why it matters here

Anoptic's job system and ano's runtime channels need MPMC queues whose memory is bounded up front, that run anywhere (no CAS2, so WebAssembly and RISC-V stay possible), and whose worst case can be reasoned about. This paper turns the SCQ/wCQ family already in the library (428, 243) from "flexible but slower" into "flexible and about as fast as LCRQ". It also supports arbitrary-size elements and both bounded and unbounded configurations. The two-level trick is reusable beyond queues: per-thread caches of free slot indices, refilled and drained in fixed-size blocks through a small shared queue. Anoptic's pool and handle allocators could use the same structure. The memory result matters for long sessions: under a bursty enqueue-then-dequeue workload, LCRQ and LPRQ grow RSS dramatically while FPSQ stays flat (Fig. 11).

## Key ideas

- **Background.** FAA-based queues (LCRQ, LPRQ, SCQ) separate position reservation (FAA on head/tail) from per-entry CAS, with cycle tags in indices and entries. LCRQ/LPRQ need an outer linked list, and therefore the allocator, for lock-freedom. SCQ is lock-free standalone. wCQ makes SCQD wait-free but inherits its cost. A wait-free SCQ2 would need triple-width CAS, which no hardware has.
- **SCQD recap.** Enqueue pops an index from fq, writes `data[index]` and pushes the index to aq; dequeue does the reverse. "Full" simply means fq is empty. Two SCQ operations per call make it nearly twice as expensive as SCQ2.
- **Fast path.** Each thread holds up to `CCAPACITY` free indices (256 in the evaluation). When it holds more than `CTHRESHOLD` plus one block, it returns a block of `BSIZE` indices (16).
- **Slow path.** An internal SCQD over *index blocks*, made of an allocated-block queue (aibq), a free-block queue (fibq) and an index buffer, replaces fq. Memory is O((4 + 4/BSIZE)·N), which beats SCQD, LCRQ and LPRQ for BSIZE ≥ 4 (Theorem 3). The lock-free variant inherits SCQ's lock-freedom and the wait-free one inherits wCQ's wait-freedom (Theorems 1–2).
- **Results** (AMD EPYC 9754, 128 cores and 256 threads, jemalloc, 4 MB rings). The lock-free variant ≈ LCRQ ≈ LPRQ on pairwise, half-half and 2-and-2 workloads. Splitting fq away from the hot counter makes FPSQ benefit most from Distributed FAA (aggregating funnels). On empty dequeues SCQ2 is best and LCRQ/LPRQ/YMC are poor. Unbounded LFPSQ wins the "2 enqueues 50% / 2 dequeues 50%" workload at high thread counts, while LCRQ and LPRQ beat it on pairwise.

## Caveats

This is a preprint, evaluated on one x86 machine (a single NUMA node) with a benchmark harness inherited from SCQ/wCQ/YMC. ARM and RISC-V portability is argued, not measured. The wait-free variant matches YMC rather than beating it; its advantage is bounded memory, since YMC's is unbounded. Thread-local caches mean up to (`CTHRESHOLD` + `BSIZE`) indices per thread sit idle, which forces a minimum capacity (8,192 slots at 256 threads). Throughput plots have no error bars, and the authors concede LFPSQ "is not the absolute winner in terms of performance".

## Links

- arXiv abstract: https://arxiv.org/abs/2612.11697
- PDF: https://arxiv.org/pdf/2612.11697
- Code and benchmarks: https://github.com/rusnikola/lfqueue
