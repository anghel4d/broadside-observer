---
title: "The sausage conjecture in dimensions five and higher"
authors:
  - "Rory Stolzenberg"
year: 2026
venue: "arXiv preprint (math.MG), with a complete Lean 4 formalization"
arxiv: "2612.12173"
doi: null
source: "https://arxiv.org/abs/2612.12173"
version_reviewed: "v1, 7 Dec 2026 (abstract, §1 introduction including the local inequality, formal-proof and computation overviews, §10 kernel and axioms, 'Use of AI and status of the proof', references)"
topics:
  - "finite-sphere-packings"
  - "sausage-conjecture"
  - "voronoi-cells"
  - "computer-assisted-proof"
  - "interval-arithmetic"
  - "lean4"
  - "formalized"
  - "ai-assisted-math"
seed_rank: 2852
seed_batch: "curiosity-2026-12-11"
reviewed: "2026-12-10"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "The sausage conjecture in dimensions five and higher"
    url: "https://arxiv.org/abs/2612.12173"
    year: 2026
    arxiv: "2612.12173"
    doi: null
  - title: "Finite packings of spheres"
    url: "https://doi.org/10.1007/PL00009341"
    year: 1998
    arxiv: null
    doi: "10.1007/PL00009341"
  - title: "A proof of the Kepler conjecture"
    url: "https://doi.org/10.4007/annals.2005.162.1065"
    year: 2005
    arxiv: null
    doi: "10.4007/annals.2005.162.1065"
  - title: "A formal proof of the Kepler conjecture"
    url: "https://doi.org/10.1017/fmp.2017.1"
    year: 2017
    arxiv: null
    doi: "10.1017/fmp.2017.1"
see: []
---

# The sausage conjecture in dimensions five and higher

## One-sentence takeaway

L. Fejes Tóth's 1975 sausage conjecture says that in every dimension d ≥ 5, the n-ball packing whose convex hull plus a unit ball has the least volume is a straight "sausage" of touching balls, and uniquely so. It is now proved for every d ≥ 5 (new for 5 ≤ d ≤ 39), by a local inequality on Voronoi cells plus interval-arithmetic certificates. The whole argument is formalized in Lean 4 and kernel-checked from the three standard axioms. The paper states that the mathematics, code, formalization and text were produced by Claude models under the direction of an author who is not a mathematician.

## Why it's lovely

The shape of the problem is pure delight. In 2D three balls in a triangle beat a line, and in 3D and 4D clusters eventually win again, in 3D at n = 56 and n ≥ 58, and in 4D at n = 375,769, n = 338,196 and every n ≥ 516,946 (Wills called this abrupt change the "sausage catastrophe"). Yet from d = 5 on, the humble line is always best. The new trick is a fair way to share the end caps. Betke and Henk had shown in 1998 that assigning the extra ball volume κ_d to two "end" cells cannot work in low dimensions; they wrote that "a nonlocal method has to be applied". Stolzenberg instead gives each centre a share θᵢκ_d in proportion to the solid angle of its normal cone. These are the vertex terms of Steiner's formula, and they sum to exactly 1, so the per-cell inequalities add up *exactly* to the conjecture.

For Anoptic the object is literally a capsule collider: conv C + B^d is the Minkowski sum of a point set with a ball, the swept-sphere volume engines use for collision. For the AI-maths thread it is a new high-water mark, and the provenance is unusually honest. 149,978 Lean modules (21.5 GB of source, more than 5,800 core-hours to compile) are reduced to one human judgement: do the statements in a short `Standalone.lean` say what the theorems say? Martin Henk read them and says they do.

## Key ideas

- **Statement.** For any packing of n unit balls in ℝ^d (d ≥ 5) with centre set C: V(conv C + B^d) ≥ 2(n−1)κ_{d−1} + κ_d, with equality iff C is a sausage (collinear, consecutive centres at distance 2).
- **Local margin.** μᵢ = (2 − K_d)θᵢ + V(Dᵢ)/κ_{d−1} − 2 with K_d = κ_d/κ_{d−1}, where Dᵢ is the truncated Voronoi cell. Σμᵢ equals the volume surplus over the sausage, so it suffices that μᵢ ≥ 0 for every cell. Every sausage cell has μᵢ = 0, and the regular triangle, which defeats the old allocation for d ≤ 11, has μᵢ > 0 for all d ≥ 3.
- **Certified computation.** Ten families of inequalities: cap integrals, a discretised minimisation over distribution functions solved exactly by dynamic programming on grids up to 9,600 × 38,400, and branch-and-bound over configurations in d = 5–7. All are used only for d ≤ 129. For d ≥ 130 a single check at d = 100 is carried upward by monotonicity.
- **Formal proof.** Lean v4.35.0-rc3 + Mathlib. Theorems 1.1 and 1.2 depend only on propext, Classical.choice and Quot.sound, with no `decide +native`, so no compiled-code axiom. A second, independent kernel (nanoda) accepted a sample of 180 modules. The d = 24 case was rebuilt and checked independently in the Palomar registry.
- **Side result.** For 5 ≤ d ≤ 41 it also gives the Bezdek–Lángi conjecture on totally separable packings.

## Caveats

No human mathematician has checked the written arguments; the paper says so explicitly. The trust story rests on the Lean kernel, the three axioms and Henk's reading of the statements. I read the introduction, the formal-proof sections and the AI statement, not the 100-plus pages of estimates. The capsule-collider bridge is my framing. The d ≥ 40 range was already covered by Betke–Henk (d ≥ 42) and Chun–Henk (d ≥ 40, in a thesis).

## Links

- arXiv abstract: https://arxiv.org/abs/2612.12173
- PDF: https://arxiv.org/pdf/2612.12173
- Lean formalization: https://github.com/RoryStolzenberg/sausage-conjecture-lean
- Certificate data: https://github.com/RoryStolzenberg/sausage-conjecture-certs
