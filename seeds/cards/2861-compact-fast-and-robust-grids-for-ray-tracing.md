---
title: "Compact, Fast and Robust Grids for Ray Tracing"
authors:
  - "Ares Lagae"
  - "Philip Dutré"
year: 2008
venue: "Computer Graphics Forum 27(4) (Eurographics Symposium on Rendering 2008)"
arxiv: null
doi: "10.1111/j.1467-8659.2008.01262.x"
source: "https://lirias.kuleuven.be/retrieve/650ea83c-93c0-4c57-b6d3-ead4e44b3a5d"
version_reviewed: "KU Leuven Lirias author PDF (10 pages), read in full: introduction and grid-density choice (1–2), the compact grid data structure and its two-pass build (3), the hashed grid with row-displacement perfect hashing (4), robust grid traversal (5), and results: methodology, per-scene tables, comparison with list/vector grids, bwfirt comparison with kd-trees and BVHs, parallel build, dynamic and very large scenes (6), conclusion (7)"
topics:
  - "ray-tracing"
  - "acceleration-structures"
  - "uniform-grid"
  - "counting-sort"
  - "perfect-hashing"
  - "data-oriented-design"
  - "spatial-partitioning"
seed_rank: 2861
seed_batch: "archive-2026-12-12"
reviewed: "2026-12-12"
pool: "engines"
relevance_score: 7
lineage: ray-tracing
cites:
  - title: "ARTS: Accelerated Ray-Tracing System"
    url: "https://doi.org/10.1109/MCG.1986.276715"
    year: 1986
    arxiv: null
    doi: "10.1109/MCG.1986.276715"
  - title: "Analysis of an algorithm for fast ray tracing using uniform space subdivision"
    url: "https://doi.org/10.1007/BF01905559"
    year: 1988
    arxiv: null
    doi: "10.1007/BF01905559"
  - title: "An Evaluation of Parallel Grid Construction for Ray Tracing Dynamic Scenes"
    url: "https://doi.org/10.1109/RT.2006.280214"
    year: 2006
    arxiv: null
    doi: "10.1109/RT.2006.280214"
  - title: "Ray tracing animated scenes using coherent grid traversal"
    url: "https://doi.org/10.1145/1141911.1141913"
    year: 2006
    arxiv: null
    doi: "10.1145/1141911.1141913"
  - title: "Perfect spatial hashing"
    url: "https://doi.org/10.1145/1141911.1141926"
    year: 2006
    arxiv: null
    doi: "10.1145/1141911.1141926"
see:
  - "1098-a-fast-voxel-traversal-algorithm-for-ray-tracing"
  - "1840-heuristics-for-ray-tracing-using-space-subdivision"
  - "2447-on-fast-construction-of-sah-based-bounding-volume-hierarchies"
  - "2487-perfect-spatial-hashing"
  - "1571-prefix-sums-and-their-applications"
---

# Compact, Fast and Robust Grids for Ray Tracing

## One-sentence takeaway

If a uniform grid is rebuilt from scratch every frame, it should not be a dynamic structure at all: two static arrays (`C`, one 32-bit offset per cell, and `L`, the concatenated object lists) built in two linear passes — count overlaps per cell, prefix-sum, then insert objects in reverse while decrementing offsets, i.e. a counting sort — cut grid memory about 4× against linked-list or vector grids and build faster, a row-displacement perfect hash shrinks the cell array further (up to 20:1), and keeping the closest hit across cells instead of discarding out-of-cell hits removes the classic missed-intersection bugs.

## Why it matters here

