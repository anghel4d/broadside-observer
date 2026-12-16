---
title: "Beal's conjecture and primes of order three"
authors:
  - "OpenAI"
year: 2026
venue: "OpenAI Math Release preprints (December 14, 2026 edition, family 385; committed 15 Dec 2026), with Andrew Sutherland's independent verification page (MIT)"
arxiv: null
doi: null
source: "https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf"
version_reviewed: "December 14, 2026 edition PDF, 45 pp. (abstract; Section 1 incl. Theorems 1.1-1.3, §1.2 history and §1.3 proof outline; Section 2 opening incl. Lemma 2.1 finite computation and Lemma 2.2; section headings 3-9; references); release README; verification/README.md; lean/docs/385.md; Sutherland's verification page as last updated 2026-12-15 15:21 UTC (read 16 Dec 2026)"
topics:
  - "beal-conjecture"
  - "fermat-last-theorem"
  - "generalized-fermat-equation"
  - "heights"
  - "lean-formalization"
  - "independent-verification"
  - "ai-mathematics"
seed_rank: 2901
seed_batch: "curiosity-2026-12-17"
reviewed: "2026-12-16"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "Beal's conjecture and Fermat's Last Theorem: verification status (Andrew Sutherland)"
    url: "https://math.mit.edu/~drew/beal/"
    year: 2026
    arxiv: null
    doi: null
  - title: "OpenAI Math Release, family 385 entry (Beal's conjecture and powerful progressions)"
    url: "https://github.com/openai/math/blob/main/CONTENTS.md#family-385"
    year: 2026
    arxiv: null
    doi: null
  - title: "On the equations z^m = F(x, y) and Ax^p + By^q = Cz^r"
    url: "https://doi.org/10.1112/blms/27.6.513"
    year: 1995
    arxiv: null
    doi: "10.1112/blms/27.6.513"
  - title: "Twists of X(7) and primitive solutions to x^2 + y^3 = z^7"
    url: "https://arxiv.org/abs/math/0508174"
    year: 2007
    arxiv: "math/0508174"
    doi: null
see:
  - "2868-the-abc-conjecture-with-an-explicit-tower-bound"
  - "2885-the-extended-riemann-hypothesis-for-dedekind-zeta-functions"
  - "2685-alpoge-s-lean-proof-of-the-riemann-hypothesis-and-grh-for-dirichlet-l-fu"
---

# Beal's conjecture and primes of order three

## One-sentence takeaway

OpenAI's family-385 manuscript claims Beal's conjecture: if x^i + y^j = z^k in positive integers with i, j, k ≥ 3, then x, y, z share a prime factor. Equal exponents give a new proof of Fermat's Last Theorem. Andrew Sutherland (MIT) rebuilt the separate 176,218-line Lean proof in a sandbox and every kernel and comparator check passed.

## Why it's lovely

