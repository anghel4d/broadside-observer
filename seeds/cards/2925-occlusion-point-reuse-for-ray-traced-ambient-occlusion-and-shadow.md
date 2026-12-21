---
title: "Occlusion-Point Reuse for Ray-Traced Ambient Occlusion and Shadow"
authors:
  - "Haojie Jin"
  - "Fujia Su"
  - "Zehui Lin"
  - "Chenxiao Hu"
  - "Jierui Ren"
  - "Yuqing Yuan"
  - "Yanchen Zhang"
  - "Zhongtao Wang"
  - "Yisong Chen"
  - "Kangying Cai"
  - "Guoping Wang"
  - "Sheng Li"
year: 2026
venue: "arXiv:2607.23122 [cs.GR], July 2026"
arxiv: "2607.23122"
doi: null
source: "https://arxiv.org/abs/2607.23122"
version_reviewed: "arXiv:2607.23122v1 (25 Jul 2026), full PDF read"
topics:
  - "ambient-occlusion"
  - "ray-traced-shadows"
  - "real-time-rendering"
  - "sample-reuse"
  - "multiple-importance-sampling"
  - "visibility"
seed_rank: 2925
seed_batch: "craft-2026-12-21"
reviewed: "2026-12-21"
pool: "graphics"
relevance_score: 8
lineage: ambient-occlusion
cites:
  - title: "Spatiotemporal Reservoir Resampling for Real-Time Ray Tracing with Dynamic Direct Lighting"
    url: "https://doi.org/10.1145/3386569.3392481"
    year: 2020
    arxiv: null
    doi: "10.1145/3386569.3392481"
  - title: "Spatiotemporal Variance-Guided Filtering: Real-Time Reconstruction for Path-Traced Global Illumination"
    url: "https://doi.org/10.1145/3105762.3105770"
    year: 2017
    arxiv: null
    doi: "10.1145/3105762.3105770"
see:
  - "401-horizon-based-ambient-occlusion"
  - "1374-spatiotemporal-reservoir-resampling-for-real-time-ray-tracing-wi"
  - "1376-generalized-resampled-importance-sampling-foundations-of-restir"
  - "1389-spatiotemporal-variance-guided-filtering-real-time-reconstructio"
---

# Occlusion-Point Reuse for Ray-Traced Ambient Occlusion and Shadow

## One-sentence takeaway

Reformulating ray-traced ambient occlusion and area-light shadows as integrals over first-hit *occlusion points* lets neighboring pixels share traced geometric occluders via MIS—cutting equal-spp RTAO RelMSE to 0.46× of no-reuse baselines (vs. 1.40× for final-value filtering) at ~1.08×–1.20× runtime cost for practical biased reuse.

## Why it matters here

In Anoptic's real-time Vulkan ray-tracing passes, 1–2 spp RTAO and soft area-light shadows either stay noisy or get blurred across contact boundaries by screen-space denoisers like SVGF, while light-sample reuse (ReSTIR-style) assumes visibility consistency that breaks near penumbra edges. Reusing *first-hit occluder geometry* across a local shared pixel group (size 2, 4, or 8) gives a lightweight, warp-friendly ray-reuse primitive that preserves sharp contacts and thin structures at ~20% overhead on a 2 ms 1080p budget, directly composable with downstream SVGF or radiance-cascade passes.

## Key ideas

- **Occluder-domain integral reformulation.** Instead of treating a blocked ray as a scalar visibility bit or a light sample, each hit is treated as a reusable geometric event—its first-hit occlusion point `z` and oriented normal. Both RTAO and normalized area-light shadow visibility are transformed into integrals over the first-hit occluder domain with explicit Jacobian factors.
- **MIS combination across shared pixel groups.** Pixels in a local shared group (e.g., `N ∈ {2, 4, 8}`) each trace their own primary visibility ray, then combine all `N` candidate occlusion points using Multiple Importance Sampling (MIS) weighted by induced occluder densities.
- **Unbiased vs. practical biased variants.** The unbiased estimator re-validates whether each reused point `z_j` is truly the first hit from target receiver `x_i` (proving convergence to the exact integral, at ~1.32×–3.12× runtime overhead). The practical biased variant drops cross-pixel first-hit validation rays by assuming *local first-hit occluder consistency* while retaining the exact emitter-hit test and Jacobian—more geometry-consistent near shadow boundaries than reusing light-sample visibility.
- **Measured quality and overhead.** At 10 spp equal-spp RTAO across test scenes, biased `Occ (8)` achieves an average RelMSE ratio of 0.46× relative to no-reuse RTAO, whereas final-value filtering `Filter (8)` degrades to 1.40× by blurring thin geometry and contact regions. On a 2 ms 1080p equal-time budget, biased `Occ (2)` / `Occ (4)` / `Occ (8)` add only ~7.6%–20% runtime overhead while outperforming no-reuse baselines and light-sample reuse for area shadows.

## Caveats

The practical biased estimator does not converge to the exact reference as sample count increases: when local first-hit consistency fails (e.g., across sharp geometric discontinuities or overlapping thin occluders), the fixed reuse group can exhibit residual bias and block-like artifacts. Unbiased reuse eliminates this bias but is too expensive for real-time budgets (1.3×–3.1× cost). Full direct illumination, solid-angle shadow visibility, and general emitter-area densities are derived only theoretically in the appendix without a complete direct-illumination implementation or benchmark.

## Links

- arXiv abstract: https://arxiv.org/abs/2607.23122
- PDF: https://arxiv.org/pdf/2607.23122.pdf
