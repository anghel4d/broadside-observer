---
title: "The extended Riemann hypothesis for Dedekind zeta functions"
authors:
  - "OpenAI"
year: 2026
venue: "OpenAI Math Release preprints (December 11, 2026 edition, family 384; released 12 Dec 2026), with Andrew Sutherland's independent verification page (MIT)"
arxiv: null
doi: null
source: "https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf"
version_reviewed: "December 11, 2026 edition PDF (abstract, Section 1 incl. the Stepanov/Bombieri sketch and Table 1.1, the table of contents for Sections 2-20); family README; Sutherland's verification page as last updated 2026-12-12 21:00 UTC (read 14 Dec 2026)"
topics:
  - "riemann-hypothesis"
  - "dedekind-zeta"
  - "stepanov-method"
  - "tensor-methods"
  - "lean-formalization"
  - "independent-verification"
  - "ai-mathematics"
seed_rank: 2885
seed_batch: "curiosity-2026-12-15"
reviewed: "2026-12-14"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "The extended Riemann hypothesis: verification status (Andrew Sutherland)"
    url: "https://math.mit.edu/~drew/erh/"
    year: 2026
    arxiv: null
    doi: null
  - title: "OpenAI Math Release, family 384 entry"
    url: "https://github.com/openai/math/blob/main/CONTENTS.md#family-384"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2685-alpoge-s-lean-proof-of-the-riemann-hypothesis-and-grh-for-dirichlet-l-fu"
  - "1863-the-quasi-riemann-hypothesis"
  - "2867-schanuels-conjecture-e-and-pi-are-algebraically-independent"
---

# The extended Riemann hypothesis for Dedekind zeta functions

## One-sentence takeaway

OpenAI's family-384 manuscript claims the Riemann hypothesis for the Dedekind zeta function of every number field (so RH itself, GRH for primitive Dirichlet characters, and finite-order Hecke and Artin L-functions as corollaries) by turning Stepanov's point-counting method for curves over finite fields into an argument about primes, with a tensor in place of a determinant. Andrew Sutherland (MIT) then rebuilt the 199,784-line Lean proof in a sandbox and replayed it through six independent kernels, and every check passed.

## Why it's lovely

This is the oldest dream in the subject played straight. Weil proved RH for curves over finite fields, and Stepanov and Bombieri later gave an elementary proof: build a function that vanishes to high order r at every rational point, compare pole degrees, and get N ≤ D/r. The paper's Table 1.1 sets up the dictionary for the integers. Rational points become primes p ≤ M with weight log p, the auxiliary function becomes a nonzero integer n, and degree becomes log |n|. The product formula replaces "zeros equal poles". Fermat's little theorem gives a^p − a ≡ 0 (mod p), but that integer depends on the prime it is meant to vanish at. The fix that fails is a Vandermonde determinant. The fix the paper adopts is a tensor, an array with several indices, read through "tensor functionals". The same arithmetic tensor theory sits under the abc card (2868) and the 9/4 matrix-multiplication card (1964).

The second half of the story suits a library that cares about trust. Sutherland's page treats the proof as an untrusted artifact. It builds it offline, checks that Mathlib is byte-identical to a pristine copy, and runs `#print axioms` on every theorem (only propext, Classical.choice and Quot.sound). It then replays 2,008 modules through Lean's own checker and lean4lean, and the exported proof through con-leche, con-ron, nanoda, and Lean's default and paranoid kernels under the lake comparator. That is the right shape for any "trust the certificate, not the prover" pipeline in ano.

## Key ideas

- **Theorem 1.1 (ERH).** For every number field K, each zero of ζ_K(s) with 0 < Re s < 1 has Re s = 1/2. K = ℚ gives RH. Corollary 1.2 places all zeros of finite-order Hecke L-functions, and all zeros and poles of Artin L-functions, on the line. The authors note the argument "does not exclude poles on the critical line".
- **Model.** Stepanov's method in Bombieri's form: a function on X × X vanishing along the diagonal, restricted to the graph of Frobenius, gives r(N + 1) ≤ rQ + (2g + 1)Q. The arithmetic analogue bounds a weighted count of primes, Σ_{p≤M} log p ≤ D/r, from an integer divisible by p^r for every p ≤ M.
- **Structure.** Twenty sections from "a persistent excess of primes" through tensor functionals and the product formula, radial probes for finite tensors, Frobenius and "the pressure of a product", spectral cuts to finite certificates, and multiplicity "digit by digit".
- **Lean.** The solution and its repository imports come to 1,081 modules and 199,784 lines on top of Mathlib. OpenAI's challenge files state RH (via Mathlib's `RiemannHypothesis`), GRH and ERH, plus a separate HeckeArtin challenge. Each passes the comparator: "Your solution is okay!".
- **Independent check (Sutherland, run with Claude Code on a 192-core machine).** Sandboxed 210 s build; 2,008 of 2,008 modules accepted by both leanchecker and lean4lean; export comparisons pass under every bundled kernel, including nanoda, which OpenAI's configuration had disabled.

## Caveats

- This is a 2026 OpenAI manuscript, authored only as "OpenAI", with no human process account and no journal refereeing. I read the introduction, sketch and contents, not the 20-section proof.
- Sutherland's page says it plainly: the checks cover the statements in OpenAI's challenge files, and "whether they say what the papers claim is a separate question, not settled by these checks". The ERH statement quantifies over analytic continuations because Mathlib's `dedekindZeta` is only the Dirichlet series. That is a sensible choice, but it is the kind of encoding detail to audit.
- Priority is tangled. Alpöge announced Claude proofs of GRH and ERH (card 2685). AI-assisted ERH proofs over totally real and CM fields were announced by others. OpenAI says it worked independently and claims no priority.
- In the 12-13 Curiosity run this paper was held back by the cap and because the RH thread was already in the library. HN (485 points) and the verification page are what moved it.

## Links

- Paper (PDF): https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf
- Release folder: https://github.com/openai/math/tree/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026
- Family 384 entry: https://github.com/openai/math/blob/main/CONTENTS.md#family-384
- Independent verification (Sutherland, MIT): https://math.mit.edu/~drew/erh/
- Earlier GRH verification page (for card 2685): https://math.mit.edu/~drew/grh/
