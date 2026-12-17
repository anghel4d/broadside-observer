---
title: "Spatial Splits in Bounding Volume Hierarchies"
authors:
  - "Martin Stich"
  - "Heiko Friedrich"
  - "Andreas Dietrich"
year: 2009
venue: "Proceedings of the Conference on High Performance Graphics 2009 (HPG '09), pp. 7–13"
arxiv: null
doi: "10.1145/1572769.1572771"
source: "https://www.nvidia.com/docs/IO/77714/sbvh.pdf"
version_reviewed: "NVIDIA Research author PDF (7 pages), read in full: introduction, SAH BVH background, related splitting methods (ESC, EVH), SBVH construction algorithm, chopped binning, spatial splits vs. kD-tree splits, reference unsplitting, overlap-gated spatial split restriction (alpha), CUDA GTX 280 evaluation across seven scenes (Table 1) and future work"
topics:
  - "bvh"
  - "spatial-splits"
  - "ray-tracing"
  - "sah"
  - "gpu-rendering"
  - "acceleration-structures"
seed_rank: 2908
seed_batch: "archive-2026-12-18"
reviewed: "2026-12-18"
pool: "graphics"
relevance_score: 9
lineage: gpu-tree-construction
cites:
  - title: "On fast Construction of SAH based Bounding Volume Hierarchies"
    url: "https://doi.org/10.1109/RT.2007.4342588"
    year: 2007
    arxiv: null
    doi: "10.1109/RT.2007.4342588"
  - title: "Early Split Clipping for Bounding Volume Hierarchies"
    url: "https://doi.org/10.1109/RT.2007.4342593"
    year: 2007
    arxiv: null
    doi: "10.1109/RT.2007.4342593"
  - title: "Fast BVH Construction on GPUs"
    url: "https://doi.org/10.1111/j.1467-8659.2009.01377.x"
    year: 2009
    arxiv: null
    doi: "10.1111/j.1467-8659.2009.01377.x"
  - title: "Ray Tracing Deformable Scenes using Dynamic Bounding Volume Hierarchies"
    url: "https://doi.org/10.1145/1189762.1206075"
    year: 2007
    arxiv: null
    doi: "10.1145/1189762.1206075"
  - title: "Automatic Creation of Object Hierarchies for Ray Tracing"
    url: "https://doi.org/10.1109/MCG.1987.276983"
    year: 1987
    arxiv: null
    doi: "10.1109/MCG.1987.276983"
see:
  - "2447-on-fast-construction-of-sah-based-bounding-volume-hierarchies"
---

# Spatial Splits in Bounding Volume Hierarchies

## One-sentence takeaway

The Split BVH (SBVH) builds a standard traversable BVH over primitive references by evaluating both an object split and a kD-tree-style spatial split at each node via "chopped binning" and picking whichever lowers the Surface Area Heuristic (SAH), while gating spatial split attempts by the ratio of object-split overlap to root surface area so duplication stays near the top of the tree and memory overhead stays under 30% on typical scenes.

## Why it matters here

In my reading this is the canonical bridge between object-partitioning BVHs and space-partitioning kD-trees, and it fills a clear gap next to Wald 2007 (2447) and Karras 2012 (1240) in the GPU tree-construction lineage. For Anoptic's ray-traced or radiance-cascade scene queries and GRID COMMAND's mixed-scale worlds (large terrain/environment geometry overlapping dense unit or building clusters, much like the paper's "Bubs" scene), plain object-split BVHs suffer heavy top-level box overlap; SBVH removes that overlap without changing the GPU traversal kernel at all. The overlap-ratio gate `SA(B1 ∩ B2) / SA(B_root) > alpha` is also a clean general pattern for spending extra spatial-index work only near the top of a hierarchy where many queries pass. These engine bridges are mine, not the paper's.

## Key ideas

- **On-demand splitting during build, zero traversal change.** Instead of pre-splitting large triangles before construction (as in Early Split Clipping or the Edge Volume Heuristic), the builder operates on `(primitive, AABB)` references and chooses between the best object split and the best spatial split per node using SAH cost. The resulting tree is a plain BVH over references and runs on an unmodified BVH traversal kernel.
- **Chopped binning for spatial splits.** Because BVH child boxes tighten in all three dimensions, the spatial-split SAH cost is piecewise quadratic and need not minimize at a reference bound. Each candidate axis is divided into equidistant bins (256 in the evaluation), each storing a bin AABB plus reference entry and exit counters; primitives are clipped against bin boundaries to grow bin AABBs, and all split planes are scored in one linear pass.
- **Reference unsplitting (hybrid splits).** After finding a spatial split plane, each straddled reference is tested for "unsplitting" — placing it whole into only the left or right child — by comparing `SA(B1)·N1 + SA(B2)·N2` against putting its full box `B_ref` into one side and decrementing the other's count. This permits slight overlap when it lowers SAH cost.
- **Overlap-gated split restriction (`alpha`).** Spatial splits are only attempted when the best object split's overlap area `lambda = SA(B1 ∩ B2)` exceeds `alpha · SA(B_root)`. Because overlap is normalized to the root box, small deep nodes rarely trigger spatial splits, concentrating duplication near the top of the tree; `alpha = 10^-5` captures nearly all SAH improvement with a fraction of full-SBVH duplication.
- **Evaluation.** On seven scenes (66K to 2.17M triangles) with a CUDA ray tracer on an NVIDIA GeForce GTX 280 (primary + 4 AO rays), SBVH reduced SAH cost and overlap on every scene, kept reference overhead under 30% on six of seven scenes (203% on 45°-rotated Sponza, 103% on Bubs), and achieved 116%–215% primary-ray performance and 103%–174% AO-ray performance relative to a full-SAH BVH.

## Caveats

Spatial splits break the simple bottom-up refitting that makes regular BVHs attractive for dynamic/deformable scenes; the authors note combining spatial splits with dynamic refitting as future work. The paper focuses on hierarchy quality rather than build speed and evaluates a single-threaded unoptimized builder without parallel GPU construction times. There is no hard memory cap (rotated Sponza doubled reference count to 203%). All timings are on a 2008-era GTX 280 with CUDA 2.2 on static triangle meshes.

## Links

- Author PDF (NVIDIA Research, as read): https://www.nvidia.com/docs/IO/77714/sbvh.pdf
- DOI (HPG 2009): https://doi.org/10.1145/1572769.1572771
- Eurographics Digital Library record: https://diglib.eg.org/items/2be09ca8-645c-4404-8dcb-1ed2417c2bea/full
- HPG 2009 presentation slides: https://www.highperformancegraphics.org/previous/www_2009/presentations/stich-spatial.pdf
