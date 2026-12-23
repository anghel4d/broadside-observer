---
title: "The Mapping Collector: Virtual Memory Support for Generational, Parallel, and Concurrent Compaction"
authors:
  - "Michał Węgiel"
  - "Chandra Krintz"
year: 2008
venue: "Proceedings of the 13th International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS XIII), pp. 141–154"
arxiv: null
doi: "10.1145/1346281.1346294"
source: "http://cs.ucsb.edu/~ckrintz/papers/mappinggc-asplos08.pdf"
version_reviewed: "UCSB author PDF (13 pages), read: abstract, introduction, related compactors (Compressor, Pauseless), MC design (page-based reclamation, unmapping scan, space overhead and fallback compaction), HotSpot generational implementation and evaluation (throughput, pause times, scalability, space overhead)"
topics:
  - "garbage-collection"
  - "compaction"
  - "virtual-memory"
  - "generational-gc"
  - "concurrent-gc"
  - "memory-management"
seed_rank: 2948
seed_batch: "archive-2026-12-24"
reviewed: "2026-12-24"
pool: "systems"
relevance_score: 8
lineage: memory-allocators
cites: []
see:
  - "2909-c4-the-continuously-concurrent-compacting-collector"
  - "1364-immix-a-mark-region-garbage-collector-with-space-efficiency-fa"
  - "2527-simple-generational-garbage-collection-and-fast-allocation"
---

# The Mapping Collector: Virtual Memory Support for Generational, Parallel, and Concurrent Compaction

## One-sentence takeaway

Dead objects tend to cluster into runs big enough to cover whole virtual-memory pages, so a collector can "compact" the old generation by unmapping fully dead pages and remapping the freed virtual space as fresh contiguous allocation area, without moving live objects or fixing up pointers.

## Why it matters here

Engine heaps, arenas and long-running simulation servers all fight fragmentation, and Anoptic's allocators sit on the same OS virtual-memory primitives. The Mapping Collector shows that compaction can be a page-table operation rather than an object-moving pass, which is attractive wherever pointers must stay stable (handles into ECS storage, lock-free readers). It is a companion to C4 (2909), which also uses virtual memory for concurrent compaction but relocates objects behind a load barrier, and to Immix (1364), which manages fragmentation at block/line granularity. The engine bridge is mine.

## Key ideas

- **Observation.** An empirical study of object demographics found unreachable objects tend to form clusters large enough to manage at page granularity.
- **Page-based reclamation.** After (parallel) marking, a scan over the liveness bitmap (about 3% of the heap) finds unreachable regions whose page-aligned interior can be returned to the OS by unmapping. Objects are never copied and pointers never updated.
- **Remapping free space.** Freed virtual ranges are remapped into a new contiguous virtual area that becomes allocation space, giving the effect of compaction (contiguous free space for fast bump allocation) while keeping the simplicity of a non-moving collector.
- **Nearly single-phase compaction.** Besides marking, MC needs one traversal of the liveness bitmap, whereas contemporary compactors used two to four phases.
- **Bounded space overhead.** Because pages are larger than most objects, some dead fragments smaller than a page are not reclaimed; the unbounded variant averaged about 5.8% overhead, and a space-bounded variant with an infrequent fallback to perfect compaction held it near 3.5%.
- **Evaluation.** Implemented as stop-the-world and concurrent collectors for the tenured generation in generational HotSpot. Versus HotSpot's compactor and the Compressor, average throughput improved by roughly 11–23% depending on configuration, and average pause times dropped by roughly half to two thirds.

## Caveats

- Only fully dead, page-aligned spans are reclaimed; scattered small garbage leaves internal fragmentation, hence the fallback compaction.
- Remapping into new virtual areas consumes address space over time, which is fine on 64-bit but was a consideration on 32-bit systems.
- Designed for the tenured generation of a managed runtime (Java); the young generation still uses copying collection.
- Evaluation is on Java benchmarks and one multiprocessor; not a native engine workload.

## Links

- Author PDF (UCSB, as read): http://cs.ucsb.edu/~ckrintz/papers/mappinggc-asplos08.pdf
- DOI (ASPLOS 2008): https://doi.org/10.1145/1346281.1346294
