# Curiosity radar — 2026-12-19

- Batch: `curiosity-2026-12-19`
- Branch: `radar/curiosity-2026-12-19`
- Starting main: `fcc15ef` (2916 cards, max rank 2916, next rank 2917). Previous logs: 12-17 curiosity (2901-2905), 12-17 craft (2906-2907), 12-18 archive (2908-2912), 12-18 frontier (2913-2916).
- Daypart: Curiosity (odd date, 00:00 Europe/Bucharest slot on Saturday 19 Dec; fired 23:46 EET on Friday 18 Dec = 21:46 UTC).
- Keep cap: ≤15% of the strict shortlist (`keep_rate: 0.15`, hard cap), recency flexible.
- Window: arXiv `submittedDate` 2026-12-16 to 2026-12-19 (overlaps the tail of the 12-17 pass, deduped), web items since 2026-12-16 21:45 UTC.

## Sources and status

- arXiv API (`export.arxiv.org`, `cat:X AND submittedDate:[202612160000 TO 202612190000]`, 500 per page, 3 s pacing) over 81 categories: the Curiosity extras (math.CT, math.CO, math.DS, physics.class-ph, q-bio.*, cs.CG) plus other math.*, physics.*, nlin.*, cond-mat.stat-mech/soft, quant-ph, gr-qc, hep-th, astro-ph.EP and cs.DM/CC/FL/LO/GT/DS/GR/SC/IT/MA/NE/PL: ok, **1,741 ids**, no failures.
- Hacker News (Algolia `search_by_date`, points>40, since 2026-12-16 21:45 UTC, `numericFilters` URL-encoded): ok, **120 stories**.
- Quanta RSS: ok, 5 items ("Why Does Nature Rhyme?" 18 Dec; asteroids 16 Dec; protein-folding expert 14 Dec; others older). All secondary journalism, none kept.
- Not polled: OpenReview, ACL Anthology, Papers with Code (no Curiosity recency feed), X.
- Auth: `gh` authenticated as anghel4d. Raw responses are in scratch (`/workspace/broadside-observer-scratch/c1219`), not committed.

## Funnel

- Raw polled: **1,866** (1,741 arXiv + 120 HN + 5 Quanta).
- Dedupe against seen.json (arXiv ids in any key, normalized titles), seeds/cards, summaries and run logs: **371 arXiv ids dropped**. Unique and new: **1,495** (1,370 arXiv + 120 HN + 5 Quanta).
- Cheap filter: ML/systems/quant-ph/hep-th/gr-qc/numerical-analysis/optimisation/statistics/PDE-analysis categories were dropped by category (605 ids); **765 titles in the remaining maths, physics, nlin, cond-mat, q-bio and astro-ph categories were read by hand**, plus all 120 HN titles.
- Abstracts read: **21 arXiv**.
- Strict shortlist: **21**. Full text opened for all 3 keepers.
- Keepers: **3** (3/21 = **0.143**, under the 0.15 cap).

## Keepers

