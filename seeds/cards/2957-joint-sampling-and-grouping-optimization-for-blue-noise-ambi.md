---
title: "Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse"
authors:
  - "Haojie Jin"
  - "Jierui Ren"
  - "Yanchen Zhang"
  - "Sheng Li"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.36645"
doi: null
source: "https://arxiv.org/abs/2612.36645"
version_reviewed: "arXiv v1 PDF. Abstract, introduction, method and experiment setup excerpts, result table excerpt, discussion and limitations, conclusion"
topics:
  - "ambient-occlusion"
  - "ray-tracing"
  - "blue-noise"
  - "sample-reuse"
  - "vulkan"
seed_rank: 2957
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "graphics"
relevance_score: 8
---

# Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse

## One-sentence takeaway

When neighbouring pixels share traced AO occluders, blue-noise inputs alone do not give blue-noise error; jointly optimizing sample-set placement and pixel grouping offline reduces the block artifacts at the same ray budget.

## Why it matters here

A drop-in style improvement for reuse-based effects in a Vulkan renderer: the output is precomputed resources consumed by the existing estimator, and the general point (the sharing pattern is part of the sampling design) applies to other sample reuse, including probe or cascade reuse. The latter bridge is mine.

## Key ideas

- Spatial and temporal blue-noise energies are defined on the similarity of complete shared sample sets.
- Alternating value swaps and grouping swaps, annealing-style acceptance.
- Implemented in Falcor 8.0 on Vulkan with inline ray queries; 1 spp evaluation over 54 views of 8 scenes on an RTX 3080.
- Reported: fewer block artifacts, lower FLIP, cleaner denoised output and less flicker, with comparable AO-pass GPU cost.

## Caveats

- Pixelwise MSE is often higher than compact fixed grouping; the gain is in error structure and perceptual metrics.
- Fine geometry and visibility discontinuities can break reuse (shown failure case).
- Groups are fixed at 8 pixels.

## Links

- Abstract: https://arxiv.org/abs/2612.36645
- PDF: https://arxiv.org/pdf/2612.36645
