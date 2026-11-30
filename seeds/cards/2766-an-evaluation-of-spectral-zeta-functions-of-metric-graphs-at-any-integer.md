---
title: "An evaluation of spectral zeta functions of metric graphs at any integer argument"
authors:
  - "Jay Jorgenson"
  - "Anders Karlsson"
  - "Lejla Smajlović"
year: 2026
venue: "arXiv preprint (math.SP; cross-listed math.CO)"
arxiv: "2611.37890"
doi: null
source: "https://arxiv.org/abs/2611.37890"
version_reviewed: "v1"
topics:
  - "spectral-geometry"
  - "metric-graphs"
  - "zeta-functions"
  - "matrix-tree-theorem"
  - "quantum-graphs"
seed_rank: 2766
seed_batch: "curiosity-2026-12-01"
reviewed: "2026-11-30"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "An evaluation of spectral zeta functions of metric graphs at any integer argument"
    url: "https://arxiv.org/abs/2611.37890"
    year: 2026
    arxiv: "2611.37890"
    doi: null
see: []
---

# An evaluation of spectral zeta functions of metric graphs at any integer argument

## One-sentence takeaway

For any finite metric graph Γ, the spectral zeta value ζ_Γ(n) = Σ μ_j^{−n} of its Laplacian is, at every positive integer n, an explicit rational function of the edge lengths. It is a ratio of weighted sums over spanning forests of the underlying graph with at most n + 1 components, with Bernoulli-number coefficients. For the circle the formula gives back Euler's ζ(2n).

## Why it's lovely

Kurasov and Sarnak showed that for rationally independent edge lengths the eigenvalues span an infinite-dimensional ℚ-vector space, and they expect them to be algebraically independent. That is about as wild as a spectrum gets. Yet every Σ 1/μ_jⁿ collapses to a finite sum over spanning forests, so it's algebraic whenever the lengths are. Kirchhoff's matrix-tree theorem shows up inside as a special case. The authors know of no other infinite spectrum, apart from arithmetic progressions (Euler) and Bessel zeros (Rayleigh), that is evaluated in closed form at every positive integer. The route is just as pretty: subdivide every edge more and more finely, and the normalised characteristic polynomials of the combinatorial graphs converge to the zeta-regularised determinant det(Δ_Γ + x). Continuous spectral data falls out of finer and finer discrete Laplacians. That is the same relation that a mesh Laplacian in a renderer or physics engine has to the smooth operator it approximates. As a chemistry bonus, ζ_Γ(1) is the Kirchhoff index, and the paper evaluates it for naphthalene. The engine bridge is my reading, not the paper's.

## Key ideas

- **Metric forest function.** Φ(x) is a sum over spanning forests F of G₀. Each forest contributes a product of sinh(√x ℓ_e)/√x over the edges not in F, times, for each component C, √x times a sum of tanh(√x ℓ/2) terms over the half-edges at C (Eq. (1)). Writing Φ = Σ P_m x^m and e_m = P_{m+1}/P₁ gives everything.
- **Theorem A.** ζ_Γ continues meromorphically with a single simple pole at s = 1/2 (residue L/2π). ζ_Γ(0) = χ(G₀)/2 − 1, and ζ_Γ(−n) = 0. ζ_Γ(n) follows from the logarithmic derivative of Φ, from Newton's recursion in the e_i, or from an explicit closed form. For example ζ_Γ(1) = P₂/P₁ (trees and two-component forests).
- **Corollary 1.** ζ_Γ(n) ∈ ℚ(ℓ₁, …, ℓ_E). With algebraic lengths every value is algebraic, and with lengths commensurate to a it lies in ℚ·a^{2n}.
- **Limit theorem.** Characteristic polynomials of edge-subdivided graphs, suitably normalised, converge to det(Δ_Γ + x). The weighted and all-minors matrix-tree theorems appear along the way.
- **Examples.** The dipole graph with two equal edges reduces to Euler's evaluation of ζ(2m). Section 10.4 computes the naphthalene Kirchhoff index (two fused hexagons).

## Caveats

This is a v1 preprint, 52 pages, unrefereed. The results are exact but specific to standard (Kirchhoff) vertex conditions. I read the abstract, introduction, Theorem A and Corollary 1, and the naphthalene and Euler-recovery pointers, not the limit-theorem proofs. I saw no AI-use statement in the text.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.37890
- PDF: https://arxiv.org/pdf/2611.37890
