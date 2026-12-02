---
title: "EFX Need Not Exist"
authors:
  - "Hannaneh Akrami"
  - "Simon Mackenzie"
  - "Alexander Mayorov"
  - "Kurt Mehlhorn"
  - "Shreyas Srinivas"
  - "Mashbat Suzuki"
  - "Christoph Weidenbach"
year: 2026
venue: "arXiv preprint (cs.GT, cs.DS); v4 merges arXiv:2605.06451"
arxiv: "2604.18216"
doi: null
source: "https://arxiv.org/abs/2604.18216"
version_reviewed: "v4 (2026-11-10)"
topics:
  - "fair-division"
  - "envy-freeness"
  - "efx"
  - "counterexample"
  - "sat-smt-solving"
  - "lean4"
seed_rank: 2784
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "game-ai"
relevance_score: 8
cites:
  - title: "EFX Need Not Exist"
    url: "https://arxiv.org/abs/2604.18216"
    year: 2026
    arxiv: "2604.18216"
    doi: null
  - title: "Counterexamples to EFX for Submodular and Subadditive Valuations (withdrawn; merged into 2604.18216)"
    url: "https://arxiv.org/abs/2605.06451"
    year: 2026
    arxiv: "2605.06451"
    doi: null
  - title: "With a Counterexample, Mathematicians Show That It's an Unfair World (Quanta, 2 Dec 2026)"
    url: "https://www.quantamagazine.org/with-a-counterexample-mathematicians-show-that-its-an-unfair-world-20261202/"
    year: 2026
    arxiv: null
    doi: null
see: []
---

# EFX Need Not Exist

## One-sentence takeaway

Fair division's favourite open question has a negative answer. Three agents with symmetric, weighted-coverage (hence submodular) valuations over eight goods admit **no** allocation that is envy-free up to any good (EFX). Eight goods is exactly the threshold, since three agents with at most seven goods always have an EFX allocation, and the construction extends to every n ≥ 3 agents with m ≥ n + 5 goods.

## Why it's lovely

EFX was the strongest fairness notion that people expected to hold: you may envy my bundle, but deleting any single item from it, even the one you value least, makes the envy disappear. Over a decade, hundreds of papers proved special cases, and most of the community believed it was true. The truth turned up in a SAT solver. SPASS proved the 3-agent, 7-good formula unsatisfiable (EFX always exists there). Splitting the 8-good case into subcases then produced a satisfying assignment in half an hour, i.e. a counterexample, which surprised the authors themselves. The final instance is small enough to check by hand. Goods A₁A₂ B₁B₂ C₁C₂ x y. Each agent ranks "own type + y" ≻ "the other two types" ≻ "own type + x". One exceptional triple per agent (BCx for a, ACx for b, ABx for c) is worth 7. Relabelling agents together with their types leaves everything invariant, and that symmetry is the whole proof. For an RTS or multi-agent economy designer, this is a crisp warning: once preferences interact (complements, overlapping "features"), even the gentlest envy guarantee can be impossible, so loot or resource allocators need weaker targets such as EF1, α-EFX or charity. That bridge is my reading, not the paper's.

## Key ideas

- **Theorem 1.1.** A 3-agent, 8-good instance with weighted-coverage valuations has no EFX allocation. EFX existence for monotone valuations is equivalent to EFX existence for weighted-coverage valuations, so diminishing returns alone do not save EFX.
- **Theorem 1.2 (tightness).** Every 3-agent instance with ≤ 7 goods and monotone valuations has an EFX allocation. It's proved by a new analysis of "critical conflicts" extending the MMS-feasible invariant technique.
- **Theorem 1.3.** Counterexamples exist for all n ≥ 3 and m ≥ n + 5.
- **Approximate EFX.** α-EFX can fail for α > 2^{−1/6} ≈ 0.891 (subadditive) and α > 0.958 (submodular). Positively, if two of three agents are arbitrary monotone and the third is subadditive, the first two can get EFX and the third 2^{−1/3}-EFX.
- **Method.** A Lean-verified CNF encoding Φ_{n,m} (unsatisfiable iff EFX always exists) was checked by SPASS and DRAT-trim. Z3 searched for a symmetric instance, and the paper keeps only human-verifiable proofs in the main text (Appendix F has the SAT route).

## Caveats

The counterexample needs non-additive valuations. Whether EFX always exists for **additive** valuations is still open, and Quanta's interviewees expect most real-world cases to stay EFX-feasible. The AI-use statement says the SAT formula and unsatisfiability proof involved no AI. GPT 5.2 and 6.1 Sol helped with the Lean lemmas, and GPT 5.5 and Opus 4.8 helped find the simplified symmetric counterexample via Z3 searches. I read the abstract, the introduction, the full counterexample description (Section 3.1) and the AI statement, not the seven-goods proof in Sections 5–6.

## Links

- arXiv abstract: https://arxiv.org/abs/2604.18216
- PDF: https://arxiv.org/pdf/2604.18216
- HTML: https://arxiv.org/html/2604.18216
- Quanta (2 Dec 2026): https://www.quantamagazine.org/with-a-counterexample-mathematicians-show-that-its-an-unfair-world-20261202/