Beal's conjecture is the banker's-prize problem (Mauldin dates Andrew Beal's formulation to summer 1993; Beukers credits Tijdeman and Zagier in 1994). It is the cleanest-sounding strengthening of Fermat: allow different exponents, and the only escape is a common factor. The paper does not go through modular forms the way Wiles did. Its engine is a height bound on "3-full" numbers (every prime appears at least cubed): in any coprime sum A = B + C of 3-full integers, the size is bounded by a power of the product of the primes p ≥ 5 that appear to exactly the third power (Theorem 1.2). If at least two terms are 4-full, everything is below 2^57, and then a plain search finishes the job. Lemma 2.1 enumerates 23,299 powers and 271,433,350 pairs in unsigned 64-bit arithmetic and finds 425 hits, none coprime. The stubborn case of two cubes goes to the Eisenstein integers ℤ[ζ₃], where Gauss's trick of rotating the three linear factors of x³ + y³ so that they sum to zero turns the equation back into a primitive sum and pins the exponent to k ≤ 38, inside Chen and Siksek's known range.

The side results are almost as charming. The only perfect-power repunits (xⁿ − 1)/(x − 1) are 121, 400 and 343 (Nagell–Ljunggren, Corollary 8.2). Over the rationals, two signed powers can sum to one only as 9 − 8 = 1 (a rational Catalan, Theorem 9.1). The bridge to our work is the shape of the proof, which is my reading: a deep inequality shrinks an infinite problem to a finite box, and a checkable search closes the box. That is exactly how ano wants "trust the certificate" pipelines to look, and the verification page shows the same pattern at the meta level.

## Key ideas

- **Theorem 1.2 (primes of order three).** For every primitive sum of 3-full integers, M < 2^65 P(TᵢTⱼ)^(37500/5027) for i ≠ j, and M < 2^42 P(T₁T₂T₃)^(17550000/4362877). The exponents are below 7.46 and 4.023. With two 4-full terms, M < 2^57.
- **Theorem 1.3 (Eisenstein integers).** Every primitive sum of 4-full Eisenstein integers has H < 37.54 and M < 2^55. Applied to the three rotated factors of x³ + y³ = z^k this gives k ≤ 38.
- **Two covers of the projective line** of degrees six and twelve. Divisibility becomes proximity to the sixth roots of unity, and the "absolute spectral height inequality" from the companion family-385 preprint bounds the local contributions. Each prime p ≥ 5 of order exactly three costs O(log p); the primes 2 and 3 get bespoke treatment (Section 6).
- **Independent of abc.** The introduction notes that OpenAI's explicit abc bound (card 2868) would give a tower-sized bound for all hyperbolic signatures, "far beyond the range of exhaustive search", and that this proof does not use it.
- **Lean.** OpenAI's scope document says the Lean proof of Beal's conjecture differs from the paper's proof. The challenge statement matches the `beal_conjecture` declaration in Google DeepMind's Formal Conjectures (Sutherland compared the text). FLT is deduced in one short module via Mathlib's reduction to coprime bases.
- **Sutherland's checks (run with Claude Code).** 925 modules, 176,218 lines on top of pristine Mathlib. leanchecker and lean4lean replay 925 of 925 modules. Exported proof passes con-leche, con-ron, nanoda (disabled in OpenAI's own configuration, run anyway), Lean's default and paranoid kernels, lake comparator and standalone Comparator. `#print axioms` shows only propext, Classical.choice and Quot.sound. The first export-check attempt ran out of memory because the proof relies on large finite computations carried out by the kernel.

## Caveats

- An OpenAI manuscript credited only to "OpenAI", with no process account and no refereeing. I read the introduction, the outline and the opening of Section 2, not Sections 3-7 where the height bounds are proved.
- Sutherland is explicit that the checks cover OpenAI's challenge statements, and "whether they say what the papers claim is a separate question". Here the Beal statement matches Formal Conjectures and FLT is Mathlib's own definition, which is about as good as statement-matching gets.
- The Lean proof is not a formalization of the paper's argument, so the paper's proof is unchecked by machine. The computational supplement says its programs do not verify the height inequalities, Bruin's results or the published Nagell–Ljunggren computations.
- The paper cites a 2026 preprint by Jaswal announcing the two-cubes case x³ + y³ = zⁿ for every n ≥ 3. HN carried the release twice (172 and 91 points), and the 12-15 Craft run handed it to Curiosity.

## Links

- Paper (PDF): https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf
- Release folder: https://github.com/openai/math/tree/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026
- Family 385 entry: https://github.com/openai/math/blob/main/CONTENTS.md#family-385
- Lean scope document: https://github.com/openai/math/blob/main/lean/docs/385.md
- Independent verification (Sutherland, MIT): https://math.mit.edu/~drew/beal/
- Darmon–Granville 1995, DOI: https://doi.org/10.1112/blms/27.6.513
- Poonen–Schaefer–Stoll (2,3,7): https://arxiv.org/abs/math/0508174
