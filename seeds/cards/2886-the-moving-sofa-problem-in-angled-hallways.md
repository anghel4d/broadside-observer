---
title: "The Moving Sofa Problem in Angled Hallways"
authors:
  - "Jerry Anunrojwong"
year: 2026
venue: "arXiv preprint (math.MG), 11 Dec 2026; Lean 4 formalization"
arxiv: "2612.17938"
doi: null
source: "https://arxiv.org/abs/2612.17938"
version_reviewed: "v1 (11 Dec 2026): title page figure, abstract, contents, Section 1.1 history and main theorem, formalization and AI statements, bibliography"
topics:
  - "moving-sofa-problem"
  - "extremal-geometry"
  - "concave-bounds"
  - "motion-planning"
  - "lean-formalization"
seed_rank: 2886
seed_batch: "curiosity-2026-12-15"
reviewed: "2026-12-14"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Optimality of Gerver's Sofa"
    url: "https://arxiv.org/abs/2411.19826"
    year: 2024
    arxiv: "2411.19826"
    doi: null
  - title: "On moving a sofa around a corner"
    url: "https://doi.org/10.1007/bf02414066"
    year: 1992
    arxiv: null
    doi: "10.1007/bf02414066"
  - title: "sofa-lean: Lean 4 formalization of the angled-hallway sofa theorem"
    url: "https://github.com/jerryanunroj/sofa-lean"
    year: 2026
    arxiv: null
    doi: null
see: []
---

# The Moving Sofa Problem in Angled Hallways

## One-sentence takeaway

For every corner angle θ between 0 and π, this paper finds the largest shape that can be carried around a corner in a hallway of unit width, and every shape that attains it. The answer is Gerver's sofa family below a critical angle θ_c ≈ 136.672°. Above it the answer is a convex teardrop that comes out back first. At θ_c exactly two optimal shapes tie, and they turn in opposite directions. Every numbered result is checked in Lean 4.

## Why it's lovely

Leo Moser's 1966 puzzle is the definitive "how hard can it be" problem. Hammersley's 2.2074 lower bound came in 1968 and Gerver's 18-curve sofa (area 2.2195…) in 1992. Only in 2024 did Baek prove Gerver optimal at the right angle. Now the whole angle family falls, and the picture is lovelier than anyone drew. The optimal area μ(θ) is smallest at θ_c, where the shape that follows the turn and the teardrop that swings the other way tie exactly. Below 68.908° only the inner corner ever touches the sofa. Beyond that the contacts pass through five phases, which merge to three at about 109.721°.

For GRID COMMAND it is a reminder that "what fits around this corner" has a non-obvious, angle-dependent answer, and that the best manoeuvre sometimes reverses direction. That matters for any large unit, convoy or formation path-finding in corridors that aren't 90°. The game reading is mine, not the paper's.

## Key ideas

- **Baek's strategy, generalized.** Bound the area of every sofa by a functional that depends concavely on its shape, then show the candidate maximizes it. Equality in the bound gives uniqueness.
- **Acute and right angles.** Baek's bound carries over directly, using monotone sofas, caps, "balanced maximum caps" and an injectivity argument. Gerver's sofa and Baek's theorem come back at θ = 90°.
- **Obtuse angles.** The inner corner's path can loop, so the bound may subtract some area twice. An exact formula for how concave it is rescues the bound. A new concave bound handles the reversed sofa, and the teardrop maximizes it.
- **Certification.** The main theorem and every numbered result are formalized in Lean 4 (sofa-lean). It builds on earlier Lean formalizations of Baek's proof, and on Trela's exact interval-arithmetic check of Gerver's sofa and its motion.

## Caveats

- It is a long single-author preprint (more than 280 pages), not yet refereed. I read the overview, the main theorem and the history, not the proofs. The Lean repository is what makes the claim checkable.
- The author thanks Claude Opus 5.5, Claude Fable 5.2 and ChatGPT Astra 6.2 for research assistance, without saying which parts.
- He (arXiv 2608.11206) had already found numerically that the two kinds of motion exchange optimality near 136.67°, so the crossing is a proof of a known numerical picture.

## Links

- arXiv: https://arxiv.org/abs/2612.17938
- PDF: https://arxiv.org/pdf/2612.17938
- Lean 4 formalization: https://github.com/jerryanunroj/sofa-lean
- Baek, Optimality of Gerver's Sofa: https://arxiv.org/abs/2411.19826
- Gerver 1992, DOI: https://doi.org/10.1007/bf02414066
