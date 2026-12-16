---
title: "The Three-Body Problem is Computationally Hard"
authors:
  - "Ilan Doron-Arad"
  - "Elchanan Mossel"
year: 2026
venue: "arXiv preprint (cs.CC), 14 Dec 2026"
arxiv: "2612.22767"
doi: null
source: "https://arxiv.org/abs/2612.22767"
version_reviewed: "v1 (14 Dec 2026), 147 pp.: abstract; introduction; Definition 1 and Theorem 1 with implications; Technical Overview (eclipses, encounter grid, deflection updates, Figs. 1-3); start of Prior work; use-of-AI statement; references. Methods and Supplementary Information proofs not read"
topics:
  - "three-body-problem"
  - "computational-complexity"
  - "pspace-hardness"
  - "celestial-mechanics"
  - "gravitational-deflection"
  - "lean-formalization"
  - "ai-mathematics"
seed_rank: 2905
seed_batch: "curiosity-2026-12-17"
reviewed: "2026-12-16"
pool: "maths-foundations"
relevance_score: 8
lineage: algorithms-and-complexity
cites:
  - title: "The complexity of N-body simulation"
    url: "https://doi.org/10.1007/3-540-56939-1_70"
    year: 1993
    arxiv: null
    doi: "10.1007/3-540-56939-1_70"
  - title: "Conservative logic"
    url: "https://doi.org/10.1007/BF01857727"
    year: 1982
    arxiv: null
    doi: "10.1007/BF01857727"
  - title: "Computability, noncomputability and undecidability of maximal intervals of IVPs"
    url: "https://doi.org/10.1090/S0002-9947-09-04929-0"
    year: 2009
    arxiv: null
    doi: "10.1090/S0002-9947-09-04929-0"
see:
  - "2853-the-figure-eight-is-the-unique-action-minimiser"
  - "2903-turing-s-equations-are-turing-universal"
  - "2231-universal-computation-in-forced-navierstokes-flows"
---

# The Three-Body Problem is Computationally Hard

## One-sentence takeaway

Predicting where three gravitating bodies will be is PSPACE-hard: given rational masses, positions, velocities and a target time, even approximating the distance between two of the bodies within a factor 2^(|I|^δ) of the input length cannot be done in polynomial time unless P = PSPACE, and this holds for planar, collision-free motion with a fixed prediction time.

## Why it's lovely

Feynman wrote that the three-body problem "is solved as a matter of routine" by "doing enough arithmetic". This paper answers "how much is enough?" with: in the worst case, more than any polynomial. Known hardness for N-body simulation needed the number of bodies to grow with the input (Reif and Tate, 1993). Here the count is fixed at three, so the complexity lives entirely in the bits of the initial conditions.

The construction is a gravitational computer made from Fredkin–Toffoli-style "conservative logic". Two light bodies orbit a heavy third with periods in a rational ratio. An "eclipse", when body 3 sees bodies 1 and 2 lined up, is where they can deflect each other. The integer solutions of a parabola, (3k + 1)² + αℓ = β, select which eclipses become real close encounters. Each encounter nudges two hidden quantities, b → b + 1/a or a → a − 1/b depending on the side, and chains of encounters (with partial reversals to cancel unwanted drift) evaluate a quantified Boolean formula. If the formula is true, the last close pass is closer, the deflection is stronger, and bodies 1 and 2 end farther apart. The bridge (mine) is that any game or engine that sells long-horizon N-body prediction (orbital RTS layers, artillery arcs around planets, deterministic lockstep replays) is up against a real complexity wall, not just floating-point chaos, so budget for approximation and resync instead of chasing exactness.

## Key ideas

- **Definition 1 / Theorem 1.** An instance is rational masses, initial positions and velocities in the plane, and an observation time t*, promised collision-free on [0, t*]. There is δ > 0 such that outputting a 2^(|I|^δ)-approximation of ‖x₁(t*) − x₂(t*)‖ is PSPACE-hard.
- **Gap form.** It is PSPACE-hard to tell distance below 2^(−|I|^δ) from distance above 2^(|I|^δ). A polynomial-time distinguisher would give P = NP = PSPACE.
- **Robust to encoding and time.** The result holds for mantissa-exponent inputs (M·2^e or M·10^e) and with a fixed prediction time (Supplementary Corollary F.3). An average-case version gives an efficiently samplable distribution of hard instances (Corollary F.5).
- **Reduction.** From TQBF: each quantifier gets two encounter sequences, one per truth value, placed with reversed copies so first-order side effects cancel. The main technical work is keeping errors small over exponentially many encounters encoded in polynomially many bits.
- **No closed form.** Unless P = PSPACE, no formula for the two-body distance at t* built from polynomials, exponentials, factorials or other primitives can be evaluated to even this coarse accuracy in polynomial time.

## Caveats

- 147 pages, almost all supplementary proof. I read the main text, not the Methods or Supplementary Information.
- Use of AI, from the paper: the result was developed "through repeated interactions with OpenAI's GPT-6.2 Astra", which also stated and proved the theorem in Lean; the supplementary proofs were written using GPT-6.2 Astra and Claude Fable 5.2. The text I read does not say where the Lean files are published.
- Worst-case hardness says nothing about typical astronomy. Specific trajectories can still be integrated fine, and Sundman's convergent series still exists. The paper also states that the authors do not authorize AI training on it.

## Links

- arXiv: https://arxiv.org/abs/2612.22767
- PDF: https://arxiv.org/pdf/2612.22767
- Reif–Tate 1993, The complexity of N-body simulation, DOI: https://doi.org/10.1007/3-540-56939-1_70
- Fredkin–Toffoli 1982, Conservative logic, DOI: https://doi.org/10.1007/BF01857727
- Graça–Zhong–Buescu 2009, computability of maximal intervals of IVPs, DOI: https://doi.org/10.1090/S0002-9947-09-04929-0
