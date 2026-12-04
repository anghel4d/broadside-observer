---
title: "Formalizing Leray–Hopf Nonuniqueness for the Unforced Navier–Stokes Equations"
authors:
  - "Robert Joseph George"
  - "Changhe Yang"
  - "Peicong Song"
  - "Thomas Y. Hou"
  - "Anima Anandkumar"
year: 2026
venue: "arXiv preprint (math.NA, cs.SC, math.AP)"
arxiv: "2612.04720"
doi: null
source: "https://arxiv.org/abs/2612.04720"
version_reviewed: "v1 (abstract, introduction, verification and AI sections)"
topics:
  - "navier-stokes"
  - "leray-hopf"
  - "nonuniqueness"
  - "computer-assisted-proof"
  - "lean-formalization"
  - "interval-arithmetic"
seed_rank: 2807
seed_batch: "curiosity-2026-12-05"
reviewed: "2026-12-04"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Formalizing Leray–Hopf Nonuniqueness for the Unforced Navier–Stokes Equations"
    url: "https://arxiv.org/abs/2612.04720"
    year: 2026
    arxiv: "2612.04720"
    doi: null
see: []
---

# Formalizing Leray–Hopf Nonuniqueness for the Unforced Navier–Stokes Equations

## One-sentence takeaway

Hou–Wang–Yang's computer-assisted proof that unforced 3D Navier–Stokes has infinitely many suitable Leray–Hopf solutions from one compactly supported initial datum is now checked end to end in Lean 4. All 117,000+ numerical certificates are reduced in the kernel with native evaluation disabled, and the formalization itself produced three simplifications of the original argument.

## Why it's lovely

This sits right next to the NS thread already followed here. The OpenAI forced-blowup result (card 2686) settled the forced Clay case. The unforced blowup question is still open, but Leray's other 1934 question, whether energy-class solutions are unique, now has a machine-checked "no". What I like is the shape of the verification rather than the headline. A Julia proof was rebuilt as 7,650 generated Lean modules plus about 330 MB of literal data. It uses a verified CAS (SymLean) and verified binary64 interval arithmetic (FloatLib) with outward rounding proved sound. Writing it all down also shrank the argument: an L² remainder replaces a pointwise decay estimate, the cutoff is explicit and divergence-free, and a finite-rank determinant test replaces a second fixed-point construction. For Anoptic and ano, it's a large worked example of "certify the float kernel, don't trust it", which is a useful pattern for any SIMD numeric code someone eventually wants to prove.

## Key ideas

- **Mathematics.** Construct an exact self-similar profile with an unstable eigenpair. Its instability seeds a one-parameter family of distinct Leray–Hopf solutions with the same initial datum.
- **What's formalized.** The profile, the eigenpair, the analytic estimates, the localization and all the numerics. The main theorems rely only on Lean's three standard axioms, with Comparator checks on the statements.
- **Three modifications found by formalizing.** The L² remainder at infinity, an explicit divergence-free cutoff for homogeneous far fields, and a determinant criterion for spectral instability.
- **Releases.** BlowupZoo, PDEAtlas (Evans chapters 2–12 in Lean) and SymLean, offered as Polymath-style infrastructure. Buckmaster–Coiculescu–Li released a separate Lean proof of a two-solution theorem on 24 Nov 2026.

## Caveats

This is a formalization of an existing proof, not a new theorem, and the uniqueness/blowup Clay questions for unforced flow are untouched. As of 29 Nov the certificate bundle and external interval check were "not yet released". Claude Code and ChatGPT assisted with the Lean code, scripts and manuscript. I read the abstract, introduction, verification overview and AI statement, not the 117k-certificate pipeline itself.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.04720
- PDF: https://arxiv.org/pdf/2612.04720
