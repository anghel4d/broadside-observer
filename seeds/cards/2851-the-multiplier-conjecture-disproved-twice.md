---
title: "The multiplier conjecture disproved twice: new infinite families of abelian difference sets (Kölsch; Feng–Kang–Schmidt–Xiang)"
authors:
  - "Lukas Kölsch"
  - "Tao Feng"
  - "Lihong Kang"
  - "Bernhard Schmidt"
  - "Qing Xiang"
year: 2026
venue: "arXiv preprints (math.CO), two independent papers"
arxiv: "2612.09665"
doi: null
source: "https://arxiv.org/abs/2612.09665"
version_reviewed: "2612.07668 v1, 4 Dec 2026 (abstract, introduction, family list, §5 examples, AI statement) and 2612.09665 v1, 6 Dec 2026 (abstract, introduction, Theorem 1.1, Table 2, AI statement)"
topics:
  - "difference-sets"
  - "multiplier-conjecture"
  - "counterexamples"
  - "symmetric-designs"
  - "finite-fields"
  - "ai-assisted-search"
seed_rank: 2851
seed_batch: "curiosity-2026-12-11"
reviewed: "2026-12-10"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "A new family of abelian difference sets disproving the multiplier conjecture"
    url: "https://arxiv.org/abs/2612.07668"
    year: 2026
    arxiv: "2612.07668"
    doi: null
  - title: "Five infinite families of counterexamples to the multiplier conjecture"
    url: "https://arxiv.org/abs/2612.09665"
    year: 2026
    arxiv: "2612.09665"
    doi: null
  - title: "Cyclic incidence matrices"
    url: "https://doi.org/10.4153/cjm-1951-050-8"
    year: 1951
    arxiv: null
    doi: "10.4153/cjm-1951-050-8"
  - title: "A survey of the multiplier conjecture"
    url: "https://doi.org/10.1007/s10623-015-0153-8"
    year: 2016
    arxiv: null
    doi: "10.1007/s10623-015-0153-8"
see: []
---

# The multiplier conjecture disproved twice: new infinite families of abelian difference sets (Kölsch; Feng–Kang–Schmidt–Xiang)

## One-sentence takeaway

Two papers posted two days apart, which do not cite each other, disprove the multiplier conjecture for abelian difference sets, a question that goes back to Hall and Ryser in 1951. Both build infinite families of difference sets in which a prime dividing the order n = k − λ, and coprime to the group order v, fails to be a multiplier. Both report the same smallest case, a (765, 192, 48) difference set in a group of order 765 for which 2 is not a multiplier. Both describe their families as the first new parameter families of abelian difference sets since 1997.

## Why it's lovely

A difference set is a subset D of a group in which every non-identity element arises as a "difference" d₁ − d₂ exactly λ times, the same perfect evenness that makes Singer's projective planes work. Multipliers are the symmetries that let you guess these objects before you find them: if t·D is just a shift of D, the search space collapses. For 75 years the folklore was that the size condition in Hall and Ryser's First Multiplier Theorem (p > λ) was an artefact of the proof. Hall and Ryser said in 1951 that they could not find an example showing it was essential, and McFarland later wrote that his group-ring counterexamples "perhaps" cast doubt on the conjecture. Now there are counterexamples, and twice over.

The Broadside angle is method. Kölsch says ChatGPT 6 wrote the code that found the smallest example, and that he then generalised its structure into the family with the AI's help. Feng–Kang–Schmidt–Xiang say Claude and ChatGPT implemented the searches for initial examples, while the key idea (look for difference-set representations of Ionin's symmetric designs) was the authors' own. The pattern is "machine finds the small witness, humans see the family". It is the most reusable workflow in the AI-maths thread, and both papers document it unusually precisely. A side note that is my framing, not the papers': cyclic difference sets also sit behind classic coded-aperture masks and flat-autocorrelation sequences, so new parameter families are not purely decorative.

## Key ideas

- **The conjecture.** For an abelian (v, k, λ) difference set of order n = k − λ, every prime p with p | n and p ∤ v is a multiplier: tD = D + g for some g. Proved when p > λ (First Multiplier Theorem), and extended by Menon, McFarland, Leung–Ma–Schmidt and others under coprimality conditions.
- **Kölsch (2612.07668).** He combines a McFarland difference set with a classical cyclic relative difference set, in F_p^r-type elementary abelian × cyclic groups. The first admissible case, p = 3 and r = 2, gives t = 4 = 2² with ℓ = 2 and a family in F₃² × C_{5M}. The smallest member, m = 2, is a (765, 192, 48) set in C₃ × C₂₅₅, listed as open by the Gordon–Schmidt survey and the La Jolla repository. Every member violates the conjecture.
- **Feng–Kang–Schmidt–Xiang (2612.09665).** Five infinite families of counterexamples, all in noncyclic abelian groups with gcd(v, n) > 1. They come from base difference sets (McFarland with q an odd prime, Spence, their complements, and Hadamard of order 9^α with α ≥ 2) combined with relative difference sets built from trace-one elements of finite fields. They realise the parameters of Ionin's symmetric designs. Smallest: (765, 192, 48) in Z₃² × Z₈₅, where 2 is not a multiplier. Table 2 lists 13 parameter sets with v < 10⁶, each previously "open" in La Jolla as of 5 Dec 2026.
- **Why nobody saw it.** In every previously known abelian family with gcd(v, n) > 1, every prime divisor of n also divides v, so the conjecture had no test case of this kind at all.
- **Still open.** The counterexamples are noncyclic, so Hall and Ryser's original question for *cyclic* difference sets remains open.

## Caveats

These are v1 preprints, not yet refereed, although the constructions are explicit and the smallest case is checkable by computer. I read the introductions, main theorems, tables and AI statements, not every proof. That the two papers are independent is inferred from their dates and from the fact that neither cites the other. The coded-aperture remark is my own context. This was the top near-keeper of curiosity-2026-12-09, minted here.

## Links

- Kölsch, arXiv abstract: https://arxiv.org/abs/2612.07668
- Kölsch, PDF: https://arxiv.org/pdf/2612.07668
- Feng–Kang–Schmidt–Xiang, arXiv abstract: https://arxiv.org/abs/2612.09665
- Feng–Kang–Schmidt–Xiang, PDF: https://arxiv.org/pdf/2612.09665
- Gordon–Schmidt survey (DOI): https://doi.org/10.1007/s10623-015-0153-8
