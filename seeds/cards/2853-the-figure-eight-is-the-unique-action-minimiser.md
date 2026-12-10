---
title: "The figure eight is the unique action minimiser in its symmetry class"
authors:
  - "Oleksii Stavriianov"
year: 2026
venue: "arXiv preprint (math.DS)"
arxiv: "2612.12537"
doi: null
source: "https://arxiv.org/abs/2612.12537"
version_reviewed: "v1, 8 Dec 2026 (abstract, §1 introduction with main theorem, method, checking and AI-role statement; §9 implementation and reproducibility; §10 scope, comparison and open questions)"
topics:
  - "three-body-problem"
  - "figure-eight-choreography"
  - "calculus-of-variations"
  - "calibration"
  - "hamilton-jacobi"
  - "interval-arithmetic"
  - "proof-certificates"
  - "ai-assisted-math"
seed_rank: 2853
seed_batch: "curiosity-2026-12-11"
reviewed: "2026-12-10"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "The figure eight is the unique action minimiser in its symmetry class"
    url: "https://arxiv.org/abs/2612.12537"
    year: 2026
    arxiv: "2612.12537"
    doi: null
  - title: "A remarkable periodic solution of the three-body problem in the case of equal masses"
    url: "https://doi.org/10.2307/2661357"
    year: 2000
    arxiv: null
    doi: "10.2307/2661357"
  - title: "Braids in classical dynamics"
    url: "https://doi.org/10.1103/PhysRevLett.70.3675"
    year: 1993
    arxiv: null
    doi: "10.1103/PhysRevLett.70.3675"
  - title: "Action minimizing solutions of the Newtonian n-body problem: from homology to symmetry"
    url: "https://arxiv.org/abs/math/0304449"
    year: 2002
    arxiv: "math/0304449"
    doi: null
see: []
---

# The figure eight is the unique action minimiser in its symmetry class

## One-sentence takeaway

Three equal masses chasing each other around a figure-eight curve (Moore found it numerically in 1993, and Chenciner and Montgomery proved in 2000 that it exists as an action minimiser) is now proved to be the *unique* minimiser in its D₆ symmetry class, up to plane isometries. Chenciner had called this question "out of reach" at the ICM in 2002. The proof is a calibration argument whose finitely many inequalities live in an interval-arithmetic certificate, re-checked by a separate checker that treats the certificate as untrusted data.

## Why it's lovely

The figure eight is one of the most beautiful objects in classical mechanics: a choreography in which all three bodies trace the same curve, a third of a period apart. On the shape sphere it is a loop threading between the three collision points, and the minimiser question asks whether nature's "laziest" symmetric loop is unique. For the strong-force potential 1/r², Montgomery got uniqueness from negative curvature. For Newton's 1/r no such structure exists, so the proof replaces geometry with verified inequalities. A piecewise-polynomial *subsolution* of the Hamilton–Jacobi equation (13,248 cells, 1.3·10⁹ interval sub-boxes) lower-bounds every path that leaves a tube around the eight, and a focal-point-free field of extremals calibrates those that stay inside.

The engineering is the Broadside lesson, and it applies directly to ano's test and proof tooling. The *search* that found the boxes is not part of the proof. A separate *checker* recomputes every inequality and builds the covering itself, sharing the arithmetic with the search but not the bookkeeping, "where the errors of a search typically live". It is mutation-tested: it rejects a removed box, a lowered bound, an oversized box, a wrong hash and a falsified record. The author is a software engineer who did the work with Claude Code, and he documents who proposed which idea. For Anoptic, the figure eight is also the classic hard test orbit for an n-body integrator; that is my framing.

## Key ideas

- **Theorem 1.** In the planar equal-mass Newtonian three-body problem, over H¹ loops with the order-12 symmetry group of Chenciner–Montgomery (collisions allowed), the action is minimised at exactly four loops: the eight, its rotation by π, and the two mirror images. The minimiser is nondegenerate (Morse index and nullity 0).
- **Reduction.** This is equivalent to minimality of one twelfth of the loop: a path from an Euler (collinear) configuration to an isosceles one, in Montgomery's shape-space coordinates.
- **Three ingredients.** (1) A global H–J subsolution S built from the Euler ray. (2) An I-field of extremals with no focal points covering a tube. (3) An exit-time argument: a path leaving the tube pays at least S + W, which exceeds the eight's action A₈ on the whole tube boundary.
- **Certificate.** 11,556 leaves for the field, 2,190 for boundary records and 230 boxes near the end. It is checked in outward-rounded double intervals with an order-12 Lohner/Taylor integrator. The tightest part, the subsolution, was re-checked independently in Arb ball arithmetic. Code, inputs and logs are on Zenodo, and one command runs the six stages.
- **Open questions listed.** Smaller symmetry groups (choreography symmetry alone), unequal masses (1, 1, m), homogeneous potentials 1/r^α for α between 1 and 2, and an independent re-implementation of the field stages.

## Caveats

No human specialist has yet read the complete proof; it has been reviewed only by the AI agent "in several roles", as the paper states. The computational part is a proof relative to the checker and what it trusts, including a platform assumption about libm accuracy (under 3 ulp, measured at 0.80–1.57 ulp). The result is uniqueness *within the symmetry class H*, not among all loops. I read the introduction, method, checking, scope and AI sections, not the full estimates of §§5–7.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.12537
- PDF: https://arxiv.org/pdf/2612.12537
- Code, certificate and logs (Zenodo): https://doi.org/10.5281/zenodo.24343412
- Chenciner–Montgomery (2000), DOI: https://doi.org/10.2307/2661357
