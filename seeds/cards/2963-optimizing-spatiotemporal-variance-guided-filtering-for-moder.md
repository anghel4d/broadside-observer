---
title: "Optimizing Spatiotemporal Variance-Guided Filtering for Modern GPU Architectures"
authors:
  - "Rostyslav Pikulsky"
year: 2026
venue: "Journal of Computer Graphics Techniques (JCGT) Vol. 15, No. 1, pp. 20-43"
arxiv: null
doi: null
source: "https://jcgt.org/published/0015/01/02/"
topics:
  - "vulkan-realtime-rendering"
  - "radiance-cascades-gi"
  - "mesh-shaders-gpu-driven"
seed_rank: 2963
seed_batch: "craft-2026-12-25"
reviewed: "2026-12-25"
pool: "graphics"
relevance_score: 9
lineage: realtime-denoising
cites: []
see: []
---

# Optimizing Spatiotemporal Variance-Guided Filtering for Modern GPU Architectures

## One-sentence takeaway

Rearranging data layout and thread-to-pixel execution into dilation-aligned reordering groups speeds up the à-trous wavelet transform of Spatiotemporal Variance-Guided Filtering (SVGF) by 1.3–2.5× on modern GPUs without any loss in filtering quality.

## Why it matters here

Anoptic's real-time GI and denoising passes face the exact memory-bandwidth wall that stalls strided à-trous filters on modern GPUs. Because Pikulsky's optimizations preserve exact filter outputs—no quantization shortcuts, dropped taps, or degraded edge-stopping weights—they can be dropped directly into a Vulkan compute denoiser pass while keeping frame budgets predictable.

## Key ideas

- The à-trous wavelet stage of SVGF suffers severe cache-miss penalties as dilation stride `1 << iteration_index` grows across spatial iterations, because adjacent threads sample widely separated pixels.
- Reordering group-based execution remaps thread-to-pixel coordinates so threads in a workgroup process pixels separated by the current iteration's dilation stride, restoring coalesced memory access and cache locality.
- An explicit workgroup-dimension solver picks optimal 2D workgroup sizes (bounded up to 32 per axis) for each screen resolution and iteration index to minimize wasted out-of-bounds threads across big and small reordering groups.
- Ping-pong render targets for history/moments/variance plus depth/normal packing eliminate inter-frame copies and cut per-pass memory traffic; negative-depth early-out skips empty sky/miss pixels.
- Evaluated on modern GPUs (including AMD RX 7800 XT), the techniques deliver 1.3–2.5× speedup over baseline Falcor SVGF with identical output quality and no restrictions on filter parameters.

## Caveats

- Benchmarks use a simplified single-pass demodulated illumination setup (filtering direct + indirect together rather than separate passes), though the authors note the à-trous memory optimizations apply identically to multi-channel pipelines.
- Optimal workgroup sizes depend on screen resolution and iteration index, requiring shader specialization constants or lightweight pipeline variants per iteration.
- Applies to SVGF's spatial à-trous wavelet passes specifically; temporal reprojection and 7×7 variance-filtering costs remain separate.

## Links

- JCGT page: [Optimizing Spatiotemporal Variance-Guided Filtering for Modern GPU Architectures](https://jcgt.org/published/0015/01/02/)
- PDF: https://jcgt.org/published/0015/01/02/paper.pdf
