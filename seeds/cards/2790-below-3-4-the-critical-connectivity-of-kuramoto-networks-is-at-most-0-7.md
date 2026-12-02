---
title: "Below 3/4: the critical connectivity of Kuramoto networks is at most 0.717"
authors:
  - "Kevin P. O'Keeffe"
year: 2026
venue: "arXiv preprint (nlin.AO, math.CO, math.DS); companion arXiv:2612.02130"
arxiv: "2611.40684"
doi: null
source: "https://arxiv.org/abs/2611.40684"
version_reviewed: "v1 (companion 2612.02130 v1 also read)"
topics:
  - "kuramoto-model"
  - "synchronization"
  - "energy-landscapes"
  - "exact-certificates"
  - "degenerate-saddles"
  - "ai-assisted-math"
seed_rank: 2790
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Below 3/4: the critical connectivity of Kuramoto networks is at most 0.717"
    url: "https://arxiv.org/abs/2611.40684"
    year: 2026
    arxiv: "2611.40684"
    doi: null
  - title: "Below 3/4: Kuramoto networks with connectivity 0.717 are globally synchronizing (companion)"
    url: "https://arxiv.org/abs/2612.02130"
    year: 2026
    arxiv: "2612.02130"
    doi: null
  - title: "Sufficiently dense Kuramoto networks are globally synchronizing (Kassabov, Strogatz, Townsend; Chaos 31, 073135, 2021)"
    url: "https://doi.org/10.1063/5.0057659"
    year: 2021
    arxiv: null
    doi: "10.1063/5.0057659"
  - title: "Graphs with connectivity 3/4 − ε are globally synchronizing (Lepsveridze, Zhang)"
    url: "https://arxiv.org/abs/2608.20010"
    year: 2026
    arxiv: "2608.20010"
    doi: null
  - title: "Beyond 11/16: dense Kuramoto networks that resist synchrony (O'Keeffe)"
    url: "https://arxiv.org/abs/2610.21271"
    year: 2026
    arxiv: "2610.21271"
    doi: null
see: []
---

# Below 3/4: the critical connectivity of Kuramoto networks is at most 0.717

## One-sentence takeaway

If every one of n identical Kuramoto oscillators is coupled to at least a 0.717 fraction of the others, sync is the only local minimum of the energy. The companion paper proves that almost every initial condition then synchronizes. Together with the author's lower-bound construction, this pins both the static and the dynamical critical connectivity to [0.6929, 0.717].

## Why it's lovely

"How densely must you wire a crowd of identical metronomes before they can only agree?" has a charming answer story. Taylor showed 0.9395 suffices, landscape analyses cut it to 0.7929 and then 0.7889, Kassabov–Strogatz–Townsend reached 3/4, and Lepsveridze–Zhang proved "strictly below 3/4" without saying by how much. The villain throughout is the "razor's edge" state: four equal clusters a quarter turn apart, whose energy is flat to second order, so linear stability can't decide anything. These papers deal with it in three moves. Exact rational certificates kill everything far away (310 bands). A trial rotation lowers the energy near it (6,486 boxes). A cubic calculation settles the square states themselves. The companion paper shows the surviving flat saddles slide downhill along x₁x₂x₃ and catch only a measure-zero set. It's a clean case of computer-certified analysis with a human-sized idea at the centre. For Broadside it's a crisp, quantitative instance of "dense enough coupling ⇒ consensus" that could inform swarm or flocking heuristics in an RTS, but that bridge is mine and loose.

## Key ideas

- **Theorem 1.** If (δ + 1)/n ≥ 717/1000 (δ the minimum degree), every local minimum of V(θ) = Σ_{j<k} A_jk (1 − cos(θ_j − θ_k)) is synchronized.
- **Lower bound.** The author's "Beyond 11/16" networks have stable non-sync states at connectivity arbitrarily close to μ₀ = 0.6929077…, again near the four-cluster state.
- **Dynamical version (2612.02130).** At 0.717, near each flat four-cluster saddle the slow motion runs downhill on x₁x₂x₃, the product of the three relative cluster rotations, so the saddle's basin has zero volume. Hence almost every initial condition synchronizes, improving the dynamical bound from 3/4.
- **Evidence standard.** All checks use exact rational arithmetic in short Python programs. There are independent re-checkers, re-summation of all 310 far bands by two programs, constraints rebuilt from formulas with 4,552,730 coefficient matches, and tests on 369 validated stable macrostates.

## Caveats

Two v1 preprints. Nothing is formalized in a proof assistant, the verification code is "available on request", and some near-region margins are tiny (relative slack 1.2 × 10⁻⁷). The AI statements say agents (Claude Opus 5.5 and Fable 5.1, GPT-6.x variants, Grok 4.7) did much of the work, including estimates, checkers, certificate search and drafting, with cross-family adversarial audits, while the author chose the problem and set the evidence standard. I read both abstracts, the introductions, the main theorem, the "How sure are we?" and AI sections, not the appendices.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.40684
- PDF: https://arxiv.org/pdf/2611.40684
- Companion (global synchronization) abstract: https://arxiv.org/abs/2612.02130
- Companion PDF: https://arxiv.org/pdf/2612.02130
