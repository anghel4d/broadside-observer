---
title: "Radiosity in Flatland"
authors:
  - "Paul S. Heckbert"
year: 1992
venue: "Computer Graphics Forum 11(3), 181–192, 464 (Proc. Eurographics '92), September 1992"
arxiv: null
doi: "10.1111/1467-8659.1130181"
source: "https://publications.ri.cmu.edu/storage/publications/pub_files/pub1/heckbert_paul_1992_1/heckbert_paul_1992_1.pdf"
version_reviewed: "Author PDF (10 pages, with the colour plate) from the CMU Robotics Institute publications page, read in full; the Wiley version was not opened"
topics:
  - "radiosity"
  - "flatland"
  - "integral-equations"
  - "finite-elements"
  - "discontinuity-meshing"
  - "global-illumination"
  - "2d-global-illumination"
seed_rank: 2774
seed_batch: "archive-2026-12-02"
reviewed: "2026-12-02"
pool: "graphics"
relevance_score: 8
lineage: goral-radiosity
cites:
  - title: "Modeling the Interaction of Light Between Diffuse Surfaces"
    url: "https://doi.org/10.1145/800031.808601"
    year: 1984
    arxiv: null
    doi: "10.1145/800031.808601"
  - title: "The Rendering Equation"
    url: "https://doi.org/10.1145/15922.15902"
    year: 1986
    arxiv: null
    doi: "10.1145/15922.15902"
  - title: "A Progressive Refinement Approach to Fast Radiosity Image Generation"
    url: "https://doi.org/10.1145/378456.378487"
    year: 1988
    arxiv: null
    doi: "10.1145/378456.378487"
  - title: "A Rapid Hierarchical Radiosity Algorithm"
    url: "https://doi.org/10.1145/122718.122740"
    year: 1991
    arxiv: null
    doi: "10.1145/122718.122740"
  - title: "Simulating Global Illumination Using Adaptive Meshing (PhD thesis, UCB/CSD 91/636)"
    year: 1991
    arxiv: null
    doi: null
  - title: "Graphics in Flatland: A Case Study"
    year: 1983
    arxiv: null
    doi: null
see:
  - "1661-modeling-the-interaction-of-light-between-diffuse-surfaces"
  - "152-the-rendering-equation"
  - "1068-a-rapid-hierarchical-radiosity-algorithm"
---

# Radiosity in Flatland

## One-sentence takeaway

Heckbert solves diffuse global illumination exactly enough in a 2-D world to treat as ground truth. There, radiosity is plainly a finite-element (collocation) solve of a 1-D integral equation b = e + Kb over the concatenated arc length of all edges. Its errors come from where the mesh puts its nodes relative to the solution's D0/D1 discontinuities (shadow edges). Placing nodes a priori on those critical points and using linear rather than constant elements matched uniform meshing at about 1/60th of the time and memory.

## Why it matters here

Radiance Cascades in Anoptic are a 2-D-first technique, and the open question in the FMM-for-3D-RC thread is where far interactions become high-rank because of visibility. This paper is the clean 2-D reference for exactly that: a flatland scene where the kernel, its occlusion discontinuities and the exact solution can all be plotted and measured with an L2 error norm. It gives Anoptic a test harness design (a flatland ground-truth solver with analytic form factors and an objective error metric) to score RC/M2L variants against. It also gives a rule for where refinement must go: at visibility critical lines, not where sources are. These bridges are this card's reading, not claims in the paper.

## Key ideas

- **One function, one integral equation.** Parameterize every edge by arc length and concatenate them, so radiosity is a single piecewise-continuous b(s) on [0, L]. The kernel is ρ(s)·cos θi·cos θo′/(2r)·v, with 1/r falloff in flatland instead of 1/r². Its domain is a block matrix of edge pairs, with occlusion discontinuities tracing hyperbolas in (s, s′) space and singularities at reflex corners.
- **Neumann series = bounces.** With reflectance < 1 the operator norm is < 1. The i-th term Kⁱe is light after exactly i hops, and "local illumination" is just the truncation e + Ke.
- **Classic radiosity is collocation.** The usual form-factor matrix Aij = Iij − ρi·Fij with constant elements is exactly the collocation method. Galerkin is the costlier alternative. Radiosity matrices here are diagonally dominant, non-symmetric and moderately sparse (10–40% dense in the tests), because each edge sees only part of the scene.
- **Discontinuity orders.** A Dk discontinuity breaks the k-th derivative. Touching objects give D0 (hard) shadow edges, and soft shadows give D1. Resolve every discontinuity up to the element degree and no higher. D0 points come from edge intersections (O(m log m)); D1 critical points are where an edge point is collinear with two visible edge endpoints. There are O(m²) of them, found in O(m³) by ray casting or O(m² log m) with radial sweeps.
- **Gouraud elements don't help accuracy.** Solving with constant elements and then interpolating for display was objectively no more accurate than constant elements throughout, though it looks smoother. Discontinuity meshing plus linear elements was over 10× more accurate on fine meshes. On the test scene, 91 equations took 73 KB and 1.3 s, against 775 equations, 4.5 MB and 74 s for uniform meshing at equal error. Matrix construction was ~80% of CPU time.

## Caveats

Diffuse, opaque, static, non-participating scenes only; everything is 2-D, and the 3-D generalization is deferred to Heckbert's separate 1992 discontinuity-meshing workshop paper. Results are from one interactive SGI/HP research program on small scenes (100 elements re-solve in about a second, 1000 take minutes). The 60× figure is one test case, not a general bound. Hierarchical and multigrid solvers are only named as open combinations. The RC/FMM/test-harness bridges are this card's reading.

## Links

- DOI: https://doi.org/10.1111/1467-8659.1130181
- PDF (author copy, CMU RI, as read): https://publications.ri.cmu.edu/storage/publications/pub_files/pub1/heckbert_paul_1992_1/heckbert_paul_1992_1.pdf
- CMU RI record: https://publications.ri.cmu.edu/radiosity-in-flatland
