---
title: "The Steiner ratio of the Euclidean plane"
authors:
  - "Ilia Bardamov"
year: 2026
venue: "arXiv preprint (math.MG), 13 Dec 2026"
arxiv: "2612.20640"
doi: null
source: "https://arxiv.org/abs/2612.20640"
version_reviewed: "v1 (13 Dec 2026), 12 pp.: abstract; Section 1 incl. Theorem 1.1, proof plan and use-of-AI statement; Section 2 (marked spanning-tree functional, Theorem 2.1, Lemma 2.2); opening of Section 3; Section 7 (Corollary 7.1 and the Lean formalization notes); references. Sections 4-6 skimmed only"
topics:
  - "steiner-tree"
  - "minimum-spanning-tree"
  - "gilbert-pollak-conjecture"
  - "discrete-geometry"
  - "lean-formalization"
  - "ai-mathematics"
seed_rank: 2904
seed_batch: "curiosity-2026-12-17"
reviewed: "2026-12-16"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "Steiner Minimal Trees"
    url: "https://doi.org/10.1137/0116001"
    year: 1968
    arxiv: null
    doi: "10.1137/0116001"
  - title: "A proof of the Gilbert-Pollak conjecture on the Steiner ratio"
    url: "https://doi.org/10.1007/BF01758755"
    year: 1992
    arxiv: null
    doi: "10.1007/BF01758755"
  - title: "The Steiner Ratio Gilbert–Pollak Conjecture Is Still Open"
    url: "https://doi.org/10.1007/s00453-011-9508-3"
    year: 2012
    arxiv: null
    doi: "10.1007/s00453-011-9508-3"
  - title: "The Steiner ratio for points on a triangular lattice"
    url: "https://doi.org/10.5784/24-2-66"
    year: 2008
    arxiv: null
    doi: "10.5784/24-2-66"
see:
  - "742-on-the-shortest-spanning-subtree-of-a-graph-and-the-travelin"
  - "2270-efficient-transport-networks-through-edge-pruning-by-relative-resistance"
  - "2852-the-sausage-conjecture-in-dimensions-five-and-higher"
---

# The Steiner ratio of the Euclidean plane

## One-sentence takeaway

The Gilbert–Pollak conjecture (1968) is proved: for any finite set of at least two points in the plane, the shortest network allowed to add junction points is at least √3/2 ≈ 0.866 times the length of the minimum spanning tree, with the equilateral triangle as the extreme case, and both the inequality and its sharpness are formalized in Lean 4.

## Why it's lovely

Three cities at the corners of an equilateral triangle: connecting them directly costs two sides, but meeting at the centre costs only √3. Gilbert and Pollak bet that this is the worst case anywhere in the plane, so adding Steiner points never saves more than about 13.4%. Du and Hwang published a proof in 1992, Ivanov and Tuzhilin pointed out a gap and declared the problem "still open" in 2012, and the best computer-assisted bounds before this paper were 0.8559 and 0.8564. So this is a famous problem with a famously contested history.

The proof is short and elegant. It turns the minimum spanning tree weight into an integral over a threshold, W(K) = ∫ (k_K(t) − 1) dt, where k_K(t) counts components when only edges of weight at most t are kept (Kruskal's view). It then proves a stronger inequality for "marked" points placed anywhere on the union H(P) of all minimum spanning trees, which lets a Steiner tree be cut where it crosses an MST edge. In a minimal counterexample, an edge count from below and a two-sided variation from above meet only when the points sit on a unit triangular lattice, where de Wet's 2008 lattice argument (redone here in barycentric coordinates) finishes it. The bridge (mine): road, wire and supply-network building in GRID COMMAND. An MST planner is provably within 2/√3 ≈ 1.155 of the true optimum in the plane, which is a clean guarantee to quote when choosing the cheap algorithm.

## Key ideas

- **Theorem 1.1.** S(P) ≥ (√3/2) M(P) for every finite P ⊂ ℝ² with |P| ≥ 2. The Steiner ratio of the plane is √3/2.
- **Theorem 2.1 (marked strengthening).** With marks X on H(P) and G_P(X) defined from spanning-tree weights before and after linking the marks to a new vertex, S(X) ≥ σ G_P(X). G_P is monotone, vanishes on singletons and is subadditive on overlapping sets (Lemma 2.2). Example: one vertex and the opposite midpoint of a unit triangle give G_P(X) = 1 and S(X) = σ, so the marked inequality is sharp even for two marks.
- **Extremal analysis.** In a minimal counterexample H(P) has at most 2|P| − 3 edges (Sections 3-4). With c distinct edge lengths, the two-sided variation gives at least 2|P| − 4 + c (Section 5). Equality forces a triangular lattice (Section 6).
- **Corollary 7.1.** The same bound holds for the one-dimensional Hausdorff measure of any connected set containing P.
- **Lean.** Two versions in the ancillary files. One (Lean 4.19.0) proves Theorem 2.1, the inequality of Theorem 1.1 and sharpness. One (Lean 4.36.0) proves the original statement of the ATLAS formulation without changing its definitions. Both use only propext, Classical.choice and Quot.sound.

## Caveats

- A single-author, 12-page preprint, not refereed. I read the introduction, Section 2, the start of Section 3 and Section 7, and skimmed the extremal argument.
- Use of AI, from the paper: "OpenAI's Codex found the proof after exploratory work with ChatGPT. Codex also formalized the proof in Lean and was used to draft and check the manuscript."
- Priority is crowded. The author reports finishing independently on 12 Dec 2026 and then learning of an ultrametric approach by Jialin He and a separate "Gilbert–Pollak Inequality" formal proof project, both on GitHub. Both reduce the problem to three sites. Corollary 7.1 is proved on paper only, not in Lean.

## Links

- arXiv: https://arxiv.org/abs/2612.20640
- PDF: https://arxiv.org/pdf/2612.20640
- Gilbert–Pollak 1968, DOI: https://doi.org/10.1137/0116001
- Du–Hwang 1992, DOI: https://doi.org/10.1007/BF01758755
- Ivanov–Tuzhilin 2012 clarification, DOI: https://doi.org/10.1007/s00453-011-9508-3
- de Wet 2008, triangular lattice, DOI: https://doi.org/10.5784/24-2-66
