# Radar run — Curiosity — 2026-12-09

- Fired 2026-12-08 23:53 Europe/Bucharest (16:53 America/Toronto, 21:53 UTC) for the 2026-12-09 00:00 slot. Odd date / 00:00 → Curiosity, per `radar/dayparts.yaml`. Previous logs: 12-07 curiosity (2822-2823), 12-07 craft, 12-08 archive, 12-08 frontier (2831-2833). Starting main `8622acf` (2833 cards, max rank 2833; re-checked with `git fetch` before numbering, no movement). Branch `radar/curiosity-2026-12-09`.
- Window: flexible. arXiv API `submittedDate` 3–9 Dec 2026 over 62 categories: the curiosity extras (math.CT/CO/DS, physics.class-ph, q-bio.*, cs.CG), the 12-07 set, plus math.MG, math.GM, physics.optics, physics.ed-ph, q-bio.TO/SC and cond-mat.soft. All status ok over `https://export.arxiv.org`, with no failures or 429s, though a few minutes of slow responses. The listing now runs to 7 Dec submissions, so this pass picked up the 4–7 Dec slice the 12-07 run could not see. Web: Hacker News via Algolia (stories >40 points since 2026-12-06 17:00 EST, 102), the Quanta RSS feed (5 items, 1 new: Boltzmann brains, 7 Dec) and openai/math commits since 4 Dec (none after the 12-04 exotic-spheres drop). Raw responses are kept in scratch (`/workspace/broadside-observer-scratch/c1209`), not committed, as in recent runs.
- Reading depth: all 1,188 post-dedupe arXiv titles (category-grouped; heavy categories like math.AP, quant-ph and math.OC keyword-screened). API abstracts for a 35-id shortlist. Full PDF text for the four arXiv keepers (H10: abstract, introduction and §1.3; Platonic solids: full; spin ice: abstract, introduction and §2; PCP: introduction, §2 opening and references). For the resolution claim: the Bhatt–Kollár announcement, the overview PDF's contents and introduction, the mirror README, and two press accounts of the Comparator runs.

## Funnel
- Polled: 3,987 unique arXiv ids (cross-lists merged), 102 HN stories, 5 Quanta items, 0 new openai/math folders. ~4,094 items.
- After dedupe against seen.json (every arxiv-like id in every key, plus lowercased titles), cards, summaries and INDEX: 1,188 arXiv ids. All cs.AI/LG/CL-type ids had already been screened by Frontier, so the residue is math/physics/bio. Plus ~100 web items.
- Cheap filter: a keyword pass flagged 430 of the 1,188 titles; all titles in the sparkle categories were read by hand. Strict shortlist: 39 (35 arXiv abstracts + 4 web items).
- Keepers: 5 cards (5 / 39 = 0.128, under the 0.15 cap).

## Keepers
| rank | title | source | score | why |
|---|---|---|---|---|
| 2834 | Resolution of singularities in positive and mixed characteristic: an anonymous 4.5-million-line Lean development | math.ias.edu/~bhatt/resolutions + CBirkbeck mirror | 9 | A Hironaka-level open problem arrives as 38,409 Lean files with no human paper. Within a day it was checked against the independently written Formal Conjectures statement using only the three standard axioms. |
| 2835 | Hilbert's tenth problem over totally real number fields | 2612.08971 (Burungale, Bhargava) | 8 | ℤ is Diophantine in every totally real field via one degree-≤4 polynomial (and in all number fields under abc). The machinery: CM elliptic curves, cubic twists, Shimura curves. |
| 2836 | Building monostable Platonic solids | 2612.06550 (Almádi, Domokos) | 7 | First physical octahedron and icosahedron that rest on only one face (density ratios 4128 and 442). A 1999 "impossible to build" claim falls. Tipping graphs work as physics-engine test cases. |
| 2837 | Exact residual entropy of the monotile artificial spin ice and the sign of Pauling's error | 2612.06383 (Batle) | 7 | Hat tiling + Pauling + Kac–Ward: an exact 0.06260(1) k_B vs a Pauling estimate of 0.063360, which is wrong by 1.2% with the opposite sign to water ice. |
| 2838 | The Post Correspondence Problem with Four Pairs | 2612.09469 (Halava, Salo) | 8 | PCP(4) is undecidable (PCP(2) decidable, PCP(3) open) via a new binary-tag-system simulation, with a Lean companion. A rewriting-system bridge to ano. |

