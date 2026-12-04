# Radar run — Curiosity — 2026-12-05

- Fired 2026-12-04 23:51 Europe/Bucharest (16:51 America/Toronto, 21:51 UTC) for the 2026-12-05 00:00 slot. Odd date / 00:00 → Curiosity, per `radar/dayparts.yaml`. The runs log agrees: 12-03 curiosity 2783-2790, 12-03 craft 2791-2795, 12-04 archive 2796-2798, 12-04 frontier 2799-2804, and no 12-05 log existed. Starting main `6e4f89a` (2804 cards, max rank 2804; re-checked with `git fetch` before numbering, no movement). Branch `radar/curiosity-2026-12-05`.
- Window: arXiv API `submittedDate` 1–5 Dec 2026 over the same 60 categories as 12-03, all status ok over `https://export.arxiv.org` (no poll errors). Web: the Quanta RSS feed (1 new item, 4 Dec, snow insects) and Hacker News via Algolia (stories >30 points since 2026-12-02 17:00 EST, 113 stories, all new vs the 12-03 pool). Raw responses are kept in scratch (`/workspace/broadside-observer-scratch/c1205`), not committed.
- Reading depth: titles plus a keyword cheap filter over 1,138 fresh arXiv ids, full title read for the 344 that passed. API abstracts for a 32-id shortlist, and full PDFs for the keepers (abstract, introduction, theorem statements, verification and AI-use sections).

## Funnel
- Polled ~2,184 items: 2,070 unique arXiv ids (cross-lists merged), 1 new Quanta story, 113 HN stories.
- After dedupe against seen.json (all arxiv-like ids in every key), cards, and summaries: 1,138 arXiv ids + 114 web items.
- Cheap filter: 344 arXiv titles. Strict shortlist: 40 (32 arXiv abstracts read, the K7⁻ twin paper, and the Quanta/HN items).
- Keepers: 6 cards covering 7 papers (6/40 = 0.15, at the cap).

## Keepers
- 2805 Erdős's 1974 distance-product volume problem resolved — Goel (2612.02528). In d ≥ 3, the region where the product of the distances to n points is ≤ 1 has volume ≤ that of the unit ball, with equality iff the points coincide. Kills the Piranian "two-point counterexample" folklore (1976/2018/2026). Lean + comparator. Written "overwhelmingly by AI". Score 8.
- 2806 Every graph with no K7⁻ minor is 6-colorable — Kawarabayashi–Simon (2612.03262) and Erginsoy (2612.04223), independent, a day apart. Norin–Totschnig conjecture; the last edge-deleted step before Hadwiger t = 7. Erginsoy has a Lean companion. Score 8.
- 2807 Formalizing Leray–Hopf nonuniqueness for unforced Navier–Stokes — George, Yang, Song, Hou, Anandkumar (2612.04720). Hou–Wang–Yang's proof in Lean 4 with 117k+ kernel-checked certificates; three simplifications fall out. NS thread (relates to 2686). Score 8.
- 2808 Self-organized cell flows recorded in tooth enamel — Miller, Yu, O'Hara (2612.04589). Hunter–Schreger bands as an active-flow stripe instability, fitted to synchrotron data from a lion, snow leopard, wild dog and wolf. Procedural-material/lane-crowd bridge. Score 7.
- 2809 Recamán's sequence at high altitude — Chardine (2612.03291). Reduction to a ±1-walk game; limsup a(n)/n² ≤ 3/26 by hand, 1/14 by Lean search; o(n²) conjecture. Claude-assisted, about 1,200 lines of Lean. Score 7.
- 2810 A solution to the covariogram problem in R³ — Liu, Lu, Sun, Yang (2612.06120). Closes Matheron 1986: the covariogram determines convex bodies iff n ≤ 3. Phase retrieval / autocorrelation bridge for Anoptic. Score 7.

## Near misses (recorded in seen.json `curiosity_2026_12_05_near_keepers`)
- Inverse and strong Littlewood conjectures (2612.03970; single-author, extraordinary claim, held for vetting). Bounded gaps ≤ 176 (2612.03693; incremental after 186/182). No-three-in-line super-polylog excess (2612.02903). Rendezvous on the circle: COHATO not optimal, disproving Alpern (2612.02909; game-ai bridge). Ehrhart-equivalent ⇒ GL_d(Z)-equidecomposable (2612.05174). Amplituhedron is a ball (2612.04015). Borel Hedetniemi counterexample (2612.03444). Nielsen–Schreier implies choice (2612.02977). Optimal 6-D lattice packing-covering (2612.04192). R(n,n) ≤ 3.4451^n (2612.04894). Degenerate-graph Ramsey single-exponential (2612.04043). Ω(n^{7/5}) AKR bound (2612.06110). h(Q(ζ_512)^+) = 1 (2612.04342). Side-7 squares in rectangle tilings (2612.02855). Acute sets (2612.04183). Spielman–Teng for Rademacher (2612.05941). Köthe counterexample exposition (2612.04921).
- Web: Quanta snow insects (4 Dec), HN "Where does the Fourier transform come from?", HN "Fingerprinting chess players by their move timings" — secondary.

## Notable rejects
- RH/GRH follow-ups (2612.03144 "RH for humans", 2612.04205 Lean GRH normalizations, 2612.05457, 2612.05104): expositions or derivatives of the Alpöge/Claude result already followed (2760 thread). Saxl exposition (2612.02906): covered by card 2060. Goldbach Chen-constant tweaks (2612.04463, 2612.04863): incremental.
- HN post-quantum wave (Cloudflare, Tailscale, Mozilla, joint PQC statement, NSA advisory) and the "AI rediscovered an NSA-known ECC attack" post: Frontier/security, not Curiosity. **Hand-off to Frontier.**
- The bulk of math.AP/AG/NT technical theory, hep-th/gr-qc and quant-ph hardware: no sparkle for this slot.

## Errors / notes
- No poll failures. pdftotext dropped the letter "s" in several PDFs (font-encoding warning); the text was still readable for review.

## Suggestions (human-gated, not applied)
- Provenance field (carry-over, now 5 of 6 keepers): 2805 AI-written + Lean; 2806 ChatGPT/Claude/Astra/Gemini + Lean companion; 2807 Claude Code/ChatGPT + Lean; 2808 Claude Code; 2809 Claude + Lean. Add `ai_role`, `formalized` and `checked_by` to the card schema.
- Consider a `see` edge 2686 (forced NS blowup) → 2807 (unforced Leray–Hopf nonuniqueness), and 2789 (Gates of Hell discrepancy) → 2810 (covariogram/phase retrieval) for the proposed `lineages/discrepancy-and-sampling.md`. Not applied.
- Register `math.CA` and `nlin.PS` in Curiosity `extra_arxiv_categories` (2805 and 2808 came from them). Carry-over: cs.GT, math.MG, quant-ph, math.NT, math.DG; Quanta RSS and HN Algolia in `radar/sources.yaml`.
