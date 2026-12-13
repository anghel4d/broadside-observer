---
title: "Parallel Banding Algorithm to Compute Exact Distance Transform with the GPU"
authors:
  - "Thanh-Tung Cao"
  - "Ke Tang"
  - "Anis Mohamed"
  - "Tiow-Seng Tan"
year: 2010
venue: "Proceedings of the 2010 ACM SIGGRAPH Symposium on Interactive 3D Graphics and Games (I3D '10), pp. 83–90"
arxiv: null
doi: "10.1145/1730804.1730818"
source: "https://www.comp.nus.edu.sg/~tants/pba_files/pba.pdf"
version_reviewed: "Author PDF from the NUS project page (8 pages), read in full: introduction (1), related work on exact, approximate, PRAM and GPU EDT including JFA and SKW (2), the three facts behind dimension-by-dimension exact EDT (3), the three PBA phases (band sweeping, hierarchical merging with doubly linked lists in a texture, block coloring), complexity and the 3D/higher-dimension extension (4), experiments on parameters, site density, 2D and 3D running time and processor scaling (5), weighted centroidal Voronoi diagrams, integer medial axis and 3D morphology (6), conclusion and limitations (7)"
topics:
  - "distance-transform"
  - "euclidean-distance-transform"
  - "voronoi-diagram"
  - "signed-distance-fields"
  - "gpu-algorithms"
  - "jump-flooding"
  - "work-efficient-parallelism"
  - "centroidal-voronoi"
seed_rank: 2878
seed_batch: "archive-2026-12-14"
reviewed: "2026-12-14"
pool: "graphics"
relevance_score: 8
lineage: distance-fields
cites:
  - title: "Jump Flooding in GPU with Applications to Voronoi Diagram and Distance Transform"
    url: "https://doi.org/10.1145/1111411.1111431"
    year: 2006
    arxiv: null
    doi: "10.1145/1111411.1111431"
  - title: "A linear time algorithm for computing exact Euclidean distance transforms of binary images in arbitrary dimensions"
    url: "https://doi.org/10.1109/TPAMI.2003.1177156"
    year: 2003
    arxiv: null
    doi: "10.1109/TPAMI.2003.1177156"
  - title: "Euclidean distance mapping"
    url: "https://doi.org/10.1016/0146-664X(80)90054-4"
    year: 1980
    arxiv: null
    doi: "10.1016/0146-664X(80)90054-4"
  - title: "Optimal parallel algorithms for finding proximate points, with applications"
    url: "https://doi.org/10.1109/71.737693"
    year: 1998
    arxiv: null
    doi: "10.1109/71.737693"
  - title: "Scan Primitives for GPU Computing"
    url: "https://doi.org/10.2312/EGGH/EGGH07/097-106"
    year: 2007
    arxiv: null
    doi: "10.2312/EGGH/EGGH07/097-106"
  - title: "Parallel Prefix Sum (Scan) with CUDA"
    url: "https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda"
    year: 2007
    arxiv: null
    doi: null
see:
  - "1633-jump-flooding-in-gpu"
  - "2847-scan-primitives-for-gpu-computing"
  - "1602-parallel-prefix-sum-scan-with-cuda"
---

# Parallel Banding Algorithm to Compute Exact Distance Transform with the GPU

## One-sentence takeaway

The exact Euclidean distance transform (and discrete Voronoi diagram) of an n×n grid can be computed on a GPU with optimal O(N) total work by doing the classic dimension-by-dimension algorithm in bands: (1) 1D nearest site per row via banded left/right sweeps joined by a prefix pass across band ends, (2) per column, the "proximate sites" whose Voronoi regions cross that column via a stack sweep run per band and then merged pairwise with doubly linked lists stored in a texture, (3) colour each column's pixels from that sorted list; in their CUDA tests it beat the approximate jump-flooding (JFA) and SKW methods.

## Why it matters here

