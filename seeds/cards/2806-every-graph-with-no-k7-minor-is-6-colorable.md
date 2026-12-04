---
title: "Every graph with no K7⁻ minor is 6-colorable (two independent proofs)"
authors:
  - "Ken-ichi Kawarabayashi"
  - "Alexandre Simon"
  - "Cavit Erginsoy"
year: 2026
venue: "arXiv preprints (math.CO): 2612.03262 and 2612.04223"
arxiv: "2612.03262"
doi: null
source: "https://arxiv.org/abs/2612.03262"
version_reviewed: "v1 of both (abstracts, introductions, AI statements)"
topics:
  - "hadwiger-conjecture"
  - "graph-minors"
  - "graph-colouring"
  - "extremal-density"
  - "lean-formalization"
  - "ai-assisted-math"
seed_rank: 2806
seed_batch: "curiosity-2026-12-05"
reviewed: "2026-12-04"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Every graph with no K7⁻ minor is 6-colorable (Kawarabayashi, Simon)"
    url: "https://arxiv.org/abs/2612.03262"
    year: 2026
    arxiv: "2612.03262"
    doi: null
  - title: "Every graph with no K7⁻ minor is six-colourable (Erginsoy)"
    url: "https://arxiv.org/abs/2612.04223"
    year: 2026
    arxiv: "2612.04223"
    doi: null
see: []
---

# Every graph with no K7⁻ minor is 6-colorable (two independent proofs)

## One-sentence takeaway

Two independent papers, posted a day apart, prove the Norin–Totschnig conjecture: a graph with no K7⁻ minor (K7 minus one edge) is 6-colourable. This is the strongest "K7 with edges deleted" case short of Hadwiger's conjecture for t = 7, which is still open.

## Why it's lovely

Hadwiger's conjecture says that no K_t minor implies (t − 1)-colourable. It holds up to t = 6 (Robertson–Seymour–Thomas). Both papers cite an OpenAI preprint from September 2026 that reports counterexamples for large t, which makes the small cases more interesting rather than less. Excluding a smaller graph than K7 is a stronger hypothesis, so the approach to t = 7 has been to delete edges and work upward. K7 minus two adjacent edges (Norin–Totschnig) and minus two independent edges (Dvořák–Norin–Rahman) were already done. K7⁻ is the last step before K7 itself. Two groups closing it within a day, by different density theorems, is the kind of convergence that makes a result feel solid. The exact extremal graphs are lovely too: K_{2,2,2,2} is the unique 5-connected exception at 4n − 8 edges, and the join of a triangle with a cycle attains 4n − 9. For Broadside this is pure delight. If there's a bridge, it is that minor-exclusion density bounds are what make planar-like map and graph algorithms tractable.

## Key ideas

- **Route.** A minimal non-6-colourable graph with no K7⁻ minor is 7-connected and has at least 4n − 2 edges (Dvořák–Norin–Rahman reduction). A density theorem showing that fewer edges already force K7⁻ then finishes the proof.
- **Kawarabayashi–Simon.** Every 5-connected graph with at least 4n − 8 edges has a K7⁻ minor, except K_{2,2,2,2}. The result extends to 4-bilight graphs, whose exceptions have exactly 4n − 8 edges and contain an induced K_{2,2,2,2}.
- **Erginsoy.** In 4-bilight graphs, 4n − 7 edges force K7⁻, and this is tight: there are 4n − 8 examples for every n ≥ 8. For 5-connected graphs the maximum without K7⁻ (excluding K_{2,2,2,2}) is 4n − 9, attained by the triangle-plus-cycle join. The proof uses a five-rooted density theorem plus an analysis of degree-5 vertices and 5-cuts.
- **Verification.** Erginsoy has a companion Lean 4 formalization with zero sorries and no custom axioms. It takes the cited external results as explicit parameters and uses native evaluation for three finite certificate checks.

## Caveats

Both are v1 preprints and neither has been refereed. Kawarabayashi–Simon used ChatGPT and Claude to explore and check arguments. Erginsoy used OpenAI and Gemini models and verified the proofs by hand. Hadwiger at t = 7 remains open, and any counterexample there must have independence number at least 3. I read the abstracts, introductions and AI statements, not the case analyses.

## Links

- Kawarabayashi–Simon abstract: https://arxiv.org/abs/2612.03262
- Kawarabayashi–Simon PDF: https://arxiv.org/pdf/2612.03262
- Erginsoy abstract: https://arxiv.org/abs/2612.04223
- Erginsoy PDF: https://arxiv.org/pdf/2612.04223
