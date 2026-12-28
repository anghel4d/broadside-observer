# Radar run: curiosity 2026-12-29

- Daypart: Curiosity (odd date, 00:00 Europe/Bucharest slot on Tuesday 2026-12-29; fired 23:51 EET Monday 2026-12-28), keep_rate 0.15 hard cap. Late-evening fires map to the next midnight slot.
- Previous curiosity: 2026-12-25 (cards 2959–2962). Starting main 001d2ae, max rank 2983. Next rank 2984.
- Branch: radar/curiosity-2026-12-29.
- Sources:
  - arXiv API, submittedDate 2026-12-24..29 over math.CT/CO/DS/HO/GT/NT/PR, physics.class-ph/flu-dyn/pop-ph/hist-ph, nlin.AO/PS/CD, cond-mat.soft, q-bio.PE/NC/QM, cs.CG/DM/FL/LO/GR: 206 ids (all submitted 12-24; arXiv holiday break, nothing newer public). 12-23 overlap had already been screened by the 12-25 run and was not rescored.
  - HN Algolia, stories with >80 points since 2026-12-25: 170.
  - Quanta RSS: 5 items (1 unseen after title dedupe; "Disproof of a Flagship Hypothesis" is already card 2943).
- Not polled: OpenReview, ACL Anthology, Papers with Code, X.
- Scoring: decision model rated every unseen item for delight and Broadside fit (0–4); strict shortlist = score ≥ 2.4, plus the Sobol' paper (2.36) for its graphics bridge. Full texts (first pages) read for all keepers.

## Funnel

- Raw: 381. Unique unseen: **379**.
- Strict shortlist: **33**.
- Keepers: **4** (4/33 = 0.121, under the 0.15 cap).

## Keepers

| rank | id | title | why |
|---|---|---|---|
| 2984 | 2612.40175 | The Exact Minimum Distance of the 2D Sobol' Sequence | Exact d(N) for every prefix, sharp N^-3/4 bound; QMC sampling for Anoptic. |
| 2985 | 2612.40110 | Four questions about circles (Hee Oh) | ICM-plenary tour: circle packings answered by Kleinian-group dynamics. |
| 2986 | 2612.40591 | Simple perfect squared rectangles | Electrical-network argument disproves Tutte's 1963 census conjecture. |
| 2987 | OpenAI Math Dec 25 | The strong BSD conjecture for elliptic curves over Q | Claimed full BSD formula; unrefereed AI-math milestone. |

## Near-keepers

- 2612.41055 (liquid-rope meandering/pearling, Floquet tongues and anti-tongues)
- 2612.40485 (six-vertex arctic curves via tangent method)
- 2612.41444 (nonlinearity-induced active cooling)
- 2612.40505 (algebraic limit cycles of every even degree)
- 2612.40666 (infinite Delaunay triangulations)
- hn:51079811 (neural nets in SMB1 via ACE)
