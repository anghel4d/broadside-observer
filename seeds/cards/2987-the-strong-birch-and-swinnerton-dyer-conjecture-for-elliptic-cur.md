---
title: "The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over Q"
authors:
  - "OpenAI"
year: 2026
venue: "OpenAI Math Release preprint, December 25, 2026 edition"
arxiv: null
doi: null
source: "https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026"
version_reviewed: "paper.pdf (Dec 25 2026 edition, repo commit 2026-12-27): abstract, Theorem 1.1 and §1.1 plus the README"
topics:
  - "birch-swinnerton-dyer"
  - "elliptic-curves"
  - "l-functions"
  - "ai-mathematics"
  - "number-theory"
seed_rank: 2987
seed_batch: "curiosity-2026-12-29"
reviewed: "2026-12-29"
pool: "maths-foundations"
relevance_score: 7
---

# The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over Q

## One-sentence takeaway
OpenAI's Dec 25 math release claims the full BSD leading-coefficient formula for every elliptic curve over ℚ. It claims that Ш is finite, that analytic rank equals Mordell–Weil rank, and that L^{(r)}(E,1)/r! = Ω·Reg·#Ш·∏c_p/#E(ℚ)²_tors, a Millennium Prize problem.

## Why it's lovely
The trick is a ratio. Take quadratic twists T₀ and T₁ of ranks 0 and 1. Then L(E,s)·L(T₀,s)^{r−1}/L(T₁,s)^r has its zeros cancel at s = 1. Its central value is pinned down from exact samples at higher integers and matched to a ratio of "arithmetic volumes", for example for the rank-two conductor-389 curve against its −2 and −1 twists. Whether or not the proof survives review, it is the biggest marker yet of AI-produced research mathematics. It follows the earlier OpenAI release in the library (card 1862, the full BSD formula from low Selmer corank) and is a datapoint for Broadside's agents thread.

## Key ideas
- Theorem 1.1: for every E/ℚ of rank r, Ш(E/ℚ) is finite, ord_{s=1} L(E,s) = r, and the leading coefficient equals the BSD product.
- It builds on companion releases: finiteness of Ш with local conditions, rank equality (the Dec 19 rank theorem), and "Synthetic arithmetic cohomology III" for periods, heights and regulators.
- A quotient of L-functions over twists turns a rank-r derivative into a central value, identified with a relative volume in synthetic arithmetic cohomology.
- Side result: the values L(E,m) for m ≥ 2, indexed by ℚ-isogeny classes, are algebraically independent over the field of pure periods.
- The repo commit adds manuscripts together with Lean formalizations. How much of this paper is formalized was not checked.

## Caveats
- An unrefereed, corporate-authored claim of a Millennium problem. Treat it as a claim until number theorists vet it. The chain relies on several same-month companion preprints.
- Only the abstract, Theorem 1.1 and §1.1 were read for this card. No check of the proof or of Lean coverage.
- Curiosity value is high, but direct relevance to Anoptic, ano or the RTS is low.

## Links
- Preprint folder: https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026
- PDF: https://github.com/openai/math/blob/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026/paper.pdf
- HN discussion: https://news.ycombinator.com/item?id=51072320
