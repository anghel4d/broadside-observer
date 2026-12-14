---
title: "A counterexample to Jacobson's conjecture"
authors:
  - "Jason Fang"
  - "Jason Bell"
year: 2026
venue: "arXiv preprint (math.RA), 11 Dec 2026"
arxiv: "2612.17947"
doi: null
source: "https://arxiv.org/abs/2612.17947"
version_reviewed: "v1 (11 Dec 2026): abstract, Section 1 history, Section 2 strategy (idealizers, triangular rings), AI-use statement, references"
topics:
  - "noncommutative-algebra"
  - "noetherian-rings"
  - "jacobson-radical"
  - "counterexamples"
  - "ai-mathematics"
seed_rank: 2888
seed_batch: "curiosity-2026-12-15"
reviewed: "2026-12-14"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "An example in Noetherian rings"
    url: "https://doi.org/10.1073/pnas.54.4.1035"
    year: 1965
    arxiv: null
    doi: "10.1073/pnas.54.4.1035"
  - title: "A counterexample in Noetherian rings"
    url: "https://doi.org/10.1073/pnas.54.4.1036"
    year: 1965
    arxiv: null
    doi: "10.1073/pnas.54.4.1036"
see: []
---

# A counterexample to Jacobson's conjecture

## One-sentence takeaway

There is a left and right noetherian complex algebra whose Jacobson radical J has a nonzero intersection of all its powers, ⋂ Jⁿ ≠ 0. That disproves the conjecture Jacobson raised in 1956 and Herstein sharpened in 1965. The paper says the construction and proof "were discovered by Claude Fable 5.2", working from research notes made with ChatGPT-6 Astra.

## Why it's lovely

Krull's intersection theorem makes ⋂ Jⁿ = 0 automatic for commutative noetherian rings, and for seventy years everyone expected the noncommutative two-sided case to behave the same way. Small and Herstein's 1965 back-to-back PNAS notes already killed the one-sided version with a 2×2 triangular ring [[D, Frac D], [0, Frac D]]. That trick could not go two-sided, because Frac D is not finitely generated over D. The new paper keeps Small's triangular shape. It only needs local noetherian algebras R, R′ and a bimodule M that is finitely generated on both sides with ⋂ Iⁿ M ≠ 0. It builds them from idealizer subrings of a ring of difference operators, and the key input is, surprisingly, elementary properties of the formal Borel transform from resurgence theory.

The human story is unusually candid. The first author spent months on the problem with ChatGPT and collected a pile of notes. Claude then reviewed them and found "an ingenious construction" after about ten days. The second author "played no role in the discovery" and wrote the exposition and the history. There are no plans to submit it to a journal.

## Key ideas

- **Reduction (Section 2).** If R, R′ are noetherian local k-algebras with radicals I, K and residue field k, and M is an (R, R′)-bimodule finitely generated on both sides with ⋂ₙ Iⁿ M ≠ 0, then the triangular ring Γ = [[R, M], [0, R′]] is a two-sided noetherian counterexample.
- **Ingredients.** Idealizers in a ring of difference operators (in the line of Jategaonkar's noetherian-bimodule program, Rogalski and Sierra's idealizer rings) and the formal Borel transform (Sauzin's resurgence notes).
- **What survives.** Earlier positive results stand: Jategaonkar and Cauchon for fully bounded noetherian rings, and Lenagan for Krull dimension one. The counterexample must avoid both.

## Caveats

- It is a short arXiv preprint with no refereeing planned. I read the setup and history, not the full verification of the noetherian property, and there is no formal proof.
- A counterexample can be checked far more easily than a theorem can be trusted, but subtle noetherianity arguments are exactly where errors hide. Watch for an expert response.
- The bridge to Broadside is thin. It is here for the provenance thread (AI finds, humans expound) and for the beauty of a 70-year question falling to a 1965 trick done right.

## Links

- arXiv: https://arxiv.org/abs/2612.17947
- PDF: https://arxiv.org/pdf/2612.17947
- Small 1965, DOI: https://doi.org/10.1073/pnas.54.4.1035
- Herstein 1965, DOI: https://doi.org/10.1073/pnas.54.4.1036
