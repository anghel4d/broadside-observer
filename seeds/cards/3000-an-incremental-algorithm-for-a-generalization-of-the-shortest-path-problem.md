---
title: "An Incremental Algorithm for a Generalization of the Shortest-Path Problem"
authors:
  - "G. Ramalingam"
  - "Thomas Reps"
year: 1996
venue: "Journal of Algorithms 21(2), pp. 267–305"
arxiv: null
doi: "10.1006/jagm.1996.0046"
source: "https://research.cs.wisc.edu/wpis/papers/jalg96.pdf"
version_reviewed: "Author-hosted Wisconsin manuscript (35-page PDF): abstract, introduction, Sections 2–3 (grammar problem, SWSF fixed points, IncrementalFP / DynamicSWSF-FP), the DynamicSSF-G outline, Section 5 variants (query-driven early stop, batch special case, zero-length and negative edges) and references read; detailed correctness proofs and appendix skimmed"
topics:
  - "incremental-computation"
  - "dynamic-shortest-paths"
  - "grammar-problem"
  - "fixed-points"
  - "replanning"
  - "hypergraphs"
seed_rank: 3000
seed_batch: "archive-2026-12-30"
reviewed: "2026-12-30"
pool: "game-ai"
relevance_score: 9
lineage: pathfinding
cites:
  - title: "A Note on Two Problems in Connexion with Graphs"
    url: "https://doi.org/10.1007/BF01386390"
    year: 1959
    arxiv: null
    doi: "10.1007/BF01386390"
  - title: "A Generalization of Dijkstra's Algorithm"
    url: "https://doi.org/10.1016/0020-0190(77)90002-3"
    year: 1977
    arxiv: null
    doi: "10.1016/0020-0190(77)90002-3"
  - title: "Fibonacci Heaps and Their Uses in Improved Network Optimization Algorithms"
    url: "https://doi.org/10.1145/28869.28874"
    year: 1987
    arxiv: null
    doi: "10.1145/28869.28874"
  - title: "Incremental Algorithms for Minimal Length Paths"
    url: "https://doi.org/10.1016/0196-6774(91)90036-X"
    year: 1991
    arxiv: null
    doi: "10.1016/0196-6774(91)90036-X"
see:
  - "310-a-note-on-two-problems-in-connexion-with-graphs-dijkstra"
  - "767-fibonacci-heaps-and-their-uses-in-improved-network-optimizat"
---

# An Incremental Algorithm for a Generalization of the Shortest-Path Problem

## One-sentence takeaway

DynamicSWSF-FP repairs a shortest-path (more generally, a Knuth grammar-problem) solution after any mix of edge insertions, deletions and length changes. It does this by keeping a heap of *inconsistent* vertices keyed by `min(d, rhs)` and costs O(‖δ‖ log ‖δ‖), where ‖δ‖ is the size of the change in the input and output.

## Why it matters here

GRID COMMAND units replan on maps that change all the time: buildings go up, bridges fall, traffic and costs shift. This is the incremental search that the library's D* Lite card (1137) descends from, and its vocabulary (`rhs`, over- and under-consistent vertices, `key = min(d, rhs)`) is the one LPA*/D* Lite use. Its strength is batching: one update pass absorbs many heterogeneous edits, merging and cancelling their effects, which fits a per-tick batch of map changes. It also casts the problem as keeping the fixed point of monotone equations up to date, so the same machinery applies to incremental dataflow-style recomputation in `ano`. The game and `ano` bridges are mine.

## Key ideas

- **Grammar problem as the general setting.** Knuth's grammar problem (the cheapest derivation from each nonterminal, with costs given by production functions) covers single-source shortest paths, optimal hyperpaths in directed hypergraphs, optimal code for expression trees and similar problems. The paper widens the class Dijkstra-style algorithms can solve to *weakly superior* and *strict weakly superior* functions (SWSF).
- **Consistency, not correctness.** For each vertex, `rhs(u)` is its equation's right-hand side under the current values. A vertex is consistent when `d[u] = rhs(u)`, over-consistent when `d[u] > rhs(u)`, and under-consistent when `d[u] < rhs(u)`. The algorithm only knows consistency, never true correctness.
- **IncrementalFP loop.** Repeatedly take the inconsistent vertex with the smallest `key = min(d, rhs)`. If it is over-consistent, set `d := rhs`. If it is under-consistent, set `d := ∞`, which leaves it consistent or over-consistent. Each vertex value changes at most twice, and values that were already right never change.
- **Bounded incremental cost.** The dynamic SSSP>0 algorithm runs in O(‖δ‖ log ‖δ‖) after an arbitrary batch of changes, where ‖δ‖ counts changed vertices plus incident edges. The grammar version is O(‖δ‖(log ‖δ‖ + M)), with `M` bounding the cost of a production function.
- **Batch and query-driven special cases.** Inserting all edges into an empty graph gives Dijkstra's (Knuth's) algorithm back. If only one value is wanted, updating can stop once the minimum heap key exceeds that value, leaving the heap non-empty between queries. The paper also adapts the method to graphs with a few negative edges by reweighting.

## Caveats

- **Edge-length assumptions.** The core result needs positive edge lengths, or strict SWSF functions. Zero-length edges are fine for some homogeneous change types if there are no zero-length cycles, and negative edges are handled only in restricted cases.
- **Adaptive bound, not a worst-case improvement.** ‖δ‖ can be as large as `|V| + |E|`. The authors argue this is a fair adaptive parameter, but a single change that alters many distances still costs about as much as recomputing.
- **No heuristic.** There is no goal-directed heuristic here; LPA* and D* Lite added that later. For game maps you will want those descendants rather than this algorithm as written.
- **Version read.** This card is based on the author-hosted manuscript; page numbers may differ from the journal typeset.

## Links

- PDF (author-hosted manuscript, as read): https://research.cs.wisc.edu/wpis/papers/jalg96.pdf
- DOI (Journal of Algorithms): https://doi.org/10.1006/jagm.1996.0046
- Repository record (UW–Madison MINDS, TR version): http://digital.library.wisc.edu/1793/59604
