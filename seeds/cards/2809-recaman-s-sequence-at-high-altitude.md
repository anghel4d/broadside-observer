---
title: "Recamán's sequence at high altitude"
authors:
  - "Clément Chardine"
year: 2026
venue: "arXiv preprint (math.CO, math.NT)"
arxiv: "2612.03291"
doi: null
source: "https://arxiv.org/abs/2612.03291"
version_reviewed: "v1 (abstract, introduction, AI statement, formalization appendix)"
topics:
  - "integer-sequences"
  - "oeis"
  - "self-interacting-walks"
  - "combinatorial-games"
  - "lean-formalization"
  - "ai-assisted-math"
seed_rank: 2809
seed_batch: "curiosity-2026-12-05"
reviewed: "2026-12-04"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Recamán's sequence at high altitude"
    url: "https://arxiv.org/abs/2612.03291"
    year: 2026
    arxiv: "2612.03291"
    doi: null
  - title: "OEIS A005132 (Recamán's sequence)"
    url: "https://oeis.org/A005132"
    year: 1991
    arxiv: null
    doi: null
see: []
---

# Recamán's sequence at high altitude

## One-sentence takeaway

Far above the values it has already visited, Recamán's sequence obeys a rule with no arithmetic in it: a ±1 walk steps up exactly when some earlier stretch of the walk has a prescribed mean. That reduction turns the growth question into a game on ±1 words and gives the first nontrivial bounds, limsup a(n)/n² ≤ 3/26 by a one-page argument and 1/14 by a small Lean-verified search.

## Why it's lovely

The sequence is a children's rule ("step back by n if you can land somewhere new and non-negative, else forward"), and its pictures are famous. Yet the only growth bound anyone knew was the trivial n(n+1)/2, plus a sourceless benchmark asking for 1/6. The paper's move is to forget the numbers and watch the balance of additions minus subtractions. Among the first 10⁸ steps that balance is just 32. The question becomes a game: can an adversary keep the walk going up? Every inequality W ≤ cD on ±1 words gives a growth constant. c = 2 is proved, and c = 1 is conjectured, which would give a(n) = o(n²) and is equivalent to subtractions having frequency exactly 1/2. The paper also lists the natural approaches that fail and gives the words that refute them, which is rare and generous. Its bridge to ano is that the walk is a tiny standing rule over a visited-set, and the result shows how a membership side-condition becomes a statistic on the walk's own history.

## Key ideas

- **High-altitude locality.** Once a(n) is far above every visited value, whether a step goes down depends only on a window condition on the ±1 history (a "prescribed mean" test). Lean proves the master identity and locality.
- **Bounds.** limsup a(n)/n² ≤ 3/26 by hand and ≤ 1/14 by a Lean-kernel search of about 80,000 positions (half a minute). An earlier version reached 3/64 with 36k lines of certificates.
- **Game view.** If the reach rate is positive, optimal plays converge to stationary walks that obey the rule at every step with no opponent. W ≤ cD gives limsup ≤ (c − 1)/(2c + 2).
- **Conjecture.** c = 1, equivalent to subtraction frequency 1/2 and to a(n) = o(n²).

## Caveats

It says nothing about the famous question of whether every number appears (the smallest absentee is still 852,655 after 10^612 terms). The sharp constant is conjectural. The author reports that Claude was used extensively, to explore, search for counterexamples and write the roughly 1,200-line Lean development and programs. I read the abstract, introduction, AI statement and formalization table.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.03291
- PDF: https://arxiv.org/pdf/2612.03291
- OEIS A005132: https://oeis.org/A005132
