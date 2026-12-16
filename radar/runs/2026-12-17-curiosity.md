# Curiosity radar — 2026-12-17

- Batch: `curiosity-2026-12-17`
- Branch: `radar/curiosity-2026-12-17`
- Starting main: `b98178b` (2900 cards, max rank 2900, next rank 2901). Re-checked on `origin/main` after `git fetch` just before numbering: no movement. Open PRs #128, #93 and #47 add no cards in the 2901+ range.
- Daypart: Curiosity (odd date, 00:00 Europe/Bucharest slot on Thursday 17 Dec; fired 23:45 EET on Wednesday 16 Dec = 16:45 America/Toronto = 21:45 UTC). Previous logs: 12-15 curiosity (2885-2889), 12-15 craft (2890-2892), 12-16 archive (2893-2897), 12-16 frontier (2898-2900).
- Keep cap: ≤15% of strict shortlist (`keep_rate: 0.15`, hard cap), recency flexible.
- Window: everything announced since the 12-15 Curiosity pass, which covered the Mon 14 Dec announcement. That means the **Tue 15 and Wed 16 Dec** arXiv announcements across the Curiosity categories (Frontier 12-16 read only the cs side through its own lens), and web items since 2026-12-14 21:47 UTC. The Thu 17 Dec announcement (20:00 ET on 16 Dec) had not appeared when the run fired.
- cursor_before: arXiv "Mon, 14 Dec 2026"; web 2026-12-14 21:47 UTC. cursor_after: arXiv "Wed, 16 Dec 2026"; web 2026-12-16 21:45 UTC.

## Sources and status

- arXiv API (`export.arxiv.org`, `cat:X AND submittedDate:[202612120000 TO 202612170000]`), the same 77 categories as 12-13 and 12-15, including the Curiosity extras math.CT, math.CO, math.DS, physics.class-ph, the q-bio set and cs.CG: ok, **3,823 ids**, no failures or 429s (3 s pacing, 3 retries available, none used).
- arXiv `/list/<archive>/pastweek?show=2000` for math, physics, q-bio, nlin, cond-mat, astro-ph, gr-qc, quant-ph and cs.CG/DS/GR/FL/LO/GT/PL/DM: all 16 HTTP 200. The Tue 15 and Wed 16 Dec sections gave **3,404 ids** (math alone 1,225 + 617 entries incl. cross-lists). Union with the API: **4,685 ids**.
- Hacker News (Algolia `search_by_date`, stories >40 points since 2026-12-14 21:47 UTC): ok, **109 stories**. The first request returned HTTP 400 because `>` was not URL-encoded in `numericFilters`; it worked with `--data-urlencode`.
- Quanta RSS (www URL): ok, 5 items, 1 new in window ("These Asteroids Are Spinning So Fast…", 16 Dec, secondary journalism).
- openai/math: one new drop since the 12-15 pass, **commit of 15 Dec 07:37 UTC (December 14 edition, family 385: four preprints)**. The 12-15 Curiosity log's "no new commits" was correct at its fire time; this drop is what the 12-15 Craft run handed to Curiosity.
- Sutherland's pages (math.mit.edu/~drew/): `beal/` (last updated 2026-12-15 15:21 UTC), `alpoge-anon-claude/` (2026-12-16 16:08 UTC) and `alpoge-anon-claude/further/` (2026-12-16 15:38 UTC), all HTTP 200, plus the `AndrewVSutherland/alpoge-anon-claude` repository through `gh api`.
- github.com/kzoacn/math (reached through HN, 252 points): five discrete-log preprints, 13-16 Dec, via `gh api`.
- Not polled: OpenReview, ACL Anthology and Papers with Code (no Curiosity-relevant recency feed; Papers with Code now redirects to HF trending, per the 12-16 Frontier log). X: not polled.
- Auth: `gh` authenticated as anghel4d, no errors. No arXiv auth needed.
- Raw responses and working files are in scratch (`/workspace/broadside-observer-scratch/c1217`), not committed.

