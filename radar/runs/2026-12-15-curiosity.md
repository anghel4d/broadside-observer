# Radar run — Curiosity — 2026-12-15

- Fired 2026-12-14 23:47 Europe/Bucharest (16:47 America/Toronto, 21:47 UTC) for the 2026-12-15 00:00 slot. Odd date / 00:00 → Curiosity, per `radar/dayparts.yaml` (keep_rate 0.15 hard cap, recency flexible). Previous logs: 12-13 curiosity (2867-2872), 12-13 craft (2873-2875), 12-14 archive (2876-2881), 12-14 frontier (2882-2884). Starting main `a9daae3` (2884 cards, max rank 2884), re-checked with `git fetch` before numbering. Branch `radar/curiosity-2026-12-15`.
- Window: arXiv API `submittedDate` 11–15 Dec 2026 over the same 77 categories as 12-13 (855 ids, all dated 11 Dec, so the 11 Dec gap left by the 12-13 pass is now covered), plus the Mon 14 Dec `/new` listings for math, physics, q-bio, nlin, cond-mat, cs.CG, cs.DS, cs.GR, cs.FL, cs.LO, cs.GT, cs.PL and cs.DM (1,116 ids incl. cross-lists and replacements). No failures or 429s. Web: HN via Algolia (stories >40 points since 2026-12-12 22:00 UTC, 101), Quanta RSS (www URL; 1 new item in window), openai/math (no commits since the 12 Dec drop that 12-13 already mined). Raw responses kept in scratch (`/workspace/broadside-observer-scratch/c1215`), not committed.
- Reading depth: 800 of 944 post-dedupe arXiv titles ranked by a small decision model on a curiosity/sparkle rubric (0-3). The remaining 144 (flu-dyn, optics, plasma, ins-det, quant-ph, q-bio, stat, soc-ph tails) read by hand. Abstracts read for a 31-id arXiv shortlist. For keepers: 2885 introduction, sketch, Table 1.1, contents, README and Sutherland's full verification page. 2886 title figure, abstract, contents, Section 1.1, formalization and AI statements, bibliography. 2887 abstract, significance statement, introduction, rules section, figure captions. 2888 Sections 1-2, AI statement, references. 2889 abstract, Section 1, acknowledgements, references. DOIs checked against Crossref and arXiv ids against the arXiv API.

## Funnel
- Polled: 1,537 unique arXiv ids (855 API + 1,116 listing, union), 101 HN stories, 5 Quanta items, 0 new openai/math commits.
- After dedupe against seen.json (all keys incl. `*_screened`), cards, summaries, INDEX and run logs: 944 arXiv ids. HN: the Keeter Koch-snowflake post was already handled (12-01 craft), and openai/math "odd zeta values" is family 382, already covered by 2867.
- Cheap filter: 800 model-ranked plus 144 hand-read titles. Strict shortlist: 34 (31 arXiv abstracts, openai/math family 384 + Sutherland ERH verification page, Quanta AlQuraishi interview, HN gravity-communication paper 2511.16710).
- Keepers: 5 cards (5 / 34 = 0.147, under the 0.15 cap).

## Keepers
| rank | title | source | score | why |
|---|---|---|---|---|
| 2885 | The extended Riemann hypothesis for Dedekind zeta functions | openai/math family 384 + math.mit.edu/~drew/erh | 9 | The 12-13 top near-miss, now independently verified: Stepanov/Bombieri point counting moved to primes with a tensor in place of a determinant. RH, GRH, Hecke and Artin as corollaries. Sutherland rebuilt 199,784 lines of Lean offline and replayed 2,008 modules through leanchecker, lean4lean, nanoda, con-leche, con-ron and paranoid Lean, and every check passed. He notes the checks do not settle whether the statements match the paper. |
| 2886 | The Moving Sofa Problem in Angled Hallways | 2612.17938 (Anunrojwong) | 8 | Moser's sofa solved for every corner angle: Gerver family below θ_c ≈ 136.672°, a convex teardrop that exits back first above it, and an exact two-shape tie at θ_c. Baek's concave-bound method extended. Fully in Lean 4. Corridor manoeuvres for large RTS units. |
| 2887 | Statistical mechanics for Scrabble predicts strategy, entropy and language | 2605.00813 v2 (Witteveen–Bauer) | 7 | A pairwise max-ent (Ising-style) model of letterless final boards reads out strategy, language and human vs Quackle. Entropy tracks play, not lexicon size. An interpretable end-state "style fingerprint" for game AI. |
| 2888 | A counterexample to Jacobson's conjecture | 2612.17947 (Fang–Bell) | 8 | ⋂ Jⁿ ≠ 0 in a two-sided noetherian algebra. Small's 1965 triangular trick made two-sided via idealizers in difference operators and the formal Borel transform. Discovered by Claude after ChatGPT notes, with a candid human-role statement. |
| 2889 | Every Convex Ternary Sextic Is a Sum of Squares | 2612.18636 (Mao–Wang) | 7 | Closes Hilbert's second minimal case (C₃,₆ ⊆ Σ₃,₆), after El Khadir's (4,4), using a degree-7 sphere map, a nine-point real fiber and Cayley–Bacharach. Convex sextics always have SDP-findable certificates. GPT-6 Astra credited. |

