# Radar run — Curiosity — 2026-12-03

- Fired 2026-12-02 23:47 Europe/Bucharest (16:47 America/Toronto, 21:47 UTC) for the 2026-12-03 00:00 slot. Odd date / 00:00 → Curiosity, per `radar/dayparts.yaml`. The runs log agrees: 12-01 curiosity 2761-2768, 12-01 craft 2769-2773, 12-02 archive 2774-2776, 12-02 frontier 2777-2782, and no 12-03 log existed. Starting main `ca1e50b` (2782 cards, max rank 2782; re-checked with `git fetch` before numbering, no movement). Branch `radar/curiosity-2026-12-03`.
- Window: arXiv API `submittedDate` 27 Nov – 3 Dec 2026 over the same 60 categories as 12-01 (the 38-category core plus the 11-29/12-01 widening), all status ok over `https://export.arxiv.org`. Web: the Quanta RSS feed (1 new item, 2 Dec, EFX), Hacker News via Algolia (stories >30 points since 2026-11-30 17:00 EST, 127 stories), and the Curiosity 12-01 hand-off (Anthropic lattice paper, now public on GitHub). EFX arXiv id found by web search from the Quanta story. Raw responses are kept in scratch (`/workspace/broadside-observer-scratch/c1203`), not committed.
- Reading depth: full title read for 905 fresh arXiv ids (math.CO/NT/GT/MG/DS/PR/LO/GR/CT/HO/CA/RA/AC/AT, cs theory, nlin, q-bio, soft/stat-mech, class-/bio-/hist-/soc-ph, plus keyword hits elsewhere). The other 1,137 ids (mostly math.AP/AG/DG/FA/OC, quant-ph, gr-qc, hep-th, astro-ph, optics) passed only a keyword cheap filter (conjecture/counterexample/exact/optimal/puzzle/…). API abstracts for the 60-id shortlist; full PDFs for the 8 keepers (abstract, introduction, theorem statements, proof plans, AI-use and formalization statements; the full 4-page Davies paper).

## Funnel
- Polled ~3,047 items: 2,914 unique arXiv ids (cross-lists merged), 5 Quanta items, 127 HN stories, 1 hand-off.
- After dedupe against seen.json (arxiv + all `*_screened`), cards, summaries, run logs and earlier scratch pools: ~2,170 unique. That is 2,042 arXiv ids, 1 new Quanta story, 126 HN stories and 1 hand-off (EFX arXiv 2604.18216 v4 was unseen).
- Strict shortlist 64: 60 arXiv abstracts read, plus the lattice paper, EFX (2604.18216), Amber Eye and LRB "Unnatural Maths".
- Keepers: 8 (8/64 = 0.125, under the 0.15 cap).

## Keepers
- 2783 Galactic quasi-polynomial quantum algorithms for integral and module lattices — Anthropic (GitHub `anthropics/formal-math/lattices`, paper 1 of 4). Recognises rotations of Z^m, samples dual Gaussians at width O(√m), and solves Module-LWE and approximate SVP over power-of-two cyclotomics for polylog rank, all in quasi-polynomial quantum time. Lean formalization checked by Comparator. Galactic per CIRG. Hand-off from 12-01. Score 9.
- 2784 EFX Need Not Exist — Akrami, Mackenzie, Mayorov, Mehlhorn, Srinivas, Suzuki, Weidenbach (2604.18216 v4). A symmetric 3-agent, 8-good weighted-coverage counterexample, first found by SAT; 7 goods always admit EFX. Quanta, 2 Dec. Score 8.
- 2785 The random k-SAT threshold is at most the survey propagation prediction — Achlioptas, Vorobyev (2611.40512). r_k ≤ r_1RSB(k) for all k ≥ 3, and r_3 ≤ 4.26678429403. Score 8.
- 2786 The limit shape of uniform alternating sign matrices — Bufetov, Obukhov (2612.02173). Law of large numbers for square ice with domain-wall boundary, explicit via a Fredholm determinant or Painlevé VI. Complete Lean formalization. ChatGPT used at all stages. Score 8.
- 2787 A quartic lower bound for the Hilbert number — Lundberg (2612.01169). m⁴ nested limit cycles in degree ≤ 12m, so liminf H(n)/n⁴ ≥ 12⁻⁴. Disproves Lloyd's O(n³) conjecture. GPT-6/6.2 assisted. Supersedes the 12-01 near miss 2611.37789. Score 8.
- 2788 Colouring Euclidean spaces — Davies (2612.00608). χ(R^d) ≤ 41 d log d (3√3/2)^d by a one-page probabilistic proof. Initial proof by ChatGPT 6.1 Sol. Hoffman (Zenodo) has priority on the base. Score 7.
- 2789 The planar Gates of Hell problem via recursive matrix sparsification — Maga (2612.02393). Any planar measure has star discrepancy ≤ (½⌈log₂ n⌉+1)/n with n equal-weight points, via an O(n²) doubly-stochastic-to-permutation rounding. The answer is false for d ≥ 3 (Ullrich/Wengiel). GPT-6.2 proof, Lean-formalized. Sampling bridge for Anoptic. Score 8.
- 2790 Below 3/4: the critical connectivity of Kuramoto networks is at most 0.717 — O'Keeffe (2611.40684, plus companion 2612.02130 on global sync). μ_c ∈ [0.6929, 0.717] for both static and dynamical versions. Exact-arithmetic certificates, multi-model AI agents. Score 7.

