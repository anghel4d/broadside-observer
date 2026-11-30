---
title: "Capture of a diffusing lamb by three diffusing lions: hidden symmetry and an exact solution"
authors:
  - "M. Biroli"
year: 2026
venue: "arXiv preprint (cond-mat.stat-mech; cross-listed math.PR)"
arxiv: "2611.35079"
doi: null
source: "https://arxiv.org/abs/2611.35079"
version_reviewed: "v1"
topics:
  - "first-passage-processes"
  - "persistence-exponents"
  - "hidden-symmetry"
  - "lattice-walks"
  - "integrable-billiards"
seed_rank: 2761
seed_batch: "curiosity-2026-12-01"
reviewed: "2026-11-30"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Capture of a diffusing lamb by three diffusing lions: hidden symmetry and an exact solution"
    url: "https://arxiv.org/abs/2611.35079"
    year: 2026
    arxiv: "2611.35079"
    doi: null
see: []
---

# Capture of a diffusing lamb by three diffusing lions: hidden symmetry and an exact solution

## One-sentence takeaway

A lamb doing Brownian motion on a line, chased by three Brownian lions that start together a distance ℓ behind it, survives with probability S₃(t) ~ A (ℓ²/Dt)^{β₃}. The exponent β₃ = 0.912 878 502 087… was known only numerically for three decades. Here it is given in closed form as the smallest root of an explicit transcendental equation, because the problem turns out to have a hidden conserved quantity.

## Why it's lovely

The trick is pure geometry. In centre-of-mass coordinates the three capture walls and the three "two lions cross" planes are exactly the six diagonal mirror planes of a cube. So a classical ball bouncing inside the absorbing cone only permutes the squared components of its angular momentum, and L₁⁴ + L₂⁴ + L₃⁴ is conserved. That is a second constant of motion, so the billiard is integrable. Normally such a classical invariant dies in the wave problem, because waves diffract at the corners. Here it survives because the corner angle is exactly 2π/3. The three-lion problem then becomes the textbook problem of a spin in a cubic crystal field, which the author compares to the hydrogen atom's hidden Runge–Lenz symmetry. The same number β₃ also governs 3D Kreweras lattice walks and the energy of a hard-core impurity among three trapped bosons, so one hidden symmetry pays off in three fields. For Broadside the bridge is loose but real: this is the "find the invariant the geometry hides" move, and the cube mirror planes are the kind of structure a pursuit or game-AI search could exploit. That bridge is my reading, not the paper's.

## Key ideas

- **Setup.** One lamb and N lions perform independent 1D Brownian motions. The survival problem is the heat equation in a cone with absorbing walls x₀ = xᵢ. For N = 3 the cone is the region nearest one vertex of a regular tetrahedron inscribed in a cube.
- **Hidden invariant.** O₄ = L₁⁴ + L₂⁴ + L₃⁴ commutes with the spherical Laplacian on the cone. The θ^{-3/2} divergence that would normally appear near the corners cancels because the corner angle is 2π/3, so eigenstates carry two quantum numbers (ν, κ).
- **Reduction.** A tridiagonal recursion in the cubic crystal-field operator reduces the 2D eigenproblem on the sphere to 1D. β₃ = ν₁/2 is the smallest root of the paper's Eq. (26). The paper also gives a closed form for S₃(t) at all times and A = 0.154 612….
- **Cross-field payoff.** The return count of 3D Kreweras walks (steps (−1,0,0), (0,−1,0), (0,0,−1), (1,1,1) in the octant) grows as 4ⁿ n^{−(2β₃+3/2)}, so β₃ now has an explicit defining equation there too. Whether it is rational (equivalently, whether that generating function is D-finite) stays open.
- **Beyond three.** For four lions an exhaustive search to tenth order finds no conserved quantity that survives diffraction. A recursive construction in the Supplemental Material gives β₄ = 1.032 267 875 and β₅ = 1.125 865 77, consistent with β₃ < 1 < β₄, which is why the mean capture time is infinite for three lions but finite for four.

## Caveats

This is a v1 single-author letter, unrefereed. The acknowledgments say the calculations and simulations were prepared with Claude's help, and the Supplemental Material was drafted by Claude and is "currently being cleaned-up/reviewed by the author". The proof that the conserved quantity survives at the corners lives in that Supplemental Material. I read the letter's main text (model, symmetry argument, results table, conclusion), not the full supplement. The numerical agreement with the earlier estimate (0.912 878 50) is strong evidence, but it is not a referee's check.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.35079
- PDF: https://arxiv.org/pdf/2611.35079
- Code and simulation data: https://github.com/MarcoBiroli/lamb_lions