## Funnel

- Raw polled: **4,803** (4,685 arXiv ids from API ∪ listings + 109 HN stories + 5 Quanta items + 4 openai/math preprints). Sutherland's pages and kzoacn/math are follow-ups to HN items, not counted separately.
- Dedupe against seen.json (every key except other dayparts' `*_screened` lists), cards, INDEX, summaries and run logs (arXiv ids plus normalized titles): **36 arXiv ids dropped** as already carded, logged or screened by a Curiosity run. **4,649 arXiv ids** remain, of which **2,033** had been screened only by the 12-15 Craft or 12-16 Frontier runs through their own lenses and were re-admitted for a Curiosity read (the 12-16 Frontier precedent). Unique and new: **~4,763** (4,649 arXiv + 109 HN + 1 new Quanta item + 4 openai/math preprints).
- Cheap filter: a sparkle-keyword plus small-category screen kept 1,935 titles; dropping ML/systems categories without a strong maths/puzzle/history keyword left 1,432; dropping large physics and analysis categories without one left **798 titles, all read by hand**. All 109 HN titles were read by hand.
- Abstracts read: **48 arXiv** (arXiv API `id_list`), plus the four web items.
- Strict shortlist: **40** (37 arXiv + openai/math family 385 Beal + Sutherland's Alpöge–Anonymous–Claude verification + kzoacn/math ECDLP). Full text opened for all 5 keepers.
- Keepers: **5** (5/40 = **0.125**, under the 0.15 cap).

## Keepers

| rank | title | source | score | why |
|---|---|---|---|---|
| 2901 | Beal's conjecture and primes of order three | openai/math family 385 + math.mit.edu/~drew/beal | 9 | Beal (and so FLT) via a height bound on 3-full sums controlled by primes of exact order three. Two 4-full terms force M < 2^57, then a 64-bit search (425 hits, none coprime) closes it; two cubes go to ℤ[ζ₃]. Separate 176,218-line Lean proof; the statement matches Formal Conjectures. Sutherland's eight checks plus leanchecker and lean4lean replays all pass. |
| 2902 | Verification of the Alpöge–Anonymous–Claude Lean proofs | math.mit.edu/~drew/alpoge-anon-claude + readable-edition repo | 9 | The 12-09 "statements only, revisit" item. Proofs arrived 12 Dec as 14 obfuscated archives covering abc, Vojta, Szpiro, effective Mordell/Faltings, Bombieri–Lang, Zilber–Pink and 33 more: 15 projects, 14.6M lines. A readable edition, 448/448 checks, 50 replays, 12 statement-preserving edits so every independent checker gets through, and 60 extra theorems (Büchi, Erdős–Ulam) given standalone statements. |
| 2903 | Turing's Equations are Turing Universal | 2612.19500 (Cotler–Rubinfien) | 8 | One reaction-diffusion system with a fixed polynomial law simulates any Turing machine from homogeneous initial concentrations, robust to perturbation and stirring. Diffusion erases space instead of computing with it; self-repairing clocked registers in the spirit of von Neumann's self-reproduction. |
| 2904 | The Steiner ratio of the Euclidean plane | 2612.20640 (Bardamov) | 8 | Gilbert–Pollak (1968) proved, after Du–Hwang's gap. The Steiner tree is ≥ √3/2 of the MST via Kruskal's threshold integral, marked points on the MST union and a lattice-forcing variation. Lean 4 incl. the ATLAS statement. Codex found the proof. MST road/supply planning is within 2/√3 of optimal. |
| 2905 | The Three-Body Problem is Computationally Hard | 2612.22767 (Doron-Arad–Mossel) | 8 | PSPACE-hard to approximate a two-body distance at a fixed time, even within 2^(n^δ), for planar collision-free motion with three bodies. Gravitational deflections at selected "eclipses" evaluate quantified Boolean formulas. Developed with GPT-6.2 Astra and Lean-verified. |

## Near-keepers (recorded in seen.json `curiosity_2026_12_17_near_keepers`)

- **2612.19123 measurable chromatic number of ℝ³ ≥ 8** (m₁ ≤ 57/400 < 1/7, Lean-checked end to end). The strongest unminted pick, held by the cap.
- 2612.20755 Erdős 212 / Erdős–Ulam: no dense rational-distance set in the plane (also a further theorem in the 2902 source). 2612.21789 Erdős–Oler conjecture. 2612.25114 honeycomb conjecture for minimax spectral partitions. 2612.22466 Chvátal's toughness conjecture. 2612.25127 r(4,t) = Ω(t³/log²t), tight. 2612.20817 Doyle's circle-packing conjecture. 2612.19285 the 22 shrutis and the Sa–Pa mirror. 2612.22711 six unit squares cannot cover a square of side > 2. 2612.21349 Ulam-type sequences.
- **kzoacn/math ECDLP in L[1/2]** (Kaiyi Zhang, Tsinghua; 252 HN points). A conditional L_q[1/2, √12] algorithm plus a Lean-checked L_q[1/2, c] search, alongside binary-field DLP in Õ(n¹⁴). The README says the preprints await independent review and that the EC and binary-field papers are "primarily AI-generated". Not minted as an unvetted extraordinary claim; **hand-off to Frontier/security**.

## Other shortlisted, not kept

2612.20482 Skolem problem decidable (GPT-6.3 Astra core proof, "research draft"), 2612.22604 every ∞-topos is a sheaf ∞-topos (Rezk's question), 2612.21783 generic finiteness of planar central configurations, 2612.20879 Krattenthaler's Gog–Magog conjecture, 2612.20038 Kusner's conjecture false for p = 1 (Lean), 2612.22375 Ramsey R(k,k) ≤ 3.546^k computer-free, 2612.24914 Babai's two SRG conjectures, 2612.21217/2612.22515/2612.20276 Moore and Barratt conjectures disproved, 2612.20120 thirteen limit cycles (M(3) ≥ 13), 2612.21364 Krzyż conjecture (Lean), 2612.24925 polyomino inclusion undecidable, 2612.22225 positivity undecidable for polynomial maps (Lean), 2612.20054 almost-de-Bruijn word (Lean), 2612.19464 Boolean threshold functions on 11 inputs, 2612.23456 Sacks's embedding conjecture independent of ZFC (Lean), 2612.24261 subspace flatness, 2612.20914 maximal lotteries ↔ Caccetta–Häggkvist, 2612.22798 Apéry–Beukers and moonshine groups, 2612.19619 Thiovulum plumes, 2612.24220 SIR final size ≈ 1 − 1/R₀², 2612.24545 attraction-based collective motion.

## Notable rejects

- 2612.19539 Optimal 3×3 matrix multiplication over ℤ: the same first author's F₂ rank-23 result is already card 2294, and ℤ follows from it. A remint.
- 2612.22837 Virasoro conjecture "suggested by ChatGPT": a one-line abstract, unvetted. 2612.21475 "RH (theorem) bounds wormhole amplitudes": speculative. 2612.22846 end-of-the-world branes, 2612.22895 topology of prediction, 2612.21702 chess rating beyond Elo, 2612.19161 Collatz thermodynamics (91 pp.), 2612.23049 Archimedean kirigami, 2612.25013 oval billiards, 2612.22267 Cyphochilus beetle, 2612.20155 k-server for i.i.d. requests: read at abstract level and judged below the bar.
- Quanta spinning-asteroids story: secondary journalism, no primary paper linked.
- HN items for other dayparts (**hand-off**): "Dynamic Weird Machine Programming" (OpenAI), "Way faster lossless compression with LLMs" (Voyage), Gemini Titanium/Decision 2/Live Duplex, HarnessKG (2612.19018) → Frontier. "Volumetric clouds in WebGL 2", Kyber (Postgres live-query reactivity whitepaper), Fibmalloc, "Principles of Loop Engineering" → Craft. Open 486 → Archive/Craft. "Decoupling the Unix Dynamic Linker from the C Library" (2612.23815) was already a 12-16 Frontier craft pickup.

## Notes

- Mix: 3 maths (Beal, the Alpöge–Anonymous–Claude verification, Steiner ratio), 1 physics/computation (Turing universality of reaction-diffusion), 1 physics/complexity (three-body). 2903 and 2905 pair naturally (continuous dynamics as computers), and 2903 extends the universality thread of 2231 (Navier–Stokes) and 2261.
- Provenance: 2901 is authored only as "OpenAI"; its Lean proof differs from the paper's proof. 2902 is a verification record of an unexplained release (Alpöge, an unnamed collaborator, Claude). 2903 used ChatGPT as a checked research aid. 2904's proof was found by Codex after ChatGPT exploration. 2905 was developed with GPT-6.2 Astra (Lean too) and Claude Fable 5.2 (supplement). Every card repeats its AI statement in Caveats.
- Every number on the cards comes from the texts read, and each card's `version_reviewed` lists the sections read. DOIs were checked against Crossref. For 2905 the bibliography cites Graça–Zhong–Buescu 2009 (TAMS), and the card uses that DOI.
- `see` edges: 2901 → 2868, 2885, 2685. 2902 → 2685, 2760, 2868, 2885, 2901. 2903 → 521, 546, 2231, 2261. 2904 → 742, 2270, 2852. 2905 → 2853, 2903, 2231.
- seen.json: added `curiosity_2026_12_17_*` keys (batch, count, arxiv, titles, urls, near_keepers, shortlist, screened, funnel). `curiosity_2026_12_17_screened` holds all 4,649 post-dedupe arXiv ids plus 4 source notes. Top-level `arxiv`, `titles` and `urls` got the keepers. `curiosity_batch` = `curiosity-2026-12-17`, `curiosity_count` = 5; `updated` stays 2026-12-16 (fire date, as in earlier runs).
- LinkedIn repost queue not touched (paused). Topic, source and daypart registries: no edits. No existing card edited.

## Validation

- `grep -L '^## Links'` on the new cards: empty. All five cards have the five canonical sections and their frontmatter parses as YAML.
- Every `see` stem resolves to an existing card.
- `seeds/app` build (`npm run build`, which runs pack-cards): packed 2905 cards, 38 lineage docs and 3 canvases; tsc and vite build pass. Generated JSON left untracked.
- Links: arXiv abs and PDF for 2903-2905, the openai/math paper, folder, CONTENTS anchor and Lean doc, Sutherland's three pages and explorer, the readable-edition repo and EDITS.md, and alpo.ge's statements tarball all return HTTP 200. Springer, Wiley/LMS and Elsevier DOIs resolve (302/200). The AMS, Royal Society and SIAM DOIs return 403 at the publisher after the redirect (bot wall); all three were confirmed in Crossref.

## Suggestions (human-gated, not applied)

- **Source registry:** add math.mit.edu/~drew/ (now 4 verification pages, every one feeding a keeper), github.com/openai/math and HN Algolia (with the URL-encoding note) to `radar/sources.yaml`, as the 12-15 log also suggested. Consider a "community math releases" watch (kzoacn/math-style repos surfaced via HN) routed to Frontier/security when claims are cryptographic.
- **Curiosity categories:** add `math.MG` (keepers in five Curiosity runs now, incl. 2904), `cs.CC` (2905) and `nlin.CD` (2903) to `extra_arxiv_categories`; all three are already polled by habit but not registered.
- **Existing-card `see` links** (not applied): 2868 → 2901, 2902; 2685 and 2760 → 2902; 521, 546, 2231 → 2903; 742 → 2904; 2853 → 2905. `lineages/ai-mathematical-reasoning.md`: the "AI-certified proofs" section is still overdue; add 2901, 2902 and 2904 beside 2885.
