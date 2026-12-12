---
title: "Schanuel's conjecture: e and π are algebraically independent, and the real exponential field is decidable"
authors:
  - "OpenAI"
year: 2026
venue: "OpenAI Math Release preprints (December 11, 2026 edition, family 382; released 12 Dec 2026)"
arxiv: null
doi: null
source: "https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf"
version_reviewed: "December 11, 2026 edition, PDF dated 9 Dec 2026 (21 pp: abstract, Section 1 with Corollaries 1.2-1.4 and Theorem 1.5, the outline of Sections 2-6, the closing argument and references; family README, CONTENTS entry 382 and the Lean scope note lean/docs/382.md)"
topics:
  - "transcendental-number-theory"
  - "schanuel-conjecture"
  - "algebraic-independence"
  - "periods"
  - "o-minimality"
  - "decidability"
  - "ai-math-solve"
  - "lean-formalization"
seed_rank: 2867
seed_batch: "curiosity-2026-12-13"
reviewed: "2026-12-12"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "Schanuel's conjecture"
    url: "https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "Monodromy and algebraic relations among periods"
    url: "https://github.com/openai/math/blob/main/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "On Schanuel's Conjectures"
    url: "https://doi.org/10.2307/1970774"
    year: 1971
    arxiv: null
    doi: "10.2307/1970774"
  - title: "Model completeness results for expansions of the ordered field of real numbers by restricted Pfaffian functions and the exponential function"
    url: "https://doi.org/10.1090/S0894-0347-96-00216-0"
    year: 1996
    arxiv: null
    doi: "10.1090/S0894-0347-96-00216-0"
  - title: "On the decidability of the real exponential field"
    url: null
    year: 1996
    arxiv: null
    doi: null
  - title: "On the elementary theory of the real exponential field"
    url: "https://arxiv.org/abs/2603.08365"
    year: 2026
    arxiv: "2603.08365"
    doi: null
  - title: "How to Recognize Zero"
    url: "https://doi.org/10.1006/jsco.1997.0157"
    year: 1997
    arxiv: null
    doi: "10.1006/jsco.1997.0157"
see: []
---

# Schanuel's conjecture: e and π are algebraically independent, and the real exponential field is decidable

## One-sentence takeaway

OpenAI's 12 December 2026 release claims a proof of Schanuel's conjecture: for any complex z₁,…,z_m, the field ℚ(z, e^z) has transcendence degree at least the rational rank of z. In one stroke that makes e, π, log π, e^π and π^e algebraically independent, settles the four exponentials conjecture, and (through Macintyre–Wilkie and Berarducci–Gallinaro) makes Tarski's real exponential field (ℝ, <, +, ·, exp) decidable.

## Why it's lovely

Schanuel's conjecture is the "everything" statement of transcendence theory. Lindemann–Weierstrass, Gel'fond–Schneider and Baker are all special cases, and nobody could even prove that e + π is irrational. The proof sketch is surprisingly geometric. Write z = ∫₁^{e^z} du/u along a path, so every number becomes a *period*. Then ask how such integrals move when their endpoints vary under the algebraic relations, with the loop period 2πi adjoined. The analytic statement becomes Theorem 1.5: the field differentials w(z) = dz − d(e^z)/e^z have full rank, i.e. every additive function is realised by some field derivation. That reformulation is a joy in its own right.

The bridge to ano is concrete, and it is my framing. Deciding whether an exp-log constant expression is exactly zero is the classic hard case for exact arithmetic and symbolic simplification. Richardson's 1997 zero-recognition algorithm terminates unless it runs into a counterexample to Schanuel's conjecture. If this proof holds, that caveat is gone. An ano constant folder or simplifier that has to decide `exp(a) * exp(b) == exp(a+b)`-style identities over exact reals would then rest on an unconditional procedure. The decidability corollary, a sentence-by-sentence procedure for the reals with exp, is the logic-side version of the same gift.

## Key ideas

- **Theorem 1.1 (Schanuel).** trdeg_ℚ ℚ(z₁,…,z_m, e^{z₁},…,e^{z_m}) ≥ rk_ℚ(z). Corollary 1.2 derives the independence of the five constants, and also of π, log 2 and 2^π, and of e and e^e, in a few lines each.
- **Corollary 1.3.** Rationally independent logarithms of algebraic numbers are algebraically independent, so π and the logs of all primes are. The ordinary and strong four exponentials conjectures fall out of a factorisation argument on L₁₁L₂₂ = L₁₂L₂₁.
- **Corollary 1.4 (Tarski's problem).** Real Schanuel plus Berarducci–Gallinaro's completeness theorem gives a recursive axiomatisation (ordered field, definable completeness, exp′ = exp, exp(0) = 1). A complete, consistent, r.e. theory is decidable: search in parallel for a proof of φ and of ¬φ.
- **Method.** With algebraic endpoints, a 2-adic Galois action on relative homology and the "fixed line test" from the companion *Monodromy* paper exclude polynomial relations. With transcendental endpoints, the endpoint varies on a variety and an arithmetic orbit estimate controls heights. The paper says the "arithmetic tensor geometry, developed with AI" enters through these period estimates.
- **Family 382 also claims** the p-adic Schanuel conjecture, Mumford–Tate for abelian varieties, Leopoldt and Gross–Kuz'min, algebraic independence of π, ζ(3), ζ(5), …, and Zagier's dimension formula (Hoffman basis) for multiple zeta values.
- **Lean.** The scope note lists Comparator statements for complex and p-adic Schanuel, e and π, e^e, the four exponentials, the odd zeta values and Zagier's formula.

## Caveats

This is an unrefereed lab preprint on a GitHub release repo, authored only as "OpenAI", with no arXiv number and no description of the human or AI process beyond "developed with AI". The 21-page paper leans heavily on two companion manuscripts (*Monodromy and algebraic relations among periods* and the 104-page *Arithmetic tensor geometry*), which I did not read. I read the introduction, outline and closing argument, not the proofs. The Lean scope note says explicitly that the Comparator statements do **not** state decidability of the real exponential field, the monodromy theorem or the general tensor bounds. So Corollary 1.4 rests on the paper plus Berarducci–Gallinaro (itself an arXiv preprint), not on Lean. The release says Levent Alpöge announced Claude-assisted results on overlapping problems on 7 Dec 2026, and the paper claims no priority. The ano / zero-recognition bridge is my framing.

## Links

- Paper (PDF): https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf
- Release folder: https://github.com/openai/math/tree/main/preprints/Schanuels-conjecture-December-11-2026
- Family 382 entry: https://github.com/openai/math/blob/main/CONTENTS.md#family-382
- Lean scope note: https://github.com/openai/math/blob/main/lean/docs/382.md
- Release history (December 12, 2026): https://github.com/openai/math/blob/main/history.md
- Ax 1971 (Ann. of Math.), DOI: https://doi.org/10.2307/1970774
- Wilkie 1996 (J. Amer. Math. Soc.), DOI: https://doi.org/10.1090/S0894-0347-96-00216-0
- Richardson 1997, "How to Recognize Zero", DOI: https://doi.org/10.1006/jsco.1997.0157
- Berarducci–Gallinaro, arXiv: https://arxiv.org/abs/2603.08365
