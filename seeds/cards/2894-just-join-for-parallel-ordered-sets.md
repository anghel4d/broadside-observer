---
title: "Just Join for Parallel Ordered Sets"
authors:
  - "Guy E. Blelloch"
  - "Daniel Ferizovic"
  - "Yihan Sun"
year: 2016
venue: "Proceedings of the 28th ACM Symposium on Parallelism in Algorithms and Architectures (SPAA '16); extended version arXiv:1602.02120 (v4, November 2016, titled \"Parallel Ordered Sets Using Join\")"
arxiv: "1602.02120"
doi: "10.1145/2935764.2935768"
source: "https://arxiv.org/abs/1602.02120"
version_reviewed: "arXiv 1602.02120v4 (\"Parallel Ordered Sets Using Join\", 12 Nov 2016), read for the abstract, introduction and Figure 1 (union/intersect/difference/insert/delete/split/join2 written with only JOIN), related work, the per-scheme JOIN algorithms and rank definitions for AVL, red-black, weight-balanced trees and treaps, Theorems 1–4 (JOIN cost proportional to rank difference, SPLIT and JOIN2 logarithmic, main work/span theorem), the experiments summary and the reference list; the appendix proofs were skimmed. The SPAA proceedings version was not read"
topics:
  - "ordered-sets"
  - "balanced-binary-trees"
  - "persistent-data-structures"
  - "parallel-set-operations"
  - "join-based-algorithms"
  - "work-span-analysis"
  - "functional-data-structures"
seed_rank: 2894
seed_batch: "archive-2026-12-16"
reviewed: "2026-12-16"
pool: "systems"
relevance_score: 8
lineage: persistent-data-structures
cites:
  - title: "Efficient sets—a balancing act"
    url: "https://doi.org/10.1017/S0956796800000885"
    year: 1993
    arxiv: null
    doi: "10.1017/S0956796800000885"
  - title: "Implementing sets efficiently in a functional language (University of Southampton CSTR 92-10)"
    url: null
    year: 1992
    arxiv: null
    doi: null
  - title: "Fast set operations using treaps"
    url: "https://doi.org/10.1145/277651.277660"
    year: 1998
    arxiv: null
    doi: "10.1145/277651.277660"
  - title: "A Fast Merging Algorithm"
    url: "https://doi.org/10.1145/322123.322127"
    year: 1979
    arxiv: null
    doi: "10.1145/322123.322127"
  - title: "Self-adjusting binary search trees"
    url: "https://doi.org/10.1145/3828.3835"
    year: 1985
    arxiv: null
    doi: "10.1145/3828.3835"
  - title: "Randomized search trees"
    url: "https://doi.org/10.1007/BF01940876"
    year: 1996
    arxiv: null
    doi: "10.1007/BF01940876"
see:
  - "766-self-adjusting-binary-search-trees"
---

# Just Join for Parallel Ordered Sets

## One-sentence takeaway

Every ordered-set operation (insert, delete, split, union, intersection, difference) can be written once, generically, on top of a single balancing-scheme-specific primitive JOIN(L, k, R); if JOIN costs time proportional to the rank difference of its inputs and raises rank by at most one, then Adams' divide-and-conquer union/intersection/difference are work-optimal, O(m log(n/m + 1)), and highly parallel, O(log n log m) span, for AVL, red-black, weight-balanced trees and treaps alike, and the generic code reached about 45–46× speedup on 64 cores.

## Why it matters here

This is the cleanest recipe I know for a persistent, bulk-parallel ordered map, and it fits ano's functional/array style: write `split` and `join` once per tree, get the whole set algebra for free, and run unions of large sets as fork-join recursion. For GRID COMMAND it is a natural representation for things that are merged in bulk each tick (sets of visible cells, per-player unit sets keyed by id, sorted event batches merged into a timeline), and because the algorithms are purely functional the old version survives for replay or rollback. The 2877 card (same group) covers deterministic parallel algorithms; this one supplies an ordered container whose parallel bulk operations are deterministic by construction, since each operation returns the same tree regardless of schedule. The engine bridges are my reading, not the paper's.

## Key ideas

- **Everything from JOIN.** Figure 1: `split(T,k)` recurses down one path and rebuilds with JOIN; `insert` = split then join; `delete` = split then join2; `union(T1,T2)` exposes T2's root k2, splits T1 at k2, recursively unions the two sides in parallel and JOINs them back around k2; intersect and difference are the same skeleton with join2 when k2 is absent. Only JOIN knows about balance.
- **Per-scheme JOIN.** For AVL, red-black and weight-balanced trees, JOIN walks down the spine of the taller tree to a node of matching rank, attaches there, and rebalances on the way back up (rotations / recolouring); for treaps it compares priorities. Ranks are defined per scheme (for AVL, height − 1; for weight-balanced trees, ⌈log2 weight⌉ − 1; red-black and treaps get their own definitions).
- **The two conditions that make the proof generic.** (Theorem 1) JOIN does O(|r(TL) − r(TR)|) work, expected O(log t) for treaps, and the result's rank is between max(r(TL), r(TR)) and that plus one. From these, SPLIT is O(log |T|) and JOIN2 is O(r(TL) + r(TR)) (Theorems 2–3), and the main theorem gives O(m log(n/m + 1)) work and O(log n log m) span for union, intersection and difference on all four schemes.
- **Why this was open.** Adams' functional-set algorithms (used in Haskell's, MIT/GNU Scheme's and SML's set libraries) had been in use since 1992 with only loose informal bounds; bounding SPLIT/JOIN/JOIN2 individually by O(log n) is not enough, and the rank conditions are the missing invariant.
- **Experiments.** One generic C++ implementation (g++ 4.8 with Cilk Plus for nested parallelism) with only JOIN specialised per scheme: all four schemes and all three set functions performed similarly; more than 45× speedup on 64 cores; compared with STL red-black sets (sequential), MCSTL and parallel weight-balanced B-trees: not always as fast as WBB-trees on uniformly overlapping keys, but better than all baselines on skewed overlap (two Gaussians with different means).

## Caveats

These are fork-join bulk operations on immutable or exclusively owned trees, not a concurrent map: there is no story here for many threads doing point updates at once (that is the 2893 kind of problem). Node-per-key binary trees are pointer-heavy and cache-unfriendly compared with B-trees or sorted arrays; the paper's own comparison shows WBB-trees winning on uniform data. Persistence needs path copying and a reclamation strategy (GC or reference counting) that the paper does not discuss. Speedups were measured on a 64-core machine of the time; nothing here measures small sets or per-frame budgets. Later work from the same group packaged these ideas into a library; that follow-up was not read for this card.

## Links

- arXiv abstract (extended version, as read): https://arxiv.org/abs/1602.02120
- arXiv PDF: https://arxiv.org/pdf/1602.02120
- DOI (SPAA 2016): https://doi.org/10.1145/2935764.2935768
