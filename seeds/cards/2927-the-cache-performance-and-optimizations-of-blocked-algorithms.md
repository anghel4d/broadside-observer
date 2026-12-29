---
title: "The Cache Performance and Optimizations of Blocked Algorithms"
authors:
  - "Monica D. Lam"
  - "Edward E. Rothberg"
  - "Michael E. Wolf"
year: 1991
venue: "Proceedings of the Fourth International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS IV), pp. 63–74"
arxiv: null
doi: "10.1145/106972.106981"
source: "https://suif.stanford.edu/papers/lam-asplos91.pdf"
version_reviewed: "Stanford SUIF author PDF (12 pages), read in full: introduction, direct-mapped cache blocking behavior on DECstation 3100 (N=293 vs. 300), analytic self-interference and cross-interference models (unit, constant, triangular, random strides), block-size selection algorithm, copying optimization, set-associativity and line-size evaluation (Tables 1–2, Figures 1–17), conclusions"
topics:
  - "cache-blocking"
  - "loop-tiling"
  - "memory-hierarchy"
  - "conflict-misses"
  - "data-locality"
  - "compilers"
seed_rank: 2927
seed_batch: "archive-2026-12-20"
reviewed: "2026-12-20"
pool: "systems"
relevance_score: 9
lineage: cache-locality
cites:
  - title: "I/O Complexity: The Red-Blue Pebble Game"
    url: "https://doi.org/10.1145/800076.802486"
    year: 1981
    arxiv: null
    doi: "10.1145/800076.802486"
  - title: "Strategies for Cache and Local Memory Management by Global Program Transformation"
    url: "https://doi.org/10.1016/0743-7315(88)90014-7"
    year: 1988
    arxiv: null
    doi: "10.1016/0743-7315(88)90014-7"
  - title: "A Set of Level 3 Basic Linear Algebra Subprograms"
    url: "https://doi.org/10.1145/77626.79170"
    year: 1990
    arxiv: null
    doi: "10.1145/77626.79170"
see:
  - "303-cache-oblivious-algorithms"
  - "448-game-programming-patterns-data-locality"
---

## One-sentence takeaway

Lam, Rothberg, and Wolf prove that cache conflict misses—not cache capacity—dominate blocked-algorithm performance on direct-mapped and low-associativity caches, making naive "fill the cache" tiling unstable and motivating stride-aware block sizing and contiguous block copying.

## Why it matters here

Columnar array kernels in `ano` and hot SoA simulation/spatial-grid sweeps in Anoptic live or die on L1/L2 cache reuse. This paper is the foundational proof of why a fixed tile size causes pathological cliffs at unlucky array strides (e.g., power-of-two or cache-size-resonant dimensions) and why packing/copying active tiles into a contiguous scratch buffer (the trick modern BLAS microkernels still rely on) eliminates self-interference across every problem size.

## Key ideas

- **Capacity-only tiling fails catastrophically.** Using a fixed fraction of the cache yields wildly varying miss rates across nearly identical matrix sizes (e.g., on a DECstation 3100, N=293 suffers severe self-interference compared to neighboring sizes). When a fixed block size must be chosen across arbitrary strides, the empirical optimum uses less than 10% of the cache—and that fraction shrinks further as cache size grows.
- **Analytic conflict-miss models.** The authors derive closed-form cache miss models separating *self-interference* (a block colliding with itself due to matrix stride) from *cross-interference* (collisions between distinct arrays) across four access patterns: unit stride, non-unit constant stride, triangular stride, and random stride, validated directly against simulation and hardware measurements.
- **Stride-tailored block sizing.** Choosing the largest square block that exhibits zero self-interference for the specific pair `(N, C)` (matrix leading dimension and cache size) sharply lowers both mean miss rate and variance across problem sizes, regardless of line size or associativity.
- **Copying removes self-interference entirely.** Packing the reused `B × B` submatrix into a contiguous scratch array before the inner multiply eliminates self-interference completely, allows much larger effective blocks, and delivers flat, high performance across all matrix sizes (including worst-case N=293) whenever the `O(B²)` copy cost is amortized over `O(B³)` reuse.

## Caveats

The hardware measurements and primary models target 1991 single-level direct-mapped and 2-/4-way set-associative caches (DECstation 3100) rather than modern multi-level inclusive/non-inclusive hierarchies with hardware prefetchers and TLB page-coloring effects. Copying requires sufficient arithmetic intensity (`O(B)` reuse per copied element) and extra scratch memory; for low-reuse streaming or irregular sparse kernels, the copy overhead outweighs the conflict-miss savings.

## Links

- Stanford SUIF PDF: https://suif.stanford.edu/papers/lam-asplos91.pdf
- DOI (ASPLOS IV): https://doi.org/10.1145/106972.106981
