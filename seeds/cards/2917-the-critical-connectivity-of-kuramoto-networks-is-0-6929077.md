---
title: "The critical connectivity of Kuramoto networks is 0.6929077..."
authors:
  - "Kevin P. O'Keeffe"
year: 2026
venue: "arXiv preprint (nlin.AO), 16 Dec 2026"
arxiv: "2612.25900"
doi: null
source: "https://arxiv.org/abs/2612.25900"
version_reviewed: "v1 (16 Dec 2026, dated 17 Dec in the PDF), 15 pp.: abstract, introduction and Theorem 1, Table I, the construction of the extremal states, the proof overview, the Methods note on AI use, the Lean formalization paragraph, the discussion, references. Appendices (certificates, region exclusions) skimmed only; companion 2612.29420 abstract read"
topics:
  - "kuramoto-model"
  - "synchronization"
  - "critical-connectivity"
  - "exact-certificates"
  - "bernstein-basis"
  - "ai-assisted-math"
seed_rank: 2917
seed_batch: "curiosity-2026-12-19"
reviewed: "2026-12-18"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Below 3/4: the critical connectivity of Kuramoto networks is at most 0.717"
    url: "https://arxiv.org/abs/2611.40684"
    year: 2026
    arxiv: "2611.40684"
    doi: null
  - title: "Below 3/4: Kuramoto networks with connectivity 0.717 are globally synchronizing"
    url: "https://arxiv.org/abs/2612.02130"
    year: 2026
    arxiv: "2612.02130"
    doi: null
  - title: "Beyond 11/16: dense Kuramoto networks that resist synchrony"
    url: "https://arxiv.org/abs/2610.21271"
    year: 2026
    arxiv: "2610.21271"
    doi: null
  - title: "Sufficiently dense Kuramoto networks are globally synchronizing"
    url: "https://doi.org/10.1063/5.0057659"
    year: 2021
    arxiv: null
    doi: "10.1063/5.0057659"
  - title: "A formally verified proof of the critical connectivity of Kuramoto networks"
    url: "https://arxiv.org/abs/2612.29420"
    year: 2026
    arxiv: "2612.29420"
    doi: null
see:
  - "2790-below-3-4-the-critical-connectivity-of-kuramoto-networks-is-at-most-0-7"
---

# The critical connectivity of Kuramoto networks is 0.6929077...

## One-sentence takeaway

For identical Kuramoto oscillators on a graph, synchrony is the only stable state exactly when the minimum degree is at least μ₀ ≈ 0.6929077 of the other vertices (μ₀ is an algebraic number of degree eight), so the conjectured threshold of 3/4 was not the truth, and above μ₀ almost every initial condition ends in synchrony.

## Why it's lovely

A question that sounds like it should have a tidy answer, "how densely must a network of coupled clocks be wired before it is forced into lockstep?", turns out to have an ugly-beautiful one. Kassabov, Strogatz and Townsend conjectured 3/4; the answer is a root of a degree-eight polynomial, μ₀ = (3 + x\*)/(4 + 3x\*) with x\* = 0.2117..., and the matching extremal networks are strange: oscillators gather in four groups a quarter turn apart, with three groups split slightly in two and four "crossed" link bundles thinned to exactly the density that makes two stability modes neutral at once. The number is where two curves cross in the paper's Figure 1.

The other half is the proof's texture. Near the square states (every oscillator a whole number of quarter turns from every other) the second-order stability test is inconclusive, and the paper shows a cubic term kills them anyway. Everywhere else the argument cuts the space of candidate states into patches and, for each patch, a computer verifies a polynomial inequality in exact arithmetic (Bernstein-basis subdivision). The bridge (mine): this is the same "tiling the state space with exact certificates" move that makes a checked, deterministic simulation rule or a lockstep-sync guarantee believable, a nice thing to know when reasoning about synchronized units or tick-coupled systems.

## Key ideas

- **Theorem 1.** If a finite simple graph on n ≥ 2 vertices has minimum degree δ ≥ μ₀(n − 1), then (a) every local minimum of the energy V = Σ_{j<k} A_jk(1 − cos(θ_j − θ_k)) is synchronous, and (b) for almost every initial condition the Kuramoto flow synchronizes. Hence μ_c = μ_g = μ₀ = 0.6929077063695863...
- **Lower bound.** The split four-cluster states S₇(ε) of the earlier paper (arXiv:2610.21271) are strictly stable at connectivities approaching μ₀ from below; the new paper supplies the matching upper bound. Before it, the table of bounds in the paper had μ_c between 0.6929 and 0.717.
- **Square states.** A short hand calculation handles states whose oscillators sit at the corners of a square; the cubic (third-variation) calculation shows nonsynchronous square states are never stable even when they pass every second-order test.
- **Everything else.** States are sorted by their distance D₄ from a square (the "fourth defect") and split into regions. Each region gets a certificate: an inequality, in the group masses and the width, that no stable state can satisfy. The inequalities are verified with exact rational arithmetic ("tens of millions of checks"), by polarization (check vertices of the mass polytope) and Bernstein-coefficient subdivision.
- **Independent audits.** Table III of the paper lists independent replays and reimplementations of the certificate families (e.g. two audits plus an independent re-derivation with exact polynomial signs for the middle region).
- **Companion result.** A separate paper by Ting-Chun Huang (arXiv:2612.29420, abstract read) proves the same threshold independently and reports a complete Lean 4 formalization.

## Caveats

- A single-author, 15-page preprint, not refereed. The correctness rests on large computer-checked certificates: the exact checkers are in the ancillary files, but the far-region certificates (about 1.4 GB) and the Lean sources are only "to be released with a revised version" and are available from the author on request. I did not run any of it, and I read the appendices only superficially.
- AI use, from the paper's Methods: "AI agents, Claude Opus and Claude Fable (Anthropic) and GPT-6.1 Sol, GPT-6.2 Astra and GPT-6.3 Astra (OpenAI Codex), directed by the author, did much of this work", including the certificate families, the checkers, the Lean statement and front end, adversarial audits in separate AI sessions, and the manuscript draft. The author states he chose the problem, set the evidence standard and takes responsibility.
- Lean status in *this* paper is partial: the statement of Theorem 1(a), the front end and kernel soundness are formalized, with the three region exclusions still being compiled; Theorem 1(b) needs the Łojasiewicz gradient inequality as an explicit hypothesis. The complete formalization claim belongs to the companion paper 2612.29420, which I only read at abstract level (it also takes the Łojasiewicz and Kurdyka–Mostowski–Parusiński results as hypotheses for the dynamical theorem).
- The paper notes that the theorem is false if "stable" means only zero torque plus a positive-semidefinite Hessian (Appendix example, recorded in a Lean theorem). It applies to local minima of the energy of identical oscillators on simple graphs, not to heterogeneous frequencies or other couplings.

## Links

- arXiv: https://arxiv.org/abs/2612.25900
- PDF: https://arxiv.org/pdf/2612.25900
- Companion, independent and Lean-formalized proof (abstract read): https://arxiv.org/abs/2612.29420
- Predecessor: https://arxiv.org/abs/2611.40684 (card 2790)
- Lower-bound construction: https://arxiv.org/abs/2610.21271
- Kassabov–Strogatz–Townsend 2021, DOI: https://doi.org/10.1063/5.0057659
