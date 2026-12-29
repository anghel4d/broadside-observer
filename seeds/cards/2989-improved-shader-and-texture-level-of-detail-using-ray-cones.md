---
title: "Improved Shader and Texture Level of Detail Using Ray Cones"
authors:
  - "Tomas Akenine-Möller"
  - "Cyril Crassin"
  - "Jakub Boksansky"
  - "Laurent Belcour"
  - "Alexey Panteleev"
  - "Oli Wright"
year: 2021
venue: "Journal of Computer Graphics Techniques (JCGT) Vol. 10, No. 1, pp. 1-24 (revised 2022-01-21)"
arxiv: null
doi: null
source: "https://jcgt.org/published/0010/01/01/"
version_reviewed: "JCGT page abstract and low-res PDF §1 contributions and §4 discussion"
topics:
  - "vulkan-realtime-rendering"
  - "radiance-cascades-gi"
seed_rank: 2989
seed_batch: "craft-2026-12-29"
reviewed: "2026-12-29"
pool: "graphics"
relevance_score: 9
lineage: texture-filtering-lod
cites: []
see: []
---

# Improved Shader and Texture Level of Detail Using Ray Cones

## One-sentence takeaway
NVIDIA's upgrade to ray cones gives real-time ray and path tracers stable curvature estimates past the first hit, roughness-aware cone spread, anisotropic filtering, multi-texture handling and shading LOD for indirect rays. The authors report about 10% lower frame time in a GPU path tracer, and they ship a public-domain implementation.

## Why it matters here
Once Anoptic traces any secondary rays (reflections, GI probes, path-traced references), texture mip selection at hit points goes wrong without a footprint estimate. Ray cones are the cheap, production-proven answer, used in Minecraft with RTX. This paper is the version to implement because it removes the G-buffer-only curvature limit of the original method.

## Key ideas
- More stable surface-curvature approximations that also work after the first hit, so recursive reflections are filtered correctly (§3).
- Cone spread widens with BRDF roughness, so rough bounces pick blurrier mips and run faster (§4).
- A new anisotropic-filtering method driven by ray cones, closer to what hardware rasterisation gives (§5).
- A trick to apply several textures of different sizes to one triangle at minimal cost (§6).
- Ray cones pick shading level of detail for indirect rays, not just texture LOD (§7).

## Caveats
- The ray cone packs a 4D spatial-angular footprint into 2D. The authors say it cannot model rough reflections on concave surfaces precisely, and it inherits the caustic-path limitation (bidirectional is future work).
- The ~10% frame-time gain is for their path tracer. Gains in a hybrid raster+RT engine will differ.
- Only the contribution list and the §4 discussion were read in full for this card.

## Links
- Paper page: https://jcgt.org/published/0010/01/01/
- PDF (low-res): https://jcgt.org/published/0010/01/01/paper-lowres.pdf
- PDF (full): https://jcgt.org/published/0010/01/01/paper.pdf
