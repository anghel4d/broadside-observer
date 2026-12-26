---
title: "Shallow Bounding Volume Hierarchies for Fast SIMD Ray Tracing of Incoherent Rays"
authors:
  - "Holger Dammertz"
  - "Johannes Hanika"
  - "Alexander Keller"
year: 2008
venue: "Computer Graphics Forum 27(4) (Eurographics Symposium on Rendering 2008), pp. 1225–1233"
arxiv: null
doi: "10.1111/j.1467-8659.2008.01261.x"
source: "https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.100/institut/Papers/QBVH.pdf"
version_reviewed: "University of Ulm author PDF (8 pages), read in full: Section 1 (packet vs. incoherent ray tracing), Section 2 (128-byte SoA QBVH node layout, binary-to-4-ary flattening, branch-free SIMD child sorting, triangle SIMD caching), Section 3 (full-renderer benchmarks on Conference/Interior/Power Plant, Tables 2–5, memory-bounded performance), Sections 4–6 (point-light shadow entry-point caching, conclusions)"
topics:
  - "bvh"
  - "qbvh"
  - "simd"
  - "ray-tracing"
  - "acceleration-structures"
  - "data-oriented-design"
seed_rank: 2929
seed_batch: "archive-2026-12-20"
reviewed: "2026-12-20"
pool: "graphics"
relevance_score: 9
lineage: gpu-tree-construction
cites:
  - title: "On fast Construction of SAH based Bounding Volume Hierarchies"
    url: "https://doi.org/10.1109/RT.2007.4342588"
    year: 2007
    arxiv: null
    doi: "10.1109/RT.2007.4342588"
  - title: "Instant Ray Tracing: The Bounding Interval Hierarchy"
    url: "https://doi.org/10.2312/EGWR/EGSR06/139-149"
    year: 2006
    arxiv: null
    doi: "10.2312/EGWR/EGSR06/139-149"
  - title: "Automatic Creation of Object Hierarchies for Ray Tracing"
    url: "https://doi.org/10.1109/MCG.1987.276983"
    year: 1987
    arxiv: null
    doi: "10.1109/MCG.1987.276983"
see:
  - "2447-on-fast-construction-of-sah-based-bounding-volume-hierarchies"
  - "2908-spatial-splits-in-bounding-volume-hierarchies"
  - "1036-decoupling-data-layouts-from-bounding-volume-hierarchies"
  - "1063-memory-efficient-bounding-volume-hierarchies-with-merged-nodes"
---

## One-sentence takeaway

Dammertz, Hanika, and Keller introduce the 4-wide Quad BVH (QBVH), storing four SoA child bounding boxes in a single 128-byte cache-aligned node so a single incoherent ray utilizes 4-wide SIMD lanes directly without requiring coherent ray packets.

## Why it matters here

Modern Embree, PBRT, and Vulkan/CPU ray-query engines all descend from this wide-BVH SoA design. For Anoptic's CPU/GPU spatial queries (visibility, AI line-of-sight, radiance-cascade probes, incoherent secondary rays), collapsing a binary SAH tree into a 4-wide (or 8-wide) SoA node halves memory footprint, cuts inner-node traversals by ~2.4–3.4×, and keeps SIMD lanes saturated even when rays diverge completely.

## Key ideas

- **128-byte SoA node layout.** Each `SIMD_BVH_Node` packs four child AABBs in structure-of-arrays layout (`float bbox[2*4*3]`), four signed 32-bit child indices (`int child[4]`, sign bit distinguishing leaves from inner nodes so leaves need no separate node allocation), three split-plane axes (`axis0, axis1, axis2`), and one padding/flag int—exactly 128 bytes (two 64-byte cache lines) in a flat linear array.
- **Construction by flattening binary SAH trees.** Build a standard binary BVH (e.g., 8-bin min-max SAH) and collapse every two levels into one 4-ary node, discarding intermediate levels. This roughly halves tree memory (e.g., on the 12M-triangle Power Plant, QBVH uses **185 MB** vs. 392 MB for kd-tree and 206 MB for BIH) while reducing inner-node steps per ray from 59.1 (kd-tree) and 141.4 (BIH) down to **24.5**.
- **Branch-free SIMD ordered traversal + triangle caching.** Using the three stored split axes and the signs of the ray direction components, the four child indices are ordered front-to-back via branch-free SIMD masking/swizzling. Intersecting 4-wide SIMD triangle batches in leaves (`QBVH`) beats non-cached `ncQBVH`, BIH, and kd-tree in total time-to-image across Conference (85.0s vs. 113.7s kd / 139.3s BIH), Interior (81.1s vs. 107.3s / 131.1s), and Power Plant (94.7s vs. 118.5s / 143.6s).
- **Graceful degradation under tight memory bounds.** Under strict a-priori memory budgets where kd-trees fail to build or collapse in speed (e.g., 5 MB on Conference), QBVH continues to build and render robustly.

## Caveats

All benchmarks were single-threaded on a 2008 4-wide SSE Intel Core 2 (2.33 GHz) inside a CPU path tracer; 8-wide AVX2/GPU warp widths later motivated BVH8 and compressed quantized wide nodes (see 1063). Flattening a binary tree can leave partially filled nodes (wasted SIMD lanes) when subtrees terminate early, and storing 8 triangles per leaf increases average triangle intersections per ray slightly (32.6 vs. 29.0 for kd-tree on Power Plant), relying on SIMD leaf intersection to win on wall time.

## Links

- University of Ulm author PDF: https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.100/institut/Papers/QBVH.pdf
- DOI (CGF / EGSR 2008): https://doi.org/10.1111/j.1467-8659.2008.01261.x
