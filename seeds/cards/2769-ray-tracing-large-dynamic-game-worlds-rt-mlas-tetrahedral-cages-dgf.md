---
title: "Ray Tracing Large Dynamic Game Worlds on AMD GPUs (GPC 2026), with \"Ray tracing large, dynamic worlds with RT-MLAS\""
authors:
  - "Holger Gruen"
  - "Josh Barczak"
  - "Andy Wright"
year: 2026
venue: "Graphics Programming Conference 2026 (slides, AMD) + AMD GPUOpen blog, 24 Nov 2026"
arxiv: null
doi: null
source: "https://gpuopen.com/learn/amd-rt-mlas-vulkan/"
version_reviewed: "web 2026-11-24 (blog) + GPC 2026 PDF deck"
topics:
  - "ray-tracing"
  - "acceleration-structures"
  - "vulkan"
  - "instancing"
  - "tetrahedral-cages"
  - "geometry-compression"
  - "gpu-driven-rendering"
seed_rank: 2769
seed_batch: "craft-2026-12-01"
reviewed: "2026-12-01"
pool: "graphics"
relevance_score: 8
lineage: gpu-driven-rendering
cites:
  - title: "Ray Tracing Large Dynamic Game Worlds on AMD GPUs (GPC 2026 slides)"
    url: "https://gpuopen.com/download/GPC2026_Ray_Tracing_Large_Dynamic_Game_Worlds_on_AMD_GPUs.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "Ray tracing large, dynamic worlds with RT-MLAS"
    url: "https://gpuopen.com/learn/amd-rt-mlas-vulkan/"
    year: 2026
    arxiv: null
    doi: null
  - title: "How tetrahedral cages significantly reduce BVH memory usage"
    url: "https://gpuopen.com/learn/how-tetrahedral-cages-significantly-reduce-bvh-memory-usage/"
    year: 2026
    arxiv: null
    doi: null
  - title: "AMD DGF: An Open Geometry Compression Standard"
    url: "https://gpuopen.com/learn/amd-dgf-an-open-geometry-compression-standard/"
    year: 2026
    arxiv: null
    doi: null
  - title: "[PREVIEW] Raytracing: Clustered Geometry, Partitioned TLAS, Indirect Acceleration Structure Builds"
    url: "https://devblogs.microsoft.com/directx/clas-ptlas-preview/"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2693-preview-raytracing-clustered-geometry-partitioned-tlas-indirect-accelera"
---

# Ray Tracing Large Dynamic Game Worlds on AMD GPUs (GPC 2026), with "Ray tracing large, dynamic worlds with RT-MLAS"

## One-sentence takeaway

AMD's answer to "ray tracing a big, animated world costs too much BVH memory and rebuild time" comes in three parts. Tetrahedral cages animate a coarse proxy and deform rays instead of rebuilding BLASes. RT-MLAS (`VK_AMDX_multi_level_acceleration_structure`, shipping now on RX 9000) adds up to two reusable mid-level acceleration-structure layers between BLAS and TLAS. DGF block-compresses static geometry to roughly 4 bytes per triangle. AMD's 10,000-Newton's-cradle demo drops from 47.17 MiB and a 0.97 ms rebuild (BLAS per component) to 3.62 MiB and 0.43 ms with MLAS.

## Why it matters here

Anoptic's Vulkan path already thinks in meshlets and instancing, and GRID COMMAND's battlefields are exactly the hard case here: many repeated units and props, each with a few shared animation states. Card 2693 (DXR CLAS/P-TLAS) was the cross-vendor direction. This card is the Vulkan-side counterpart you can run today, plus the design argument for when to nest rather than partition. It gives Anoptic a concrete choice for ray-traced shadows or RC/GI probe tracing over a dynamic scene. Build each unit archetype's animated pose once as an MDLAS, instance it from the TLAS, and rebuild only the partitions whose LOD changed. The GRID COMMAND mapping is my reading; the material targets AAA open worlds.

## Key ideas

- **MDLAS = nestable TLAS.** A mid-level acceleration structure holds BLAS instances and other MDLASs, up to two extra levels (three levels of instancing in the slides). Repeated assemblies such as houses made of wall, door and roof BLASes, or 10 animation offsets shared by 10k cradles, are built once and instanced. RT-MLAS reached 3.62 MiB / 0.43 ms, against 47.17 MiB / 0.97 ms for BLAS per component and 11.55 MiB / 1.60 ms for BLAS per unique cradle (RX 9070, AMD's numbers).
- **MLAS vs P-TLAS.** P-TLAS flattens partitions into one internal tree and usually traverses faster when partitions are unique and untransformed. MDLAS gives each partition its own allocation, per-partition build-or-refit decisions, nested transforms and reuse of animated hierarchies. Extra levels add traversal overhead, so the crossover favours complex scenes.
- **Tetrahedral cages.** Animate a voxel-derived tet cage, not the dense vertices (following Luton et al., HPG 2025). Each tet's piecewise-linear map is expressed as a hardware instance transform that deforms rays into rest-pose mini-BLASes. That decouples BVH and animation cost from triangle count: >40k independently animated plants (~3 billion triangles at top LOD) at 60+ FPS at 1080p on an RX 9070 XT.
- **LOD-aware rebuild policy.** In the plant demo the scene TLAS was the bottleneck. Moving to partition MDLASs made it traversal-limited. A partition with no LOD change is updated in place, one with LOD changes is rebuilt, and one with more than 30% of its plants at LOD0 is always rebuilt to keep BVH quality.
- **DGF.** A 128-byte, SAH-optimised, lossy, offline-built block format ("DGF is to geometry as DXT is to texture"). It runs about 18 B/tri uncompressed, 4.2 B at 16 bits, 2.9 B at 12 bits, and about 2.3 B with DGFS supercompression on disk. It is CLAS-compatible and preserves topology, sharp corners and UV seams. A cross-vendor Vulkan extension is in development, with native hardware decode promised on future AMD architectures.

## Caveats

RT-MLAS is an AMD-exclusive provisional (AMDX) extension. It needs RX 9000 / AI PRO R9700/R9600 and a special "Expanded Vulkan Extension Support" driver, and DX12 support is only "planned". All numbers are AMD's own demos on AMD hardware. The tet-cage technique gives approximate macro-scale deformation, needs offline cage building and clipped mini-meshes, has a watertightness "dirty trick" and does not yet combine with Nanite-style continuous LOD. AMD said its research code would come "soon", and I did not check whether it has. I read the full blog post and the slide text, not the HPG 2025 paper or the extension spec (docs.vulkan.org returned 403 to the box).

## Links

- Blog (RT-MLAS): https://gpuopen.com/learn/amd-rt-mlas-vulkan/
- GPC 2026 slides (PDF): https://gpuopen.com/download/GPC2026_Ray_Tracing_Large_Dynamic_Game_Worlds_on_AMD_GPUs.pdf
- Extension reference page: https://docs.vulkan.org/refpages/latest/refpages/source/VK_AMDX_multi_level_acceleration_structure.html
- Acceleration Structure Playground (sample app): https://github.com/GPUOpen-LibrariesAndSDKs/AccelerationStructurePlayground
- Tetrahedral cages article: https://gpuopen.com/learn/how-tetrahedral-cages-significantly-reduce-bvh-memory-usage/
- DGF overview: https://gpuopen.com/learn/amd-dgf-an-open-geometry-compression-standard/
