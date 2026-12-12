---
title: "Any 12 points can be covered by disjoint unit disks"
authors:
  - "Pierre Perrault"
year: 2026
venue: "arXiv preprint (math.MG)"
arxiv: "2612.16399"
doi: null
source: "https://arxiv.org/abs/2612.16399"
version_reviewed: "v1, 10 Dec 2026 (full 12-page text: introduction, set-up, loss identity, averaging, Sections 6-9 estimates with Tables 1-6, concluding remarks, provenance, references)"
topics:
  - "discrete-geometry"
  - "covering-problems"
  - "hexagonal-lattice"
  - "probabilistic-method"
  - "averaging-arguments"
  - "lean-formalization"
  - "ai-assisted-proof"
seed_rank: 2870
seed_batch: "curiosity-2026-12-13"
reviewed: "2026-12-12"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "Any 12 points can be covered by disjoint unit disks"
    url: "https://arxiv.org/abs/2612.16399"
    year: 2026
    arxiv: "2612.16399"
    doi: null
  - title: "On exact covering with unit disks"
    url: "https://arxiv.org/abs/2401.15821"
    year: 2025
    arxiv: "2401.15821"
    doi: "10.1016/j.comgeo.2025.102193"
  - title: "Puzzled: Figures on a plane"
    url: "https://doi.org/10.1145/1787234.1787260"
    year: 2010
    arxiv: null
    doi: "10.1145/1787234.1787260"
  - title: "Covering the triangular lattice with non-overlapping unit disks"
    url: "https://arxiv.org/abs/2611.13535"
    year: 2026
    arxiv: "2611.13535"
    doi: null
see: []
---

# Any 12 points can be covered by disjoint unit disks

## One-sentence takeaway

Given any twelve points in the plane, some rotated and translated copy of the honeycomb packing of unit disks covers all of them. That raises the known value of σ₂ (the largest n such that every n-point set is coverable by non-overlapping unit disks) from 11 (whose proof is in the 2012 Aloupis–Hearn–Iwasawa–Uehara paper) to 12. The smallest known uncoverable set has 44 points.

## Why it's lovely

It starts as Naoki Inaba's 2008 puzzle with a one-line probabilistic solution. Drop the hexagonal packing at a uniformly random offset. Each point is covered with probability π/√12 ≈ 0.9069 > 9/10, so ten points are all covered with positive probability. Peter Winkler popularised it and guessed that 11 or 12 should work. A 2012 attempt at 12 had a wrong numerical inequality. This paper does it properly by turning the question inside out. Each point's **hole** (the offsets that miss it) has area 2√3 − π ≈ 0.3225 in a torus of area 2√3 ≈ 3.464. Twelve holes total about 3.870, so if they cover the torus they must overlap by at least 0.406. The proof shows that, *averaged over rotations*, twelve holes can't overlap that much. A loss identity, a radial majorant, an X-ray estimate and a corner-area bound feed a four-point lemma, and Turán's theorem for twelve vertices closes it.

For GRID COMMAND, hex grids are the natural RTS board. The "randomise the grid offset and rotation, then argue in expectation" trick is a real tool for placing a hex lattice of build or vision slots so that a given set of points of interest all land inside cells. A cheap version is to sample a few rotations and offsets and pick the best. That application is my framing.

## Key ideas

- **Theorem 1.1.** For Λ = {2m + n(1 + i√3)}, any p₁,…,p₁₂ ∈ ℂ have an angle α and a vector c with every p_k within distance 1 of c + e^{iα}Λ.
- **Holes and cells.** If no rigid motion covers the points, then for every angle the 12 holes cover the torus. Farthest-point cells sit inside the holes, and a loss identity gives Σ L_k = 12·c₁₂ with c₁₂ = (2√3 − π) − √3/6 ≈ 0.0338.
- **Averaging over rotation.** Integrating over α replaces pairwise "shortfall" and "excess" functions by circular averages that depend only on distances. Three inequalities on them (with windows near distance 2 and below 0.25) plus Turán's theorem give the contradiction.
- **Margins are thin.** The tightest certified estimates have 1.0%, 1.1% and 2.8% slack. For 13 points the per-pair budget drops to about 18.8 × 10⁻⁴, while the far-field bound tends to 30.18 × 10⁻⁴, so the method stops at twelve.
- **Formal check.** The paper says the certified numerical tables and measure-theoretic identities are machine-checked in Lean 4 / mathlib (repository p2perrault/cover12points).

## Caveats

This is a 12-page single-author v1 preprint, unrefereed, and the core is a stack of certified numerical inequalities, so the Lean development is what carries the weight. I did not build or audit it. The provenance line says both the Lean formalisation and the paper text "were produced with the assistance of Claude (Anthropic)". Only 11 → 12 is new here; the gap to 44 stays wide. The RTS bridge is mine. The 2611.13535 triangular-lattice paper cited in the references was a Curiosity near-keeper on 2026-11-23.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.16399
- PDF: https://arxiv.org/pdf/2612.16399
- Lean formalisation (named in the paper): https://github.com/p2perrault/cover12points
- Chun–Kipp–Roch, On exact covering with unit disks (Comput. Geom. 2025), DOI: https://doi.org/10.1016/j.comgeo.2025.102193
- Winkler, "Puzzled: Figures on a plane" (CACM 2010), DOI: https://doi.org/10.1145/1787234.1787260