## Near misses (recorded in seen.json `curiosity_2026_12_03_near_keepers`)
- Six-cell minimal counterexample to Wall's D(2) (2612.00660; predecessor card 2176). Zariski cancellation fails in char 0 in all dims ≥ 4 (2611.38340). Resolvent degree ≤ n − √n (2612.01424). Constructible non-shellable 3-sphere (2611.39748). Burnside B(m, n) infinite for odd n ≥ 491, Lean (2611.40101). L₃(8) as a Galois group over Q (2612.00708). Tetrahedron lattice covering density 125/63 (2611.40050). Hexagon conjecture of Karabash–Soifer (2612.01010). Kneser–Poulsen for d+5 balls (2611.41086). Saari's conjecture for four equal masses (2612.01111). Golden ratio and spacings of multiples mod p (2611.40197; a sampling bridge, held for cap). Thrackles ≤ 16 vertices with Lean-checked LRAT (2612.01414). Manickam–Miklós–Singhi (2611.41040). Graham rearrangement in finite groups (2612.02209). Nikodym sets over F_q (2612.02415). Möbius-band domino bijection (2611.38502). Fearnley's exposition of OpenAI's L∞ contraction (2612.02217; relates to 2729). Explicit linear tree codes (2612.00857; follow-up to 2764). Alpöge RH recombination audit (2612.00887; relates to 2760, a Frontier hand-off).
- Web: Amber Eye, an AlphaZero-style Slay the Spire engine (90/100 A20H Ironclad wins, 13.8M self-play games on one desktop; blog). **Hand-off to Craft/game-ai.** Ben Green's "Unnatural Maths" (LRB essay on AI proofs and RH; secondary).

## Notable rejects
- Nagata's conjecture exposition (2612.02169): already covered by card 1899. Simplified NS forced-blowup proof (2611.41379): the OpenAI NS result is already in the library.
- Claimed proofs of RH/GRH for number fields and Dirichlet L-functions (2612.01091, 2612.00545, 2611.38136) and "G+ method and Černý" (2611.41266): extraordinary claims without vetting.
- DeepMind "Finding faster quantum algorithms with agents and formal verification": screened in Frontier 11-24. NSA, Cloudflare, OpenSSH and WireGuard PQC items, plus the Anthropic-lattice commentary on HN: secondary to 2783.
- The bulk of math.AP/CA/AG/DG/OC technical theory, gr-qc/hep-th/astro-ph modelling, and quant-ph hardware: no sparkle for this slot.

## Errors / notes
- No poll failures. The first Quanta request (`api.quantamagazine.org/feed/`) returned a 301 and was retried at `www.quantamagazine.org/feed/`. The first HN Algolia request returned HTTP 400 (unencoded `>`) and was retried URL-encoded.
- Kassabov–Strogatz–Townsend DOI verified via Crossref (the publisher page returns 403 to curl).

## Suggestions (human-gated, not applied)
- Provenance field (carry-over, now 7 of 8 keepers): 2783 Claude-discovered, AI-formalized; 2784 GPT/Opus-simplified counterexample; 2786 ChatGPT at all stages; 2787 GPT-6/6.2; 2788 initial proof by ChatGPT 6.1 Sol; 2789 GPT-6.2 proof plus Lean; 2790 multi-vendor agents. Add `ai_role`, `formalized` (lean/none) and `checked_by` to the card schema.
- Register `cs.GT` and `math.MG` in Curiosity `extra_arxiv_categories` (EFX and four metric-geometry near misses came from them). `quant-ph`, `math.NT` and `math.DG` are carry-over suggestions.
- Sources: add the Quanta RSS (`https://www.quantamagazine.org/feed/`, note the 301 from api.) and HN Algolia to `radar/sources.yaml` (carry-over). Also add the `anthropics/formal-math` and `openai/math` GitHub repos as watch sources for AI-math releases.
- Consider `lineages/discrepancy-and-sampling.md` (2789 Gates of Hell, the 2611.40197 near miss, future QMC/blue-noise cards), a graphics-sampling thread for Anoptic.
- Consider a `see` edge from card 1999 (H(n) finite) → 2787 (H(n) ≥ n⁴/12⁴), and from 2176 → the six-cell D(2) near miss if it is ever carded, without editing either card in this run.
