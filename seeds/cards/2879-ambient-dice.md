---
title: "Ambient Dice"
authors:
  - "Michał Iwanicki"
  - "Peter-Pike Sloan"
year: 2017
venue: "Eurographics Symposium on Rendering 2017, Experimental Ideas & Implementations track, pp. 19–29"
arxiv: null
doi: "10.2312/sre.20171191"
source: "https://diglib.eg.org/server/api/core/bitstreams/cafe791b-f88a-4273-b8dc-cf50ac18636c/content"
version_reviewed: "Eurographics Digital Library PDF (11 pages), read in full: introduction on ambient cube vs SH vs spherical Gaussians (1), the icosahedron basis, branch-light indexing from an octahedron, the three reconstruction variants (hybrid cubic Bézier per channel, Bézier luminance with linear YCoCg chroma, cos²/cos⁴ SRBF lobes) (2), least-squares projection, dual bases, irradiance and windowing operators (3), results with RMSE tables, error images, delta-function and PS4 timing tests (4), limitations (5), conclusions and future work (6)"
topics:
  - "irradiance-probes"
  - "spherical-basis-functions"
  - "spherical-harmonics"
  - "ambient-cube"
  - "icosahedron"
  - "global-illumination"
  - "bandwidth-efficient-shading"
  - "radiance-cascades"
seed_rank: 2879
seed_batch: "archive-2026-12-14"
reviewed: "2026-12-14"
pool: "graphics"
relevance_score: 8
lineage: realtime-gi
cites:
  - title: "The Irradiance Volume"
    url: "https://doi.org/10.1109/38.656788"
    year: 1998
    arxiv: null
    doi: "10.1109/38.656788"
  - title: "An Efficient Representation for Irradiance Environment Maps"
    url: "https://doi.org/10.1145/383259.383317"
    year: 2001
    arxiv: null
    doi: "10.1145/383259.383317"
  - title: "Stupid Spherical Harmonics (SH) Tricks"
    url: "https://www.ppsloan.org/publications/StupidSH36.pdf"
    year: 2008
    arxiv: null
    doi: null
  - title: "All-frequency precomputed radiance transfer using spherical radial basis functions and clustered tensor approximation"
    url: "https://doi.org/10.1145/1141911.1141981"
    year: 2006
    arxiv: null
    doi: "10.1145/1141911.1141981"
  - title: "Bernstein-Bézier polynomials on spheres and sphere-like surfaces"
    url: "https://doi.org/10.1016/0167-8396(95)00030-5"
    year: 1996
    arxiv: null
    doi: "10.1016/0167-8396(95)00030-5"
  - title: "Probulator"
    url: "https://github.com/kayru/Probulator"
    year: 2016
    arxiv: null
    doi: null
see:
  - "451-the-irradiance-volume"
  - "367-an-efficient-representation-for-irradiance-environment-maps"
---

# Ambient Dice

## One-sentence takeaway

Store a probe's irradiance at the 12 vertices of an icosahedron and reconstruct any direction from only the three vertices of the spherical triangle it falls in — indexed without branches or search via the octahedron-to-icosahedron construction — using either hybrid cubic Bézier patches on values plus derivatives (27 coefficients fetched for RGB, quality near 3rd–5th order SH), cubic luminance with linear YCoCg chroma (15 fetched), or six-lobe cos²/cos⁴ RBFs that form an exact partition of unity (18 fetched, cheapest ALU, about SH3 quality); on PS4 the cheap variants cost about the same as SH2/SH3.

## Why it matters here

Anoptic's GI keeps landing on a probe or cascade grid that is sampled per pixel, and the per-sample cost is mostly memory traffic: SH3 needs all 27 coefficients for every lookup, ambient cube needs only 3 of 6 but looks poor. Ambient Dice is a local-support middle ground built for exactly that cost model, in my reading: more storage per probe (12 vertices with derivatives) in exchange for fewer fetches per lookup and no global ringing. It slots beside the irradiance volume (451) and the SH irradiance map (367) as a per-probe encoding for a 3D radiance-cascade or DDGI-style merge, and the branch-free icosahedron indexing (sign bits plus three dot products) is reusable for any per-direction table such as a direction-binned cascade interval. These Anoptic uses are mine; the paper's own setting is irradiance volumes in a shipped console engine.

## Key ideas

- **Indexing.** The icosahedron is built from an octahedron by splitting vertices, so all 12 vertices fall into three groups (±1, ±Φ, 0), (0, ±1, ±Φ), (±Φ, 0, ±1) with Φ = 1/φ. The octant sign bits pick a base triangle, and three dot products with fixed vectors decide whether the direction is in the base triangle or one of three side triangles, giving vertex indices and a triangle id with no loops (Listing 1).
- **Variant 1: hybrid cubic Bézier.** Per vertex, store the value and two tangent-plane directional derivatives; build a cubic Bézier patch per triangle from spherical barycentric coordinates (Alfeld–Neamtu–Schumaker), using the hybrid Liu–Schumaker form with the centre coefficient computed once. The angle deficit at vertices means cross-derivatives do not match exactly across edges; treating tangent gradients as if in the triangle plane looked best. RGB needs 27 fetched coefficients, the same as SH3, but with local support.
- **Variant 2: luminance-only cubic.** Convert to YCoCg, store Y with derivatives and Co/Cg as plain values interpolated linearly, so 5 values per vertex and 15 per lookup; small local tints instead of SH's large-area artifacts when mixing orders.
- **Variant 3: partition-of-unity lobes.** Clamped hemispherical cos² lobes scaled by 0.5 along the 12 vertex directions sum to one over the sphere, and so do cos⁴ lobes with a fixed scale, so any mix does too; 0.7·cos² + 0.3·cos⁴ fit best. Only six lobes are non-zero per direction; evaluation is dot products squared and squared again.
- **Projection and numbers.** Coefficients come from least squares via the Gram matrix (`Gc = Bg`, with conversion from SH or other bases and an irradiance operator via high-order SH convolution, plus windowing for de-ringing). RMSE on test environments puts even the cheap variants near SH3 and the luminance variant often near SH5; ringing is at most 3% of the peak. PS4 main pass at 1080p (Infinity Ward engine, irradiance volumes on some object classes): constant ambient 5.08 ms, SH2 5.17, SH3 5.31, AD cos²/cos⁴ 5.26, AD YCoCg spherical 5.36.

## Caveats

This is an Experimental Ideas track paper: quality is shown with RMSE tables and images on a handful of environments, and the authors themselves say RMSE can mislead (the flat Bézier variant scores better but shows tessellation seams). The basis is not rotationally invariant, and operations other than point lookup (arbitrary convolution, rotation) need more or all coefficients, where SH may win. Storage per probe is higher than SH2 (up to 12 × 3 values × 3 channels for the full variant). The timing table covers only part of one game scene, a whole main pass in which differences are 0.1–0.3 ms, and the full RGB Bézier variant was not timed. The Probulator repository linked below resolves, but its code was not reviewed here.

## Links

- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/server/api/core/bitstreams/cafe791b-f88a-4273-b8dc-cf50ac18636c/content
- DOI: https://doi.org/10.2312/sre.20171191
- Probulator (probe-basis testbed the authors cite): https://github.com/kayru/Probulator