## Near misses (recorded in seen.json `curiosity_2026_12_15_near_keepers`)
- **2612.17942 Hilbert-space counterexample to the invariant subset problem**: every nonzero vector hypercyclic for both T and T*. The strongest unminted pick, held by the cap. Pairs with card 2148.
- 2612.18165 illumination number 4 for 3D constant-width bodies. 2612.17518 Euclid's circles need a dimensionality axiom for Book III. 2612.18104 M_g stably rational for g ≤ 10. 2612.18726 Chen–Lih–Wu and Meyer equitable-colouring conjectures. 2612.18549 a "law of birth" mirroring Gompertz. 2612.17484 robotic tug-of-war where timing decides transport (game-AI bridge). 2612.18063 Clifford QCA as many-body cat maps. 2612.17646 Kovács–Praeger abelian quotients.

## Notable rejects
- Quanta "A Protein-Folding Expert Would Like a Word With Mathematicians" (14 Dec): an interview and secondary source.
- HN "Unblockable Communication with Gravity" (2511.16710): a Nov 2025 experiment, a stunt more than a sparkle. Shortlisted, not kept.
- 2612.18737 (Schrödinger eigenstates from one deterministic trajectory), 2612.17888 ("modern-day alchemy"), 2612.17487/17489 (gen-ph CMB claims): unvetted big claims.
- HN items for other dayparts (**hand-off**): DeepSeek-V4.1-Flash-1214 weights, Gemini Agent, OpenAI Skydive, "Memory safe C and C++, checked at compile time", Blood and Pomar languages, Rails-formal (TLA+), "Deterministic BitTorrent infohashes for open-weight models", "AI Hulud" agent malware, Dropbear ECDSA timing leak, 2612.18587 (mesh → SDF loading) go to Frontier or Craft. "Photographic VR at 30 FPS on a 90 MHz Pentium in 1994" and "Inside Nokia's 60 KB GM soundbank" go to Archive or Craft.

## Errors / notes
- No poll failures and no auth problems. The decision-model screen hit its 100-call budget at 800 titles, so the remaining 144 were read by hand.
- Provenance: 2885 is authored only as "OpenAI" and was verified with Claude Code. 2886 credits Claude Opus 5.5, Claude Fable 5.2 and ChatGPT Astra 6.2. 2888 was discovered by Claude Fable 5.2 from ChatGPT-6 Astra notes. 2889 credits GPT-6 Astra (and Gemini 4 Neon for drafting). 2887 discloses no AI use.
- Cards grep-checked for `^## Links` (5/5) and `seeds/app` `pack-cards` run locally before push.

## Suggestions (human-gated, not applied)
- Register github.com/openai/math, Quanta RSS (www URL), HN Algolia **and math.mit.edu/~drew/** (Sutherland's verification pages, now the de facto audit trail for AI Lean proofs) in `radar/sources.yaml`. Add `math.MG` (keepers in four Curiosity runs now, incl. 2886) and `math.RA` / `math.OA` to Curiosity `extra_arxiv_categories`.
- Provenance fields (`ai_role`, `formalized`, `checked_by`) in the card schema. 2885's six-kernel replay and "statements vs paper" gap is the clearest case yet.
- `see` edges on existing cards (not applied): 2685 → 2885; 1863 → 2885; 2868 / 1964 ↔ 2885 (same tensor theory); 2148 ↔ a future invariant-subset card; 016 lockstep ↔ 2887 (end-state fingerprints).
- `lineages/ai-mathematical-reasoning.md`: the "AI-certified proofs" section is still overdue. Add 2885 (independent multi-kernel replay), 2886 (Lean), 2888 (AI-discovered counterexample) and 2889.