This is the cleanest statement of a pattern Anoptic and the RTS use everywhere, in my reading: "bucket N things into M cells every frame" (broad-phase collision, unit-by-tile lookup for GRID COMMAND, light or decal binning, ray-tracing grids) wants exactly this CSR layout and this count → scan → scatter build, with no per-cell allocation, sorted lists for free, and one index per cell. The paper also gives the honest performance model: the build is memory-bound (8 threads gave only 3–5× on their machine), so shrinking the footprint is what makes it fast, and single-threaded build with multithreaded traversal was their best trade. The robust-traversal fix (track the nearest hit parameter across cells and stop when the cell's exit parameter passes it) is a cheap correctness rule for any grid march we write, including voxel and SDF marches. The ano angle — the build is a histogram, an exclusive scan and a scatter, three whole-array primitives — is also my reading.

## Key ideas

- **Grid size.** Cells `M = ρN` with cubic cells (`Mi = Si·∛(ρN/V)`). Choosing ρ by *time to image* (build + render) rather than render time alone gave ρ = 4 for their scenes, below the 5–10 often quoted, and performance was not very sensitive to it. Objects are inserted by bounding box, without mailboxing.
- **Compact grid.** Linked lists cost one word per cell plus two or three per reference; dynamic arrays three words per cell plus one to two per reference. The compact grid costs exactly one word per cell and one per reference. Build: (1) count overlaps into `C`; (2) `C[i] += C[i-1]` so each entry points one past its list; (3) iterate objects in reverse, `L[--C[j]] = i` for each overlapped cell `j`. Afterwards `C` holds the start offsets, lists are sorted, and the size of cell `i`'s list is `C[i+1] − C[i]` (with one sentinel entry). They note it is essentially counting sort, with antecedents in a Haines Ray Tracing News note and a Parker method that needs an extra array.
- **Hashed grid.** Most cells are empty, and the cell array dominates memory, so `C` is replaced by a perfect hash built with Aho–Ullman row-displacement compression (originally for DFA transition tables): each row of cells is slid to the first offset where its non-empty cells do not collide, the offsets are stored per row, and one domain bit per cell marks non-empty cells. They report compression of up to 20:1 with a load factor within 2× of optimal; build time rises moderately and render time drops slightly from better locality.
- **Robust traversal.** Discarding hits outside the current cell (as in Cleary–Wyvill-style traversal) can miss triangles lying on the grid boundary or on cell planes; keeping the closest hit so far and terminating when the cell's maximum ray parameter exceeds it fixes this without ε tuning.
- **Numbers (single core of a 3 GHz Xeon X5365, C++ with STL, no SIMD).** In the bwfirt benchmark the compact grid used less memory than kd-trees (up to 10×) and BVHs (up to 2×), built in a fraction of their time, rendered between them (within 2×) and usually had a shorter time to image (up to 10×); the build is about 130 lines. Parallel build reached only about 3× and 5× speedups with 8 threads for the two scenes shown. David (56.23 M triangles): compact grid 5.81 s build + 1.74 s render, 1.17 GB. St. Matthew (372.77 M): the compact grid ran out of memory; the hashed grid took 60.75 s to image in 2.36 GB. An animated 260.72 K-triangle character rendered at 512×512 at 8.38 FPS with the compact grid (6.96 MB) and 7.34 FPS with the hashed grid (3.88 MB).

## Caveats

Uniform grids are not adaptive: the authors' own test set includes scenes that suit grids badly (Nature, Radiance scenes), and render times sit between kd-tree and BVH rather than beating them; the bwfirt kernels they compare against are described as decent rather than state of the art. All results are CPU, primary rays with diffuse shading, 2008 hardware without an integrated memory controller (which they blame for poor parallel build scaling). The hashed grid's hash construction is superlinear in the worst case (O(M^(4/3)) in the cell count). For a GPU engine the static-array build maps naturally onto histogram/scan/scatter kernels, but that port is not in the paper (my reading).

## Links

- DOI: https://doi.org/10.1111/j.1467-8659.2008.01262.x
- Author PDF (KU Leuven Lirias, as read): https://lirias.kuleuven.be/retrieve/650ea83c-93c0-4c57-b6d3-ead4e44b3a5d
