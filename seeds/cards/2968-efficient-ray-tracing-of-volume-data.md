---
title: "Efficient Ray Tracing of Volume Data"
authors:
  - "Marc Levoy"
year: 1990
venue: "ACM Transactions on Graphics 9(3), pp. 245–261"
arxiv: null
doi: "10.1145/78964.78965"
source: "https://www.cs.ucdavis.edu/~ma/ECS177/papers/levoy_raytrace_vol.pdf"
version_reviewed: "Published ACM TOG Vol. 9 No. 3 (July 1990) PDF scan (17 pages), read: abstract, introduction, hierarchical spatial enumeration, adaptive ray termination, implementation/results, and conclusions"
topics:
  - "volume-rendering"
  - "ray-marching"
  - "octree"
  - "empty-space-skipping"
  - "early-ray-termination"
  - "spatial-coherence"
seed_rank: 2968
seed_batch: "archive-2026-12-26"
reviewed: "2026-12-26"
pool: "graphics"
relevance_score: 8
lineage: volume-rendering
cites:
  - title: "Display of Surfaces from Volume Data"
    url: "https://doi.org/10.1109/38.511"
    year: 1988
    arxiv: null
    doi: "10.1109/38.511"
  - title: "A Fast Voxel Traversal Algorithm for Ray Tracing"
    url: "https://doi.org/10.2312/egtp.19871000"
    year: 1987
    arxiv: null
    doi: "10.2312/egtp.19871000"
see:
  - "1069-display-of-surfaces-from-volume-data"
  - "1241-efficient-sparse-voxel-octrees"
  - "1290-ray-tracing-volume-densities"
---

# Efficient Ray Tracing of Volume Data

## One-sentence takeaway

Combining a binary occupancy octree pyramid for empty-space skipping with an opacity threshold for front-to-back early ray termination cuts volume ray-casting cost by more than an order of magnitude without fitting explicit surface geometry.

## Why it matters here

Anoptic renders volumetric media, sparse voxel structures, and signed-distance/density fields where brute-force ray marching wastes most samples in transparent space or behind already-opaque surfaces. This 1990 TOG classic—the direct algorithmic sequel to Levoy's 1988 volume-rendering formulation (1069)—introduces the two optimizations that still anchor every real-time volume and sparse-voxel ray marcher: hierarchical empty-space skipping and front-to-back adaptive ray termination. The Anoptic bridge is mine.

## Key ideas

- **Front-to-back image-order compositing.** Rays march front-to-back through a 3D scalar field, resampling shaded color and opacity at evenly spaced steps and accumulating transmittance so opacity increases monotonically along each ray.
- **Hierarchical spatial enumeration (binary pyramid / octree).** A pyramid of binary volumes encodes whether each power-of-two cell contains any non-transparent voxel. Rays traverse the pyramid top-down, stepping cleanly across empty cells at the coarsest empty level and descending to level-zero cells only where non-transparent data exists.
- **Adaptive ray termination.** Once a ray's accumulated opacity exceeds a user threshold `1 - epsilon` (e.g., `epsilon = 0.05`), tracing stops immediately because deeper voxels can contribute at most `epsilon` to the final pixel.
- **Complementary savings.** Hierarchical enumeration eliminates work in empty regions (reducing traversal tests without changing the number of composited samples), whereas early ray termination eliminates both traversal and resampling/compositing behind opaque structures.
- **Order-of-magnitude speedup.** Across medical CT and molecular electron-density datasets, the two techniques together achieve speedups of more than an order of magnitude over brute-force volume ray tracing.

## Caveats

- **Coherence-dependent gains.** Speedup depends strongly on how well the opacity transfer function partitions the volume into coherent opaque and transparent regions; diffuse, semi-transparent volumes with little empty space and slow opacity buildup see far smaller gains.
- **Transfer-function coupling.** Because the binary occupancy pyramid encodes non-zero opacity, changing the opacity classification / transfer function requires rebuilding or updating the pyramid.
- **Early-termination bias.** Setting `epsilon` too large introduces visible truncation error in semi-transparent layers; the paper evaluates `epsilon = 0.05` as a practical trade-off.

## Links

- Course archive PDF (ACM TOG 1990 scan, as read): https://www.cs.ucdavis.edu/~ma/ECS177/papers/levoy_raytrace_vol.pdf
- DOI (ACM Transactions on Graphics): https://doi.org/10.1145/78964.78965
