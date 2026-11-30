# Radar run — Curiosity — 2026-12-01

- Fired 2026-11-30 23:54 Europe/Bucharest (16:54 America/Toronto, 21:54 UTC) for the 2026-12-01 00:00 slot. Odd date / 00:00 → Curiosity, per `radar/dayparts.yaml`. The runs log agrees: … 11-29 curiosity 2743-2748, 11-29 craft 2749-2751, 11-30 archive 2752-2755, 11-30 frontier 2756-2760, and no 12-01 log existed. Starting main `2dfa87f` (2760 cards, max rank 2760; re-checked with `git fetch` before numbering, no movement). Branch `radar/curiosity-2026-12-01`.
- Window: arXiv API `submittedDate` 25 Nov – 1 Dec 2026 over 59 categories, all status ok over `https://export.arxiv.org`. These are the 38 from the 11-27/11-29 runs, plus the 11-29 holiday widening (math.LO, GR, AT, AG, OC, CA, SP, RA, AC; cs.CC, SC; physics.soc-ph, ao-ph; cond-mat.stat-mech), plus math.FA, AP, DG, MP, quant-ph, gr-qc, physics.gen-ph and cs.GT. The returned submissions fall on 25–27 Nov, i.e. the post-Thanksgiving Monday 30 Nov announcement; the Tuesday listing was not out yet at fire time. Web: the Quanta RSS feed (1 new item, 30 Nov), Hacker News via Algolia (stories >30 points since 2026-11-28 17:00 EST, 123 stories), and hand-offs: Craft 11-29 (2611.28976) and Frontier 11-30 (Anthropic cryptanalysis story / MIT lattice panel, followed via Scott Aaronson's post). Raw responses are kept in scratch (`/workspace/broadside-observer-scratch/c1201`), not committed, as in recent runs.
- Reading depth: titles for all 1,036 fresh arXiv ids, API abstracts for the shortlist, and full PDFs for the 9 finalists (abstract, introduction, main theorem statements, proof sketches, AI-use statements and acknowledgments).

## Funnel
- Polled ~1,720 items: 1,591 unique arXiv ids (cross-lists merged), 5 Quanta stories, 123 HN stories, 1 Craft hand-off.
- After dedupe against seen.json, cards, summaries, run logs and earlier scratch raw pools: ~1,156 unique. That is 1,036 arXiv ids (555 already polled or seen), 1 new Quanta story (the other 4 were screened on 11-27/11-29), ~118 HN stories and 1 hand-off.
- Full title scan of all 1,036 arXiv titles and a by-eye pass over the HN titles.
- Strict shortlist 70: 65 arXiv abstracts read, plus 5 web items (Quanta Levin essay, "Sudoku's Hidden Rule", Wolk dwarf-planet candidate, the Anthropic lattice title leak via Aaronson, and stable matchings PPAD).
- Keepers: 8 (8/70 = 0.114, under the 0.15 cap).

## Keepers
- 2761 Capture of a diffusing lamb by three diffusing lions — Biroli (2611.35079). β₃ = 0.912878502087… in closed form, via a hidden L₁⁴+L₂⁴+L₃⁴ invariant that survives diffraction because the corners are 2π/3 (a cubic crystal field). The same number governs 3D Kreweras walks. Supplement drafted by Claude. Score 8.
- 2762 A family of integrals for π with the symmetry z ↦ 2/z, and μ(π) ≤ 6.0446 — Moor, Rieck (2611.37544). Improves 7.1032 (2020) and gives |π − a/b| > b^{−6.0455} for all b ≥ 2. Lean 4 modulo PNT. n = 1 recovers 355/113. Integrand found largely by an AI agent. Tension with card 1877 (OpenAI's claim μ(π) = 2) noted in Caveats. Score 8.
- 2763 More than 2^d neighbourly simplices in R^d — Grytczuk, Kisielewicz, Przesławski (2611.35194). 18 pairwise neighbourly 4-simplices, so S_d = 2^d fails for all d ≥ 4; 18 ≤ S₄ ≤ 24. Score 8.
- 2764 Explicit O(1) Tree Code — Dittmer, Ostrovsky (2611.35200). Claims the first explicit constant-rate, constant-distance, constant-alphabet tree code (Schulman's 1990s object), using reciprocal-sum check symbols over F_p. Score 8.
- 2765 Optimal single-track Gray codes of length 2p — Shi, Dai (2611.36149). Period 2^{2p} − 4 for every odd prime, which settles Schwartz–Etzion 1999, via an Euler circuit plus Fink's hypercube matchings. ChatGPT used for proofs. Score 7.
- 2766 Spectral zeta of metric graphs at any integer — Jorgenson, Karlsson, Smajlović (2611.37890). ζ_Γ(n) is a spanning-forest ratio, rational in the edge lengths. Recovers Euler's ζ(2n), contains matrix-tree, and gives the naphthalene Kirchhoff index. Score 7.
- 2767 A proof of the weak Meyniel's Conjecture — Erde (2611.36721). c(G) = O(n^{3/4} ln n) cops, the first n^{1−ε} bound in 40 years, via a cop chasing the robber "backwards in time". Strategy developed with ChatGPT and Claude. Score 8.
- 2768 Nature's simplest perfect strategy — Zambrini Cruzeiro, Cabello (2611.36617). No (3, m, 3, n) quantum correlation is perfect, so the magic square is the minimal bipartite pseudo-telepathy. GPT-6 Astra assisted. Score 7.

## Near misses (recorded in seen.json `curiosity_2026_12_01_near_keepers`)
- Bilu–Linial signing conjecture fails in every degree d ≥ 3, plus a (1+√2)√(d−1) bound (2611.37383; extends Xu's Sept 2026 cubic case). Five-cycle tensor asymptotic rank via CAT(0) (2611.36285; Strassen line, 2728/2731). Erdős ternary 2^n power saving (2611.35742). Hilbert numbers ≥ D^{2.221} (2611.37789). Kitaoka's conjecture (2611.37744). Beurling generalized-prime counterexample and Cramér incompatibility (2611.37453, 2611.36417). Optimal three-point Gaussian quantizer (2611.36858). Anderson–Kim positive recurrence (2611.36789). Kourovka 1.5 group algebras (2611.36189). List Total Colouring and Laborde–Payan–Xuong counterexamples (2611.37707, 2611.36316). Maximum overhang (2611.37113). Lamb-dipole collision (2611.35162). Forward/inverse cascade intermittency (2611.37306). Claude-designed minimal-absent-words GPU algorithm (2611.35294). Integral stable matchings PPAD-complete (2611.28976; Craft hand-off, more Frontier/Craft than Curiosity).
- Web: Joshua Wolk's "Claude and I found a dwarf planet candidate" (Rubin data plus 12-year archival precovery, ~590 km; a blog post filed with the MPC, no paper). Anthropic's leaked paper title, "Quasi-Polynomial Quantum Algorithms for Integral Lattices and Module Lattices of Small Rank Over Power-of-Two Cyclotomic Rings": the paper was **not public** as of 30 Nov 16:00 ET, and press and Aaronson are working from the title hash only. **Hand-off to the next Frontier/Curiosity: card it once the PDF is released.**

## Notable rejects
- "An Elementary Proof of Sendov's Conjecture" (2611.37234): an extraordinary claim in a single-author short note. Not carded without community vetting.
- Quanta "Does Behavior Emerge From Beyond the Physical World?" (Michael Levin's Platonic-space essay): philosophy of biology, no primary result.
- "Sudoku's Hidden Rule" (uniqueness and deadly patterns): a charming blog post, but known solving lore.
- Bulk of math.AP/AG/OC/FA/DG technical theory, gr-qc/astro-ph modelling, quant-ph hardware and QKD: technical or incremental, no sparkle for this slot.

## Errors / notes
- No poll failures. The HN Algolia request needed `-g`/URL-encoded `numericFilters`; the first attempt returned HTTP 400 and was retried successfully.

## Suggestions (human-gated, not applied)
- Provenance field (carry-over, stronger now): six of eight keepers carry AI statements (2761 Claude-drafted supplement; 2762 AI-agent integrand plus Lean; 2764 AI literature and error check; 2765 ChatGPT proofs; 2767 strategy from ChatGPT and Claude; 2768 GPT-6 Astra). Add `ai_role` and `checked_by` to the card schema.
- Card 1877 ("irrationality exponent of π is 2", openai/math) and 2762 (μ(π) ≤ 6.0446) now sit in tension. Consider a `see` edge 2762 → 1877 or a `contested`/`superseded_by` note on 1877, without editing either card in this run.
- Consider a `lineages/pursuit-evasion.md` (cops and robbers 2767, lamb and lions 2761) as a game-ai thread.
- Register the categories polled here in `radar/dayparts.yaml` Curiosity `extra_arxiv_categories`: math.NT, math.FA, math.DG, math.GT, quant-ph and cs.IT all yielded keepers or near misses this run. cs.IT is not in the Curiosity list and only appeared via cross-lists.
- Sources: add the Quanta RSS feed and HN Algolia to `radar/sources.yaml` (carry-over).
