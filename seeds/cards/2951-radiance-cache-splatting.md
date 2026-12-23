---
title: "Radiance Cache Splatting: A GPU-Friendly Global Illumination Algorithm"
authors:
  - "Pascal Gautron"
  - "Jaroslav Křivánek"
  - "Kadi Bouatouch"
  - "Sumanta Pattanaik"
year: 2005
venue: "Eurographics Symposium on Rendering 2005 (Rendering Techniques), pp. 55–66"
arxiv: null
doi: "10.1145/1187112.1187154"
source: "https://cgg.mff.cuni.cz/~jaroslav/papers/2005-egsr/gautron-egsr2005-rc_splatting.pdf"
version_reviewed: "Author PDF hosted by J. Křivánek (6 pages), read in full: abstract, introduction, related GPU GI work, radiance cache splatting algorithm, GPU implementation and record computation, results (high-quality and interactive) and speedup discussion"
topics:
  - "irradiance-caching"
  - "radiance-caching"
  - "global-illumination"
  - "gpu-rendering"
  - "splatting"
  - "indirect-lighting"
seed_rank: 2951
seed_batch: "archive-2026-12-24"
reviewed: "2026-12-24"
pool: "graphics"
relevance_score: 8
lineage: irradiance-cache
cites:
  - title: "A Ray Tracing Solution for Diffuse Interreflection"
    url: "https://doi.org/10.1145/54852.378490"
    year: 1988
    arxiv: null
    doi: "10.1145/54852.378490"
see:
  - "2676-radiance-caching-for-efficient-global-illumination-computation"
  - "2880-wait-free-shared-memory-irradiance-cache"
  - "231-gi-1-0-a-fast-and-scalable-two-level-radiance-caching-scheme"
---

# Radiance Cache Splatting: A GPU-Friendly Global Illumination Algorithm

## One-sentence takeaway

Turn irradiance/radiance caching inside out: instead of asking, for each pixel, which cached records contribute to it (nearest-neighbour queries in an octree), splat each record's sphere of influence onto the image and accumulate its weighted contribution per pixel, which maps naturally onto the GPU and gave over 29× speedup versus Radiance for high-quality rendering.

## Why it matters here

Radiance cascades and probe-based GI in Anoptic are about reusing sparsely computed indirect light across pixels. This paper is an early demonstration that the reuse step, interpolating cached records, can be recast as a scatter/splat that GPUs do well, avoiding dynamic tree structures. It sits on the irradiance-cache lineage next to Křivánek's radiance caching (2676) and later real-time caching schemes (231, 2880). The Anoptic bridge is mine.

## Key ideas

- **The problem with classic caching on GPUs.** Irradiance caching alternates nearest-neighbour queries and insertions in an octree within one rendering step; GPUs of the time handled such dynamic structures poorly.
- **Gather to scatter.** For each record, project the sphere of influence around its position onto the image plane, evaluate the interpolation weight for visible points under covered pixels, keep those passing the accuracy test, and accumulate the record's contribution and weight into a radiance splat buffer.
- **Same interpolation quality.** The splatted result uses the same weighting as standard irradiance caching, and extends to radiance caching for glossy surfaces via hemispherical-basis projections.
- **GPU record computation.** Incoming radiance and gradients per record are sampled by rasterizing the hemisphere above the record; border pixels are extended to fill uncovered solid angle, improving accuracy over earlier plane-coverage corrections and keeping directional information for glossy indirect light.
- **Final image.** A fragment shader normalizes the splat buffer and combines it with GPU direct lighting and shadow maps.
- **Results.** On a Quadro FX 3400 and 3.6 GHz Pentium 4, speedups over Radiance of about 29.7× (Sibenik) and 47.1× (Sponza) at 1000×1000; glossy scenes such as the Castle rendered in about 10 s; interactive walkthroughs at 5–32 fps with progressive record insertion (at most 100 new records per frame).

## Caveats

- First-bounce indirect illumination only; multiple bounces and high-frequency BRDFs were left as future work.
- Records are still computed with CPU involvement and GPU readback, which idled the GPU (PCI-Express mitigated but did not remove the stalls).
- Test scenes are moderately complex (about 1K–66K triangles); high-quality GI was not yet real-time.
- Hardware-era specifics (2005 rasterization and readback costs) shape the performance numbers.

## Links

- Author PDF (J. Křivánek's page, as read): https://cgg.mff.cuni.cz/~jaroslav/papers/2005-egsr/gautron-egsr2005-rc_splatting.pdf
- Project page: https://cgg.mff.cuni.cz/~jaroslav/projects/rcaching/
- DOI (EGSR 2005): https://doi.org/10.1145/1187112.1187154
