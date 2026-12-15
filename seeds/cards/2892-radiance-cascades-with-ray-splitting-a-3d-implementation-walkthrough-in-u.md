---
title: "Radiance Cascades with Ray Splitting: a 3D implementation walkthrough in Unreal (Split Radiance Cascades)"
authors:
  - "Jack Tollenaar"
year: 2026
venue: "jacktollenaar.top article, 27 Oct 2026 (RSS pubDate); companion plugin github.com/Twenmod/UERadianceCascades (Unreal 5.8.2)"
arxiv: null
doi: null
source: "https://www.jacktollenaar.top/articles/split-rc.html"
version_reviewed: "article read in full as fetched 2026-12-15; plugin README and repository metadata (created 2 Sep 2026, last push 30 Oct 2026, no license file)"
topics:
  - "radiance-cascades"
  - "split-rc"
  - "sparse-probes"
  - "gpu-hash-tables"
  - "stable-hash-table"
  - "multi-bounce-gi"
  - "hlsl"
seed_rank: 2892
seed_batch: "craft-2026-12-15"
reviewed: "2026-12-15"
pool: "graphics"
relevance_score: 7
lineage: radiance-cascades
cites:
  - title: "Split Radiance Cascades: Real-Time Global Illumination via Sparse Radiance Probes"
    url: "https://arxiv.org/abs/2607.20384"
    year: 2026
    arxiv: "2607.20384"
    doi: null
  - title: "Radiance Cascades: Building Real-Time Global Illumination (jason.today)"
    url: "https://jason.today/rc"
    year: 2024
    arxiv: null
    doi: null
  - title: "UERadianceCascades (Unreal plugin implementing the article)"
    url: "https://github.com/Twenmod/UERadianceCascades"
    year: 2026
    arxiv: null
    doi: null
see:
  - "208-split-radiance-cascades-real-time-global-illumination-via-sp"
  - "1112-radiance-cascades-building-real-time-global-illumination"
---

# Radiance Cascades with Ray Splitting: a 3D implementation walkthrough in Unreal (Split Radiance Cascades)

## One-sentence takeaway

A pass-by-pass HLSL walkthrough of 3D Radiance Cascades with ray splitting: hash-allocate sparse probes only where the screen sees surfaces, build coarser cascades by halving probe keys, trace one full ray per pixel from the reconstructed surface and deposit it into every cascade interval it crossed, merge top-down with transmittance and quality-weighted trilinear parents, then add distance LODs, a stable hash table for temporal accumulation and a secondary probe cache for infinite bounces. The author reports about 2 ms for RC itself in San Miguel on a laptop RTX 5070, with tracing the dominant cost.

## Why it matters here

The library already has the Split RC paper (card 208) and a WebGPU audit of it (card 2825). Neither is a code-level build order. This article is: every pass is a short compute or ray-generation shader with its buffers named, written by someone who shipped it as an Unreal plugin. Two pieces fill gaps for an Anoptic implementation. One is the stable hash table, an indirection layer with a free list and per-probe lifetimes so a probe keeps its slot across frames, which is what makes temporal accumulation possible with sparse probes. The other is the secondary probe cache, placed at least 2 LODs up in the same table, which turns one real bounce per frame into multi-bounce GI that also reaches off-screen geometry the primary rays hit. The cost split also says where Anoptic's budget would go: the rays, not the cascades. The Anoptic framing is mine.

## Key ideas

- **Sparse probes by hashing.** Each pixel reconstructs its world position, rounds it to a cell, packs the cell into a 64-bit key, inserts it into a GPU hash table and appends new slots to an active list for indirect dispatch. Higher cascades are filled from the probes just allocated, not from pixels: halve the cell (`Cell >> 1`) and insert, and the table removes duplicates. The article uses 4 cascades.
- **Rays from the surface, binned by hit distance.** Grid probes sit off the surface, so some rays start underground (over-occlusion and leaks). Instead, one hemisphere ray per pixel starts at the reconstructed point, offset along the normal. The cascade it hit in is `ceil(max(0.5·log2(hitT / (kC0Len·voxel)), 0))`, clamped to the top cascade. Radiance is deposited in that cascade's direction bin, and a transmittance count in every lower cascade, since the ray crossed those intervals. Directions grow per cascade (`BaseDirections << cascade`, 32 bins at cascade 0), and float sums use fixed-point `InterlockedAdd` because the values are non-negative.
- **Merge top-down.** Each bin adds its parent's radiance, from the 4 matching parent directions, scaled by its own transmittance, so light behind a wall in a nearer interval does not leak forward. Parents are the 8 surrounding coarser probes with 0.75/0.25 per-axis trilinear weights, skipping missing probes (the grid is sparse) and weighting by deposit count (probe quality). The output pass blends direction bins by N·L.
- **Distance LODs.** The level from Chebyshev distance to the camera, `ceil(log2(radius / LevelBaseDist))`, doubles voxel size per level with the same direction count, and the level index is packed into the key. At seams, probes of both levels are allocated and rays are binned into both with complementary weights.
- **Stable table and temporal accumulation.** The table stores indices into a data list. A pre-pass re-adds surviving probes at the same index, decrements lifetimes, clears and frees expired ones, and lifetimes reset when a probe is used. Because probes are spatially stable, accumulation causes no reprojection smearing, only slower response to lighting changes.
- **Multi-bounce and tuning.** Primary hit positions spawn a secondary ray. Secondary probes allocated at those hits sample the cache each frame, so bounces stack over frames. Suggested improvements: R2 or blue-noise directions indexed by deposit count, group-shared merging, skipping a share of pixels per frame, and cheaper SDF, voxel or screen-space rays.

## Caveats

This is a single-author blog tutorial, and the author says the code is simplified for clarity "so might not fully work". The only performance figures are the San Miguel ones on one laptop GPU (about 2 ms RC, about 13 ms ray tracing at 2 spp, 1 primary and 1 bounce, and about 2 ms to deposit rays), without a breakdown by resolution or probe size. The world-space path needs hardware ray tracing and SM6. The plugin repository has no license file, so the code is for reading, not copying. I did not check the article against the paper's equations; card 2825 covers that audit.

## Links

- Article: https://www.jacktollenaar.top/articles/split-rc.html
- Plugin repository: https://github.com/Twenmod/UERadianceCascades
- Split RC paper: https://arxiv.org/abs/2607.20384
- RSS feed (publication date): https://www.jacktollenaar.top/feed.xml