Anoptic's distance-field work (2D radiance cascades over an SDF, glyph and decal SDFs, fog-of-war and unit-clearance fields for GRID COMMAND) has leaned on jump flooding (1633), which is O(N log n) work and only approximately correct. PBA is the drop-in exact alternative at lower total work, in my reading: same input (a seed texture), same output (nearest-site index per pixel, hence distance and Voronoi id), and it scales with core count instead of with log n passes. Exactness also matters for the Voronoi id itself: if you use the nearest-site label for anything discrete (territory ownership, nearest-depot assignment, Delaunay from a discrete Voronoi diagram, which the authors cite as the case needing exactness), JFA errors become wrong answers rather than small distance errors. The bridges to radiance cascades and GRID COMMAND are mine.

## Key ideas

- **Three facts (after Kolountzakis–Kutulakos, Hayashi et al., Maurer et al.).** (1) For column i, only the nearest site in each row can matter, so the candidate set is at most n sites. (2) For three candidates sorted by row, if the bisector of a,b meets column i below the bisector of b,c, then a and c dominate b and b is not a proximate site. (3) Proximate sites own consecutive column segments in the same order as their rows, so the column can be coloured by walking a sorted list.
- **Phase 1, band sweeping.** Split rows into m1 bands; one thread per (row, band) does the two-pass sweep; only each band's first and last pixel need cross-band information, propagated with a prefix pass over the 2·m1 end pixels; interior pixels then fix up in O(1). Total O(N) work, O(log n) time with m1 = n/log n.
- **Phase 2, hierarchical merging.** Split columns into m2 bands; one thread per (column, band) runs the stack sweep for proximate sites; adjacent bands are merged bottom-up (Algorithm 1): pop from the upper stack while dominated, stop as soon as two lower-band sites are on the stack (lower sites cannot dominate each other), and splice the rest in O(1) because the lists are doubly linked, with previous/next row indices stored at pixel (i, j) of a "proximate texture". Total O(N) work regardless of m2.
- **Phase 3, block coloring.** m3 threads colour m3 consecutive pixels of a column together by checking the front two sites of the list and advancing when the second is closer: O(m3·N) worst case, so m3 is kept small. Higher dimensions repeat Phases 2 and 3 per axis, O(dN) total versus O(3^d N log n) for JFA; volumes larger than memory can be done slice by slice.
- **Numbers (CUDA, GeForce GTX 280 for 2D, Tesla C1060 for 3D).** Best parameters m1 = m2 = 16 and m3 = 16 down to 1 as textures grow from 512² to 8192²; Phase 2 dominates time and gains most from banding. Up to 9× faster than SKW on small textures (the gap narrows at large sizes) and 6× faster than JFA at 8192²; a few times faster than the approximate methods in 3D for most sizes; near-linear scaling with stream-processor count until memory bandwidth limits. Applications: an exact weighted centroidal Voronoi diagram for stippling (per-row prefix sums of chunks stored by Fact 1 then a segmented reduction, with no limit on region size) and integer-medial-axis skeletons of 1024² images at over 300 fps.

## Caveats

Phase 2 can be load-imbalanced (one merge can cost O(n)) and Phase 3 is not work-optimal for large m3; the authors say pathological inputs are hard to construct but give no worst-case timings. Performance varies with site density (they report at about 10% density), and the speedup over SKW shrinks as textures grow because SKW then has enough parallelism too. Results are 2009-era CUDA on 32-bit textures; modern GPUs with large shared memory and fast atomics may change the balance against well-tuned JFA variants, and that comparison is not in the paper. Inputs are binary images (sites on grid points); signed distance needs two passes (inside and outside) and sub-pixel sites need extra handling, which the paper does not cover. A later PBA+ release exists on GitHub.

## Links

- Author PDF (NUS, as read): https://www.comp.nus.edu.sg/~tants/pba_files/pba.pdf
- Project page: https://www.comp.nus.edu.sg/~tants/pba.html
- DOI: https://doi.org/10.1145/1730804.1730818
- PBA+ source code: https://github.com/orzzzjq/Parallel-Banding-Algorithm-plus
