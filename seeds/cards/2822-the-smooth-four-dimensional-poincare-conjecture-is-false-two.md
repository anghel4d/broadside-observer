---
title: "The smooth four-dimensional Poincaré conjecture is false: exotic four-spheres from Khovanov homology and from the Yamabe invariant"
authors:
  - "OpenAI"
year: 2026
venue: "OpenAI Math Release preprints (December 4, 2026 edition, family 381)"
arxiv: null
doi: null
source: "https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf"
version_reviewed: "December 4, 2026 edition (Khovanov paper: abstract, sections 1.1-1.2; Yamabe paper: abstract and introduction; family README, CONTENTS entry and Lean scope note)"
topics:
  - "four-manifolds"
  - "exotic-spheres"
  - "khovanov-homology"
  - "skein-lasagna-modules"
  - "yamabe-invariant"
  - "monopole-equations"
  - "ai-math-solve"
  - "lean-formalization"
seed_rank: 2822
seed_batch: "curiosity-2026-12-07"
reviewed: "2026-12-06"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Exotic four-spheres detected by Khovanov homology"
    url: "https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "The exact Yamabe invariant of an exotic four-sphere"
    url: "https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "Lean formalization scope note for family 381"
    url: "https://github.com/openai/math/blob/main/lean/docs/381.md"
    year: 2026
    arxiv: null
    doi: null
see: ["2415-positive-sectional-curvature-on-exotic-spheres-in-infinitely-many", "2807-formalizing-leray-hopf-nonuniqueness-for-the-unforced-navier-stokes-equ"]
---

# The smooth four-dimensional Poincaré conjecture is false: exotic four-spheres from Khovanov homology and from the Yamabe invariant

## One-sentence takeaway

OpenAI's 4 December 2026 release of six manuscripts constructs smooth homotopy four-spheres that are homeomorphic to S⁴ (Freedman) but not diffeomorphic to it, by two independent routes: Khovanov-homology skein lasagna modules (a torus and its parallel copies give linearly independent classes) and a nonabelian monopole count that pins the Yamabe invariant at exactly −8√2·π, negative where S⁴ is positive.

## Why it's lovely

Milnor's exotic 7-spheres, Smale's topological sphere recognition above dimension four, and Freedman's topological classification were all known, and dimension four was the one place where the smooth question stayed open. Two things make it a delight rather than just a headline. The first is the detector. Khovanov homology started as a knot invariant, and here it detects the smooth structure of a closed 4-manifold through surfaces that bound nothing. The torus is homologically trivial, and a "squared trace" t = tr(G)·tr(G⁻¹) on PGL₂ characters keeps its powers independent after gluing. The second is a sign. The Yamabe invariant of S⁴ is positive and the exotic sphere's is negative, with the supremum over conformal classes attained by none of them. For Broadside the bridge is not a technique but a pattern: a result of this size is shipped as a repo of PDFs plus a Lean formalization with comparator statements. It sits beside the Navier–Stokes and AI-math threads already followed (2686, 2807).

## Key ideas

- **Khovanov paper, Theorem 1.1.** For the knot-bar spheres X_i, a normally framed torus gives linearly independent classes for j pairs of oppositely oriented parallel copies in the rational gl₂ skein lasagna module. On S⁴ the empty surface spans the module. So X_i # S is homeomorphic but not diffeomorphic to S⁴ for every homotopy sphere S.
- **Handles and embeddings.** Every handle decomposition of these spheres needs both a one-handle and a three-handle, which answers Kirby's Problem 4.18 negatively. Removing a ball gives an exotic compact four-ball with no smooth embedding in S⁴. The smooth Schoenflies problem stays open.
- **Detector.** A tensor category in annular Khovanov theory is identified with graded representations of the arc group of PGL₂. This shows that powers of the squared trace stay independent after gluing, even though every local system on a homotopy sphere is trivial. Gluing and sweep operators come from the companion paper on framed Khovanov homology.
- **Yamabe paper, Theorem 1.1.** There is a smooth homotopy four-sphere X with Y(X) = −8√2·π, and every conformal class on it has Yamabe constant strictly below that value. The upper bound comes from a nonabelian monopole degree that is nonzero modulo three, giving ∫(R_g⁻)² > 128π². The lower bound builds metrics that agree on exhausting compact sets with a complete Kähler–Einstein metric on an open surface.
- **Family corollaries (from the release README and CONTENTS entry).** A smoothly knotted two-sphere in standard S⁴ with infinite cyclic knot group, which disproves the smooth unknotting conjecture for two-knots. Infinitely many pairwise nondiffeomorphic smoothings of S⁴ with Yamabe invariant ≤ −8√2·π. A connected-sum monoid of oriented smooth homotopy four-spheres that is not finitely generated.
- **Lean.** The family's Lean scope note says the Lean-checked proof of the negation of the smooth Poincaré conjecture differs from the arguments in the papers. It uses torus fillings and a nonabelian monopole count to rule out a diffeomorphism with the standard sphere directly, and states the result as a comparator challenge (SmoothPoincare.lean).

## Caveats

These are lab preprints on a GitHub release repo, not refereed and with no arXiv number. I read the Khovanov paper's abstract and Sections 1.1-1.2 and the Yamabe paper's abstract and introduction. The proofs run to roughly 175 and 60 pages and I did not check them. The other four manuscripts I know only from their README summaries and the CONTENTS entry. The Lean formalization is a separate proof from the papers, and I read its scope note, not the Lean source, so I make no claim about how complete it is beyond what the note says. The paper's authorship line is just "OpenAI", and I read no account of the process used.

## Links

- Khovanov-homology paper (PDF): https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf
- Yamabe-invariant paper (PDF): https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/paper.pdf
- Release folder: https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026
- Lean scope note: https://github.com/openai/math/blob/main/lean/docs/381.md
- Companion paper, connected-sum monoid: https://github.com/openai/math/blob/main/preprints/The-connected-sum-monoid-of-smooth-homotopy-four-spheres-December-4-2026/paper.pdf
