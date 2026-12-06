# Radar run — Curiosity — 2026-12-07

- Fired 2026-12-06 16:52 America/Toronto (23:52 Europe/Bucharest) for the 2026-12-07 00:00 slot. Odd date / 00:00 → Curiosity, per `radar/dayparts.yaml`. Previous log 12-05 curiosity (2805-2810); main at `f859e16` (2821 cards, max rank 2821, re-checked with `git pull`). Branch `radar/curiosity-2026-12-07`.
- Window: flexible. arXiv API `submittedDate` 3–7 Dec 2026 over ~57 categories (the curiosity extras math.CT/CO/DS, physics.class-ph, q-bio.*, cs.CG plus the 12-05 set), then a back-sweep 15 Nov–3 Dec over 24 core curiosity categories, since the fresh window was nearly exhausted by earlier runs (latest submission seen 3 Dec 18:51 EST). Web: Quanta RSS (5 items), Hacker News via Algolia (stories >40 points since 3 Dec, 197), and the openai/math release repo (commits since 25 Nov). Raw responses are in scratch (`/workspace/broadside-observer-scratch/c1207`), not committed.
- Reading depth: titles with a keyword filter, abstracts for 13 arXiv shortlist items, full PDF text for the sandpile paper's intro/theorem/proof opening, the Khovanov paper's abstract/§1, the Yamabe paper's abstract/introduction, the family README/CONTENTS entry and the Lean scope note.

## Funnel
- Polled: 896 unique arXiv ids in the fresh window plus 3,330 in the back-sweep (cross-lists merged within each pass; the two passes overlap), 197 HN stories, 5 Quanta items, 9+6 openai/math release folders.
- After dedupe against seen.json, cards and summaries: 7 fresh-window arXiv ids and 896 back-sweep ids (903 unique), plus the 6 new Dec-4 openai/math folders and ~25 web items.
- Cheap filter → 359 back-sweep titles and 4 fresh ones; strict shortlist: 15 (11 arXiv/preprint, 4 web).
- Keepers: 2 cards (2 / 15 = 0.133, under the 0.15 cap). Card 2822 covers two papers of the six-paper OpenAI family.

## Keepers
- 2822 The smooth four-dimensional Poincaré conjecture is false — OpenAI, six Dec-4 preprints (Khovanov-homology skein lasagna route; exact Yamabe invariant −8√2π route; Lean scope note). Score 8.
- 2823 Straight boundary segments in the limiting shapes of Abelian sandpiles — Kalinin (2611.38060). Axis points of the limit shape are flat, so no circle. Score 7.

## Near misses (recorded in seen.json `curiosity_2026_12_07_near_keepers`)
- 2611.31170 jellyfish vortex-ring feeding landscape; 2611.22337 Zaks–Perles–Wills 3D volume bound; 2611.35004 Terao counterexample over F_121; 2611.30245 knots to spherical graphs; 2611.28828 Turing metastability; 2611.24520 Molchan counterexample. Web: Zürich cryptogram blog, Tencent HyMath, Quanta fair-division counterexample.

## Notable rejects
- HN post-quantum wave (Cloudflare, OpenSSH, Mozilla, joint statement): Frontier/security. Qwen4, MiniMax-M4, Mistral Vibe, agent-memory posts: Frontier, already handled.
- Matrix-multiplication exponent 9/4 and the other Nov-24 openai/math manuscripts: already in seen.json.
- Bulk of math.AP/PR/CA technical theory, quant-ph, hep-th: no sparkle for this slot.

## Errors / notes
- No arXiv poll failures. hy.tencent.ai/research/hymath returned no readable text to a plain fetch, so it was not assessed. The arXiv listing in the fresh window ends 3 Dec, so most fresh-window ids were already in seen.json.
- Provenance caveat: the OpenAI family has no author list or arXiv number; authorship is "OpenAI".

## Suggestions (human-gated, not applied)
- Add `see` edges: 2415 (exotic spheres with positive curvature) ↔ 2822; 2269 (chip-firing) ↔ 2823 is applied on the new card only. Existing cards untouched.
- Register `openai/math` release repo (github.com/openai/math, CONTENTS.md and `lean/docs/`) as a source in `radar/sources.yaml` for Curiosity and Frontier, plus Quanta RSS and HN Algolia (carry-over). Register `math.CA`, `nlin.PS`, `cond-mat.soft` in Curiosity extra categories (carry-over).
- Provenance fields (`ai_role`, `formalized`, `checked_by`) remain unadopted; 2822 would use them.