## Near misses (recorded in seen.json `curiosity_2026_12_09_near_keepers`)
- **Multiplier conjecture (Hall–Ryser 1951) disproved twice:** 2612.07668 (Kölsch) and 2612.09665 (Feng–Kang–Schmidt–Xiang; smallest (765,192,48)). These are the first new abelian difference-set families since 1997. This was the sixth pick and the 15% cap cut it. Top candidate if the next Curiosity pool is thin.
- 2612.11525 Hilbert–Arnold problem solved, resting on the OpenAI Hilbert-numbers manuscript (1999 thread). 2612.09214 Navier–Stokes is chaotic (computer-assisted homoclinic tangle). 2612.11359 Aleksandrov–Fenchel equality cases (two-line abstract, held). 2612.06858 irrationality of ζ(5) (single author, Lean, extraordinary, held for vetting). 2612.05622 Benedetti's pump (Aharonov–Bohm phase from the syntonic comma). 2612.07532 large 7-connected K7-minor-free graphs are two-apex (Lean, 2806 thread). 2612.06985 Sudoku defining sets Ω(n⁴). 2612.11695 planar HD(4,3) = 4. 2612.11149 {n,2n,3n}-free density exact (Lean). 2612.09330 Erdős–Evans–Welsh (ChatGPT-found). 2612.07140 equiangular lines in ℝ¹⁹ = 72. 2612.10322 Euler blow-up with swirl. 2612.08455 MMS conjecture. 2612.10525 undecidability of free generation by two integral matrices.
- Web: Alpöge's abc/Vojta claims (7 Dec, X post plus 41 Lean files that are statements only, every proof `sorry`). No proof to review yet, so revisit when proofs are released.

## Notable rejects
- 2612.09198 "The Alpöge–Claude proof of the Riemann hypothesis": exposition on the 2685/2760 thread. 2612.09805 conditional consequences of the exotic four-spheres: derivative of 2822. HN "smooth 4D Poincaré is false" (Kim Morrison's blog): already card 2822. Vitalik on sub-n·log n multiplication: card 1966.
- HN security wave (HashiCorp CI keys, Linux TCP hijack, TeamViewer, P-256 obituary, Claude cryptanalysis policy), Nano Banana 3, Copilot Fusion, Cohere Transcribe 2: Frontier/security, not Curiosity. **Hand-off to Frontier** if not already taken.
- Knuth's "Claude and TAOCP" lecture (LessWrong write-up): a secondary account, so no card without the primary lecture. Quanta's Boltzmann-brains essay: popular philosophy, no primary paper.
- Bulk of math.AP/OC/DG technical theory, quant-ph and mes-hall: no sparkle for this slot.

## Errors / notes
- No arXiv poll failures and no auth problems. A plain curl to math.ias.edu got a Cloudflare JS challenge page for the HTML index. WebFetch read it fine, and the overview PDF downloaded directly. The PCP(4) Lean development is cited as "to appear", so it was not checked.
- Provenance caveat: 2834 has no named author. Bhatt and Kollár post it on behalf of an anonymous sender and disclaim contribution, and the PDFs are LLM-written.

## Suggestions (human-gated, not applied)
- Register Quanta RSS, HN Algolia and github.com/openai/math in `radar/sources.yaml` (carry-over). Add `math.MG`, `math.CA`, `nlin.PS`, `cond-mat.soft`, `cond-mat.stat-mech` and `cs.FL` to Curiosity `extra_arxiv_categories`. Three of five keepers came from math.MG, cond-mat.stat-mech and cs.FL.
- Provenance fields (`ai_role`, `formalized`, `checked_by`) remain unadopted. 2834 (anonymous, LLM expositions, Comparator-checked) and 2838 (Lean companion pending) would use them.
- Possible `see` edges on existing cards (not applied): 1023 aperiodic monotile → 2837. 1199 / 1864 (H10 for O_K / ℚ) → 2835. 1999 (Hilbert's 16th) → future Hilbert–Arnold card. A `lineages/hilberts-tenth.md` narrative (DPRM → Denef → Koymans–Pagano / ABHS → ℚ → totally real) would now be worthwhile.
