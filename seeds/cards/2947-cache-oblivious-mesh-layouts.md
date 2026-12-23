---
title: "Cache-Oblivious Mesh Layouts"
authors:
  - "Sung-Eui Yoon"
  - "Peter Lindstrom"
  - "Valerio Pascucci"
  - "Dinesh Manocha"
year: 2005
venue: "ACM SIGGRAPH 2005 Papers (ACM Transactions on Graphics 24(3))"
arxiv: null
doi: "10.1145/1186822.1073278"
source: "https://digital.library.unt.edu/ark:/67531/metadc875657/m2/1/high_res_d/878195.pdf"
version_reviewed: "LLNL technical-report copy UCRL-JRNL-211774 (dated 28 April 2005, marked ACM Transactions on Graphics; 10 pages), read: abstract, introduction, related work, cache-oblivious metric derivation (Section 4), multilevel minimization, application results and Section 7 limitations"
topics:
  - "mesh-layout"
  - "cache-oblivious"
  - "cache-coherence"
  - "out-of-core"
  - "bounding-volume-hierarchies"
  - "multiresolution"
  - "data-layout"
seed_rank: 2947
seed_batch: "archive-2026-12-24"
reviewed: "2026-12-24"
pool: "graphics"
relevance_score: 8
lineage: data-layout
cites:
  - title: "Cache-Oblivious Algorithms"
    url: "https://doi.org/10.1109/SFFCS.1999.814600"
    year: 1999
    arxiv: null
    doi: "10.1109/SFFCS.1999.814600"
see:
  - "303-cache-oblivious-algorithms"
  - "2240-linear-speed-vertex-cache-optimisation"
  - "345-structure-of-arrays-and-data-layout-for-simd"
---

# Cache-Oblivious Mesh Layouts

## One-sentence takeaway

Reorder the vertices and triangles of a huge mesh (and of its bounding-volume or multiresolution hierarchy) with a probabilistic, cache-parameter-free metric on edge spans, computed by an out-of-core multilevel minimization, and coherent traversals get 2–20× faster with no change to the runtime code.

## Why it matters here

Anoptic streams large meshes, terrain and BVHs through CPU caches and GPU memory, and ano-style columnar data lives or dies by layout. This paper is the mesh-specific case of the cache-oblivious idea (303): instead of tuning for one cache size or one traversal order, it optimizes a layout that stays coherent across the whole memory hierarchy, which is the same question as how to lay out ECS chunks, meshlets or BVH nodes so that whatever pass touches them next finds neighbours nearby. The library already records the 2006 TVCG follow-up "Mesh Layouts for Block-Based Caches" as a screened near-keeper; this is the original SIGGRAPH 2005 formulation. The Anoptic bridge is mine.

## Key ideas

- **Layout as graph ordering.** A mesh is a graph; a layout is a linear order of its vertices. The *edge span* of an edge is the distance between its endpoints in that order, and cache misses are modelled from the distribution of edge spans.
- **Cache-oblivious metric.** Rather than assuming a cache size or block size, the expected miss count is written as a weighted sum over edge spans with cache-miss-ratio weights. Under invariance and monotonicity assumptions on those ratios, a local permutation is beneficial exactly when it reduces a weighted edge-span quantity, which favours layouts with many short spans and a "space-filling" character not biased toward one traversal direction.
- **Out-of-core multilevel minimization.** The combinatorial optimization is solved by coarsening the graph, optimizing, and refining, mapping files in pieces to handle meshes of hundreds of millions of triangles (e.g. a 372M-triangle, 9.6 GB scanned model).
- **Hierarchies too.** The graph is augmented with edges for spatial locality and parent–child relations so the same method lays out vertex hierarchies and bounding volume hierarchies.
- **Results without runtime changes.** Averaged over layouts, the authors report over an order of magnitude improvement for isocontour extraction, about 5× rendering throughput for view-dependent rendering of multiresolution meshes, and about 2× for BVH collision queries, across CAD, scanned, isosurface and terrain models.

## Caveats

- The invariance and monotonicity assumptions on cache-miss ratios may not hold for every application, and the multilevel minimization is heuristic, not globally optimal (Section 7).
- Gains are largest when runtime is dominated by data access; compute-bound passes benefit little.
- The model assumes "reasonably coherent" access; adversarial or random access patterns see less benefit.
- The reviewed copy is the LLNL report version of the SIGGRAPH 2005 paper; the TVCG 2006 journal extension adds block-based-cache specifics.

## Links

- LLNL report PDF (UCRL-JRNL-211774, as read): https://digital.library.unt.edu/ark:/67531/metadc875657/m2/1/high_res_d/878195.pdf
- DOI (ACM SIGGRAPH 2005 Papers): https://doi.org/10.1145/1186822.1073278
