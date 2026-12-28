---
title: "On the asymptotic enumeration of simple perfect squared rectangles"
authors:
  - "Xin Nie"
year: 2026
venue: "arXiv preprint (math.CO)"
arxiv: "2612.40591"
doi: null
source: "https://arxiv.org/abs/2612.40591"
version_reviewed: "arXiv v1 PDF (20 pages, 19 figures): introduction, Theorem 1.1 and proof outline"
topics:
  - "squared-rectangles"
  - "planar-maps"
  - "electrical-networks"
  - "asymptotic-enumeration"
  - "tilings"
seed_rank: 2986
seed_batch: "curiosity-2026-12-29"
reviewed: "2026-12-29"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "A Census of Planar Maps"
    url: "https://doi.org/10.4153/CJM-1963-029-x"
    year: 1963
    arxiv: null
    doi: "10.4153/CJM-1963-029-x"
---

# On the asymptotic enumeration of simple perfect squared rectangles

## One-sentence takeaway
The number of simple perfect squared rectangles with n squares is O(ρⁿ) for some ρ < 4, which disproves Tutte's 1963 conjecture that almost every rooted 3-connected planar map yields one.

## Why it's lovely
Squaring the square is one of recreational maths' most charming problems, and Dehn and Tutte's trick turns it into physics: each square is a unit resistor, each horizontal segment a node, and the tiling is the current flow in a planar electrical network. Here the old network view takes back Tutte's own guess. A small "imperfect patch" forces two equal currents, so two equal squares, whatever the boundary potentials. A density theorem then says almost every big map contains one. For Broadside it is a clean case of a layout or tiling problem solved by linear algebra on a planar graph, the same move as Tutte embeddings and harmonic mesh parameterization.

## Key ideas
- A squared rectangle maps to a rooted planar map (Dehn/Brooks–Smith–Stone–Tutte electrical network). If the rectangle is simple, the map is 3-connected.
- Tutte predicted p_n ~ c_{n+1}/2³ with c_n ~ (2/243√π)·n^{-5/2}·4ⁿ, the number of rooted 3-connected maps.
- Imperfect patch: a 3-connected disk map in which two directed edges carry equal current under every boundary potential, so any rectangle containing it has two equal squares.
- The Bender–Gao–Richmond submap density theorem implies that maps with few disjoint copies of a fixed patch are exponentially rare (ρ < 4), so perfect rectangles are too.

## Caveats
- An upper bound only. The true growth rate of p_n is still unknown, and no explicit ρ is claimed in the abstract.
- Computer counts stop at n = 26 (OEIS A002839), so small-n data cannot illustrate the asymptotic gap.
- New preprint, not yet refereed.

## Links
- arXiv abstract: https://arxiv.org/abs/2612.40591
- PDF: https://arxiv.org/pdf/2612.40591
- Tutte, A Census of Planar Maps (1963): https://doi.org/10.4153/CJM-1963-029-x
