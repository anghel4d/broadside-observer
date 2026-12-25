---
title: "Fast Bilateral Filtering for the Display of High-Dynamic-Range Images"
authors:
  - "Frédo Durand"
  - "Julie Dorsey"
year: 2002
venue: "ACM Transactions on Graphics 21(3) (SIGGRAPH 2002), pp. 257–266"
arxiv: null
doi: "10.1145/566654.566574"
source: "https://people.csail.mit.edu/fredo/PUBLI/Siggraph2002/DurandBilateral.pdf"
version_reviewed: "Author preprint PDF (MIT CSAIL, 10 pages), read: abstract, introduction, Section 4 robust-statistics / 0-order anisotropic diffusion unification, Section 5 piecewise-linear FFT & downsampling acceleration, and results/discussion"
topics:
  - "bilateral-filtering"
  - "tone-mapping"
  - "hdr"
  - "edge-preserving-filtering"
  - "robust-statistics"
  - "image-processing"
seed_rank: 2969
seed_batch: "archive-2026-12-26"
reviewed: "2026-12-26"
pool: "graphics"
relevance_score: 8
lineage: edge-aware-filtering
cites:
  - title: "Bilateral Filtering for Gray and Color Images"
    url: "https://doi.org/10.1109/ICCV.1998.710815"
    year: 1998
    arxiv: null
    doi: "10.1109/ICCV.1998.710815"
see:
  - "2337-real-time-edge-aware-image-processing-with-the-bilateral-grid"
  - "2963-optimizing-spatiotemporal-variance-guided-filtering-for-moder"
---

# Fast Bilateral Filtering for the Display of High-Dynamic-Range Images

## One-sentence takeaway

Decomposing an HDR log-luminance image into a large-scale base layer and a detail layer via an edge-preserving bilateral filter—accelerated by piecewise-linear intensity discretization, FFT convolution, and spatial downsampling—compresses extreme contrast without halo artifacts at a fraction of brute-force cost.

## Why it matters here

Edge-preserving bilateral filtering is foundational to both HDR tone mapping and modern real-time path-tracing denoisers (such as SVGF, 2963) in Anoptic. This SIGGRAPH 2002 paper unified bilateral filtering with robust M-estimators / 0-order anisotropic diffusion and introduced the piecewise-linear intensity-slicing trick that directly led to the bilateral grid (2337) and real-time GPU edge-aware filters. The Anoptic bridge is mine.

## Key ideas

- **Two-scale base/detail HDR decomposition.** Working in log-intensity space, a bilateral filter extracts a piecewise-smooth base layer that preserves strong contrast edges while smoothing local variation; only the base layer's dynamic range is compressed, and the untouched detail layer is added back, preventing the dark/bright halos caused by linear Gaussian blur.
- **Unification with robust statistics and anisotropic diffusion.** The authors show that bilateral filtering is equivalent to 0-order anisotropic diffusion with large spatial support and belongs to the class of robust M-estimators; replacing the range kernel with a Tukey biweight or Gaussian influence function rejects intensity outliers cleanly across edges.
- **Piecewise-linear acceleration via FFT.** Although bilateral filtering is non-linear and signal-dependent, fixing a discrete reference intensity `i_j` turns both the numerator and normalization weight into ordinary spatial convolutions (`H_j = G_j * I` and `K_j = G_j` convolved with spatial kernel `f`). Evaluating across `NB_SEGMENTS = (max(I) - min(I)) / sigma_r` slices with FFTs and linearly interpolating between adjacent slices replaces `O(n^2)` spatial work with `O(n log n)` per slice.
- **Spatial downsampling.** Because the spatial kernel `f` is wide and smooth, computing the convolutions on a nearest-neighbor downsampled image (preserving the intensity histogram) and upsampling yields large additional speedups—the paper reports no visible artifacts up to downsampling factors of 10–25 on a 576×768 image (where full-scale filtering took 173 s).

## Caveats

- **No formal error bound.** The authors explicitly note that a formal approximation-error analysis for both the intensity-segment discretization and the spatial downsampling remains future work; their quality claims are empirical.
- **Diminishing returns at extreme downsampling.** Beyond downsampling factors of roughly 10–25, upsampling and linear interpolation dominate runtime so further downsampling yields no speedup.
- **Superseded in raw GPU speed by later structures.** While this paper launched fast bilateral filtering, later GPU pipelines typically use the bilateral grid (2337), separable approximations, or à-trous wavelet filters (2963) rather than FFTs.

## Links

- Author PDF (MIT CSAIL, as read): https://people.csail.mit.edu/fredo/PUBLI/Siggraph2002/DurandBilateral.pdf
- DOI (ACM Transactions on Graphics / SIGGRAPH 2002): https://doi.org/10.1145/566654.566574
