---
title: "C4: The Continuously Concurrent Compacting Collector"
authors:
  - "Gil Tene"
  - "Balaji Iyengar"
  - "Michael Wolf"
year: 2011
venue: "Proceedings of the 2011 International Symposium on Memory Management (ISMM '11), pp. 79–88 (also ACM SIGPLAN Notices 46(11))"
arxiv: null
doi: "10.1145/1993478.1993491"
source: "https://www.azul.com/sites/default/files/images/c4_paper_acm.pdf"
version_reviewed: "Azul Systems author PDF of the ACM ISMM 2011 paper (10 pages), read in full: introduction, C4 algorithm (Loaded Value Barrier, self-healing, NMT bit, combined mark-remap, page protection and Quick Release), simultaneous multi-generational concurrency and interlocks, x86 implementation and page lifecycle, Linux virtual memory subsystem enhancements (Tables 1–2), tiered heap spaces, pause/throughput evaluation and related work"
topics:
  - "garbage-collection"
  - "concurrent-compaction"
  - "read-barrier"
  - "virtual-memory"
  - "memory-management"
  - "low-latency"
seed_rank: 2909
seed_batch: "archive-2026-12-18"
reviewed: "2026-12-18"
pool: "systems"
relevance_score: 8
lineage: memory-allocators
cites:
  - title: "The Pauseless GC algorithm"
    url: "https://doi.org/10.1145/1064979.1064988"
    year: 2005
    arxiv: null
    doi: "10.1145/1064979.1064988"
  - title: "Trading data space for reduced time and code space in real-time garbage collection on stock hardware"
    url: "https://doi.org/10.1145/800055.802042"
    year: 1984
    arxiv: null
    doi: "10.1145/800055.802042"
  - title: "Generation Scavenging: A non-disruptive high performance storage reclamation algorithm"
    url: "https://doi.org/10.1145/800020.808261"
    year: 1984
    arxiv: null
    doi: "10.1145/800020.808261"
  - title: "Correctness-preserving derivation of concurrent garbage collection algorithms"
    url: "https://doi.org/10.1145/1133981.1134022"
    year: 2006
    arxiv: null
    doi: "10.1145/1133981.1134022"
  - title: "Uniprocessor Garbage Collection Techniques"
    url: "https://doi.org/10.1007/BFb0017182"
    year: 1992
    arxiv: null
    doi: "10.1007/BFb0017182"
---

# C4: The Continuously Concurrent Compacting Collector

## One-sentence takeaway

C4 achieves pauseless, generational, always-compacting garbage collection on commodity x86-64 hardware by enforcing both marking and relocation invariants at reference-load time through a single self-healing Loaded Value Barrier (LVB), decoupling physical page release from virtual address reuse ("Quick Release"), running concurrent young and old collections simultaneously, and batching 2 MB page remaps without per-page TLB shootdowns.

## Why it matters here

In my reading this is the landmark systems paper behind modern colored-pointer concurrent compacting collectors (notably OpenJDK's ZGC) and a rich companion to the library's allocator/compaction cards (1364 Immix, 320 Mesh, 2526 Treadmill). For Anoptic and an `ano` runtime, the transferable systems craft goes beyond Java GC: (1) self-healing read barriers that CAS-repair stale handles/references on first load so subsequent reads hit the fast path; (2) separating physical backing-store release from virtual-address-space reclamation (Quick Release) for hand-over-hand compaction with a single free seed page; and (3) the stark measurement of stock Linux `mremap` TLB-shootdown collapse under multithreading (736 MB/s at 12 active threads vs. multi-TB/s with batched deferred invalidation). These bridges are mine, not the paper's.

## Key ideas

- **Loaded Value Barrier (LVB).** Unlike Brooks-style indirection barriers checked at use time, LVB checks every object reference as it is loaded from memory, enforcing two invariants in one fused barrier: the reference is marked-through (tracked via a "Not Marked Through" / NMT bit in the reference) and points to the target object's current address (not a protected relocating page). Uncorrected references can never propagate through mutators.
- **Self-healing.** Because LVB runs at load time, it knows the source memory address the reference came from. After cooperatively relocating or remapping a triggering reference, it atomically CAS-updates the source slot so future loads of that slot never trap again.
- **Quick Release and hand-over-hand compaction.** Forwarding tables live outside the "from" pages being evacuated. Once live objects are copied out of a protected 2 MB page, its physical backing store is freed immediately while its virtual address remains reserved until the next combined mark-remap pass updates all pointers. An entire generation can be compacted in one pass using a single free seed page, without survivor spaces or a 2× live-set reserve.
- **Simultaneous generational concurrency.** Young and old generations run independent concurrent mark/relocate/remap cycles at the same time. An old mark cycle piggybacks on a concurrent young cycle to receive young-to-old roots, while subsequent young cycles keep running; short collector-to-collector "interlocks" synchronize cross-generational card-mark and Klass reads without pausing mutators.
- **OS virtual-memory bottleneck on x86.** Continuous compaction requires page-mapping changes at ~100× the sustained allocation rate. Stock Linux `mremap` takes a process-wide write lock, only remaps 4 KB pages, and issues a cross-CPU TLB shootdown per remap, dropping from 43.58 GB/s (0 active threads) to 736.65 MB/s (12 active threads on a 16-core AMD Barcelona). Azul's modified Linux VM (`az_mmap`/`az_mremap` with 2 MB pages, `NO_TLB_INVALIDATE`, and `az_mbatch_commit` issuing one global TLB invalidate) raised sustainable remap throughput to 6.08–6.50 TB/s and peak batched commit rates over 740 TB/s.
- **Observed pause and throughput profile.** On a sustained 1.2 GB/s allocation benchmark with a 2.5 GB live set across heap sizes, C4 maintained low-tens-of-milliseconds response times even with little empty headroom, whereas disabling concurrent young collection (`C4-NoConcYoung`) required 24 GB of heap to stay pauseless and stop-the-world generational collectors hit multi-second pauses.

## Caveats

The x86 implementation in this paper relies on a custom Linux kernel virtual-memory subsystem (`az_mmap`, `az_mremap`, `az_mbatch_commit`) rather than stock Linux, and still uses brief sub-millisecond global safepoints at phase-change boundaries (the authors note these are already dominated by OS scheduling jitter). The paper omits the full JIT/interpreter x86 instruction-level LVB lowering details (deferring to a separate paper and brief pseudocode in Appendix A). Benchmarks are from Azul's own test bench on 2010-era AMD Barcelona / Linux 2.6.32 hardware, and raw throughput carries read-barrier overhead relative to non-barrier stop-the-world collectors.

## Links

- Author PDF (Azul Systems, as read): https://www.azul.com/sites/default/files/images/c4_paper_acm.pdf
- Mirror PDF: https://lag.net/papers/content/C4-garbage-collector.pdf
- DOI (ISMM 2011): https://doi.org/10.1145/1993478.1993491
