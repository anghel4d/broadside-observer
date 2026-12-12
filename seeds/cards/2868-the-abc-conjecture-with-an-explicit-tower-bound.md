---
title: "The abc conjecture, effectively: c ≤ max{tow₆(10¹⁵N), rad(abc)^(1+ε)}"
authors:
  - "OpenAI"
year: 2026
venue: "OpenAI Math Release preprints (December 11, 2026 edition, family 383; released 12 Dec 2026)"
arxiv: null
doi: null
source: "https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf"
version_reviewed: "December 11, 2026 edition (82 pp: abstract, Section 1 in full with Theorems A-D, Sections 1.4-1.6, table of contents, Section 13 on exceptional ranges and the least multiplier, references; family README, CONTENTS entry 383 and the Lean scope note lean/docs/383.md)"
topics:
  - "abc-conjecture"
  - "diophantine-geometry"
  - "vojta-conjecture"
  - "effective-bounds"
  - "mordell-conjecture"
  - "tensor-geometry"
  - "ai-math-solve"
  - "lean-formalization"
seed_rank: 2868
seed_batch: "curiosity-2026-12-13"
reviewed: "2026-12-12"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "The abc conjecture"
    url: "https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "Vojta's conjecture and strong Bombieri–Lang"
    url: "https://github.com/openai/math/blob/main/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "An Upper Bound of 9/4 for the Matrix Multiplication Exponent"
    url: "https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "ABC implies Mordell"
    url: "https://doi.org/10.1155/S1073792891000144"
    year: 1991
    arxiv: null
    doi: "10.1155/S1073792891000144"
  - title: "Why abc is still a conjecture"
    url: null
    year: 2018
    arxiv: null
    doi: null
see: ["1964-matrix-multiplication-with-exponent-at-most-9-4"]
---

# The abc conjecture, effectively: c ≤ max{tow₆(10¹⁵N), rad(abc)^(1+ε)}

## One-sentence takeaway

OpenAI's 12 December 2026 release claims the Masser–Oesterlé abc conjecture with an explicit constant. For coprime a + b = c and N = 1 + ⌈1/ε⌉, c ≤ max{tow₆(10¹⁵N), rad(abc)^(1+ε)}, where tow is a tower of six 2s. For rational ε the *least* multiplier K_ε is computable by a finite search. The paper also proves abc over every number field and a uniform height inequality on marked curves.

## Why it's lovely

abc is the cleanest unsolved-looking statement in number theory: if a + b = c, the primes dividing abc cannot all be tiny. Its consequences run from an effective Mordell (via Elkies' Belyi-map trick) to Fermat-for-large-exponents. The polynomial version (Mason–Stothers) is a two-line Wronskian argument, and the paper makes a point of trying to "retain the excess multiplicities from all three terms at once" in the integer case. The bound itself is wonderfully absurd: a tower of six 2s topped by 10¹⁵N. Yet "computable least multiplier" means a finite (if cosmic) program could list every exceptional triple for ε = 1.

The sparkle for a builder is the tool. The proof runs through "arithmetic tensor geometry": place each index of a tensor at a point in a Euclidean plane and assign it a geometric functional that is additive under tensor products and monotone under local maps. For the m×m identity between two points its value is distance × log m. For the "all-equal" tensor on several points the coefficient of log m is **half the perimeter of their convex hull**. That is a computational-geometry quantity sitting inside a Diophantine proof, and it descends from the same tensor theory as the 9/4 matrix-multiplication exponent (card 1964). That geometry-of-tensor-cost idea is my suggested bridge to Anoptic's data-movement thinking. It is an analogy, not a technique.

## Key ideas

- **Theorem A (effective abc).** c ≤ max{tow₆(10¹⁵N), rad(abc)^(1+ε)}. For rational ε the least K_ε is computable. The Lean note says primitive recursive functions list all maximising triples.
- **Theorem B (moving binary forms).** For number fields of bounded degree and squarefree binary forms F of degree r ≥ 3, (r − 2 − η)h(P) ≤ N_K^{(1)}(F,P) + C(1 + h(F) + δ_K), with each prime counted once and the root discriminant entering linearly. F = XY(X+Y) gives abc over every number field.
- **Theorem C (uniform heights on curves).** For curves of genus g ≥ 2, h(P) ≪ 1 + Σh(F_i) + δ_K. The CONTENTS entry turns this into a bound on the number of rational points depending only on the genus and the number field.
- **Theorem D (exceptional ranges).** An independent direct proof bounds the number of dyadic height ranges containing triples with rad(abc) ≤ c^(1−η) by exp exp exp(10¹²/η). That is a count, not a location.
- **Method.** Witt-vector jets and simultaneous vanishing, rational Hermite interpolation "transport", robust decoding of packets, and the adelic tensor comparison. The paper says it does not use inter-universal Teichmüller theory.
- **Family 383** adds effective truncated Vojta in bounded degree, Lang's geometric conjecture, strong Bombieri–Lang over finitely generated fields, and effective Zilber–Pink for mixed Shimura varieties.

## Caveats

This is an unrefereed lab preprint on GitHub, authored as "OpenAI", with no account of process beyond "arithmetic tensor geometry developed with AI". I read Section 1, the outline and Section 13, not the 80 pages of proof. Theorem A's explicit threshold leans on the companion Vojta paper's appendix, which I did not read. Section 1.5 notes Levent Alpöge's 7 Dec 2026 announcement of Claude-assisted abc proofs over number fields (Lean statements only, proofs not released) and claims independence without priority. The Lean scope note covers classical and effective abc, the least-multiplier computation, truncated Vojta and Bombieri–Lang. It says the Lean finiteness statement does **not** give the genus-only bound for curves. The tensor-geometry bridge is my framing. This story was also HN's top maths item of the window (374 points).

## Links

- Paper (PDF): https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf
- Release folder: https://github.com/openai/math/tree/main/preprints/The-abc-conjecture-December-11-2026
- Family 383 entry: https://github.com/openai/math/blob/main/CONTENTS.md#family-383
- Lean scope note: https://github.com/openai/math/blob/main/lean/docs/383.md
- Companion, Vojta's conjecture and strong Bombieri–Lang (PDF): https://github.com/openai/math/blob/main/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/paper.pdf
- Elkies 1991, "ABC implies Mordell" (IMRN), DOI: https://doi.org/10.1155/S1073792891000144
