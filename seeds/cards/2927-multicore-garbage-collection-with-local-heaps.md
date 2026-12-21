---
title: "Multicore Garbage Collection with Local Heaps"
authors:
  - "Simon Marlow"
  - "Simon Peyton Jones"
year: 2011
venue: "Proceedings of the International Symposium on Memory Management (ISMM '11), pp. 21–32"
arxiv: null
doi: "10.1145/1993478.1993482"
source: "https://simonmar.github.io/bib/papers/local-gc.pdf"
version_reviewed: "Author PDF (12 pages), read in full: introduction and contributions, background on processor-local heap designs (Doligez–Leroy, Anderson, Domani et al., Manticore), measured cost of write-barrier promotion policies (Table 1), heap structure with global-to-local pointers behind a read barrier and the mark-sweep sticky heap, GHC implementation, evaluation on 24 cores, globalisation policies (Section 6.3, Table 6) and conclusion"
topics:
  - "garbage-collection"
  - "local-heaps"
  - "parallel-runtime"
  - "write-barrier"
  - "read-barrier"
  - "haskell"
seed_rank: 2927
seed_batch: "archive-2026-12-22"
reviewed: "2026-12-22"
pool: "systems"
relevance_score: 8
lineage: memory-reclamation
cites:
  - title: "A Concurrent, Generational Garbage Collector for a Multithreaded Implementation of ML"
    url: "https://doi.org/10.1145/158511.158611"
    year: 1993
    arxiv: null
    doi: "10.1145/158511.158611"
  - title: "Thread-local heaps for Java"
    url: "https://doi.org/10.1145/512429.512439"
    year: 2002
    arxiv: null
    doi: "10.1145/512429.512439"
see:
  - "2909-c4-the-continuously-concurrent-compacting-collector"
  - "2527-simple-generational-garbage-collection-and-fast-allocation"
  - "1364-immix-a-mark-region-garbage-collector-with-space-efficiency-fa"
---

# Multicore Garbage Collection with Local Heaps

## One-sentence takeaway

GHC's local-heap collector lets each core collect its own nursery without stopping the others by allowing pointers from the shared global heap into local heaps, guarded by a read barrier, plus a non-moving mark-sweep "sticky heap" for mutable objects, which avoids the viral transitive promotion that cripples classic Doligez–Leroy designs under mutation.

## Why it matters here

This is the honest, measured version of the "per-thread heaps, shared global heap" idea that every job-system engine and actor runtime is tempted by. For Anoptic's per-worker frame arenas and for ano's runtime, the key lesson is the paper's data: eagerly promoting the transitive closure on every write into shared memory cost ~30% on average even single-threaded, and the fix was a proxy/read-barrier design. The conclusion is also usefully skeptical that the gains justify the complexity, which is exactly the trade-off to weigh before building per-core heaps. It pairs with C4 (2909) as the other barrier-centric collector in the library. These engine bridges are mine, not the paper's.

## Key ideas

- **Quantifying the mutation problem.** Simulating local-heap invariants in a generational collector, "promote transitive" (Doligez–Leroy / Domani et al. invariant) cost 29.9% on average, while "promote immutable" (keep mutable objects, here thunks, young and remember the pointer) matched the baseline. Lazy evaluation makes Haskell heavy on implicit mutation via thunk updates.
- **Global-to-local pointers behind a read barrier.** Instead of globalising everything reachable on each write into the global heap, the write can leave a proxy indirection that points into the owner's local heap. A read barrier keeps other cores from following it directly, so premature promotion is avoided.
- **Sticky heap.** The local heap splits into a bump-pointer copying nursery and a mark-sweep sticky heap for objects that lack a read barrier and so must not move (mutable objects, objects with identity). This combines Doligez–Leroy (immutable, copying) with Domani et al. (mutable, mark-sweep).
- **Globalisation policy space.** Options range from globalise nothing (proxy per write), to recursive but skipping mutable objects, to a size-capped closure (described but not implemented), to the full transitive closure. On 8 cores, globalising the full transitive closure gave a +92.6% geometric-mean slowdown in elapsed time against +4.0% for globalise-nothing (Table 6).
- **Results.** Implemented in GHC and evaluated on 24 cores (four Intel Xeon E7450 processors, Windows Server 2008, 32-bit code), the local-heap collector improved performance by 15% on average at 24 cores over the parallel generational stop-the-world baseline, did best with a small (1 MB) nursery, and degraded less when cores were taken away by other processes.

## Caveats

The authors themselves say the scaling gains were "not as dramatic as we had hoped" and that it is unclear the added complexity pays off for raw parallel throughput. Pause times were not measured, and the results are tied to GHC (laziness, thunks, a pure language); whether they carry to Java or .NET is stated as open. The size-capped globalisation policy was not implemented.

## Links

- Author PDF (as read): https://simonmar.github.io/bib/papers/local-gc.pdf
- DOI: https://doi.org/10.1145/1993478.1993482