| rank | title | source | score | why |
|---|---|---|---|---|
| 2917 | The critical connectivity of Kuramoto networks is 0.6929077... | 2612.25900 (O'Keeffe) | 7 | The sharp density threshold for synchrony of identical Kuramoto oscillators is an algebraic number of degree eight, not the conjectured 3/4; extremal networks are split four-cluster states, and the matching upper bound uses a cubic square-state argument plus exact Bernstein-basis certificates. Successor of card 2790. |
| 2918 | Four Smaller Cubes Are Necessary and Sufficient to Cover a Unit Cube | 2612.26604 (Long) | 7 | The d = 3 case of the cube-covering conjecture q(d) = d + 1 (Kuperberg and Fejes Tóth, Oberwolfach 1997): three smaller rotated cubes never cover the unit cube, though they can cover all twelve edges. Parity argument, thirteen cases, integer Bernstein certificates. |
| 2919 | Perfect rhythmic tilings | 2612.27446 (Grochowski–Grytczuk–Przybyło) | 7 | Tom Johnson's rhythmic-tiling puzzle: tilings by k-note voices at distinct tempi exist for every k and all large n, with an exact divisibility characterization of the difference sets; also Levine's 1968 and Nordh's conjectures in range. |

## Near-keepers (recorded in seen.json `curiosity_2026_12_19_near_keepers`)

- 2612.29420 (Huang) independent Lean 4-formalized proof of the Kuramoto threshold, linked from card 2917, not minted.
- 2612.28777 plane tiled by infinitely many congruent strips with no two parallel; 2612.27837 the knot 5₂ needs 36 lattice sticks; 2612.28841 regular n-gons (n ≥ 5) cannot be cut into two pieces forming a rectangle; 2612.29241 Turán's conjecture for complete 3-uniform hypergraphs is false; 2612.27985 McShane–Rivin area conjecture; 2612.27578 strongly aperiodic monotiles in odd prime dimensions; 2612.26510 Cohn–Woo conjecture on ten points of S³ disproved; 2612.26314 magnetostatic indeterminism; 2612.27815 Mpemba microstates; 2612.28927 torsion in Khovanov homology.

## Other shortlisted, not kept

2612.28258 the parabola on graph paper, 2612.26250 kissing number of punctured tori, 2612.29020 Borsuk problem on the {-1,0,1}-cube, 2612.29378 weighted permanent conjecture, 2612.28939 Klingenberg–Sakai counterexample, 2612.29079 geometry of turbulence (Cl(3,2); speculative), 2612.26179 circadian waveforms.

## Notable rejects

- Quanta "Why Does Nature Rhyme?" and the spinning-asteroids story: secondary journalism, no primary paper linked.
- HN: "Claude Conjectures" (Anthropic), "Mathocalypse Tracker", "Condemn Alpöge and Anthropic's anti-scientific behavior", these are commentary or lab/AI-news items, not primary papers; "Superconductivity in high-pressure hydrides confirmed near the ice point" is a press item with no primary paper fetched. Not minted. "Elliptic Curve Discrete Logs in L[1/2, ...]" is the same unreviewed extraordinary claim handed to Frontier/security on 12-17.
- Hand-offs: Gemini Helium, GPT-Live-1.2, Mistral 5, Anthropic Rattle → Frontier; NoModem, Kitten Red, GCC/Clang string sort → Craft.

## Notes

- Mix: 1 dynamics/physics (Kuramoto), 1 discrete geometry (cube covering), 1 combinatorics and music (rhythmic tilings). All three disclose AI assistance (2917 heavily, 2919 for argument development and editing); the cards repeat it in Caveats. 2918 has no AI statement in the text read.
- Every number on the cards comes from the PDFs read; DOIs were checked against Crossref and arXiv/Rutgers URLs return HTTP 200.
- `see` edges: 2917 → 2790. 2918 and 2919 have none.
- seen.json: added `curiosity_2026_12_19_*` keys (batch, count, arxiv, titles, urls, near_keepers, shortlist, screened, funnel). Top-level `arxiv`, `titles` and `urls` got the keepers; `curiosity_batch` = `curiosity-2026-12-19`, `curiosity_count` = 3.
- LinkedIn repost queue not touched (paused). Topic, source and daypart registries: no edits. No existing card edited.

## Validation

- `grep -L '^## Links'` on the new cards: empty; all five canonical sections present in each.
- `seeds/app` build (`npm run build`): packed 2919 cards, 38 lineage docs and 3 canvases; tsc and vite build pass. Generated JSON and node_modules left untracked.

## Suggestions (human-gated, not applied)

- **Curiosity categories:** add `math.MG` (keeper again in 2918), `nlin.AO` (2917) and `physics.hist-ph` (near-keeper 2612.26314) to `extra_arxiv_categories`; `math.MG` is also suggested in the 12-17 log.
- **Existing-card `see` link (not applied):** 2790 → 2917.
