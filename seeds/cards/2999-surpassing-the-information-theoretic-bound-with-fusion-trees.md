---
title: "Surpassing the Information Theoretic Bound with Fusion Trees"
authors:
  - "Michael L. Fredman"
  - "Dan E. Willard"
year: 1993
venue: "Journal of Computer and System Sciences 47(3), pp. 424–436"
arxiv: null
doi: "10.1016/0022-0000(93)90040-4"
source: "https://users.cs.utah.edu/~pandey/courses/cs6968/spring23/papers/fusiontree.pdf"
version_reviewed: "Published JCSS article scan (13 pages, pp. 424–436), read in full: model, overview, compressed-key (sketch) representation, constant-time node rank via word-level arithmetic, worked example, extensions"
topics:
  - "fusion-trees"
  - "word-ram"
  - "integer-sorting"
  - "predecessor-search"
  - "bit-parallelism"
  - "b-trees"
seed_rank: 2999
seed_batch: "archive-2026-12-30"
reviewed: "2026-12-30"
pool: "maths-foundations"
relevance_score: 7
lineage: algorithms-and-complexity
cites:
  - title: "Organization and Maintenance of Large Ordered Indices"
    url: "https://doi.org/10.1007/BF00288683"
    year: 1972
    arxiv: null
    doi: "10.1007/BF00288683"
  - title: "Design and Implementation of an Efficient Priority Queue"
    url: "https://doi.org/10.1007/BF01683268"
    year: 1977
    arxiv: null
    doi: "10.1007/BF01683268"
  - title: "Log-Logarithmic Worst-Case Range Queries Are Possible in Space Θ(N)"
    url: "https://doi.org/10.1016/0020-0190(83)90075-3"
    year: 1983
    arxiv: null
    doi: "10.1016/0020-0190(83)90075-3"
  - title: "Hash Functions for Priority Queues"
    url: "https://doi.org/10.1016/S0019-9958(84)80015-7"
    year: 1984
    arxiv: null
    doi: "10.1016/S0019-9958(84)80015-7"
  - title: "Dynamic Perfect Hashing: Upper and Lower Bounds"
    url: "https://doi.org/10.1109/SFCS.1988.21968"
    year: 1988
    arxiv: null
    doi: "10.1109/SFCS.1988.21968"
see:
  - "764-organization-and-maintenance-of-large-ordered-indices"
---

# Surpassing the Information Theoretic Bound with Fusion Trees

## One-sentence takeaway

On a word RAM with multiplication, a B-tree whose nodes pack small "compressed keys" into one machine word can pick the right child in constant time, giving O(log N / log log N) amortized dynamic search and O(N log N / log log N) linear-space sorting, below the comparison-sorting bound.

## Why it matters here

This is the paper that made "do many comparisons in one word" a serious algorithmic tool. The same trick sits behind SWAR and SIMD node search in modern B-trees and hash tables. For `ano`, an array/columnar language that wants bit-parallel primitives, and for Anoptic's index structures, the reusable pieces are the sketch construction (keep only the bits that tell keys apart) and the multiply-and-mask "parallel compare plus popcount by multiplication" pattern. The bridge to our code is mine; the paper presents itself as theory.

## Key ideas

- **Model.** Keys are `b`-bit integers in single words. The machine has unit-cost add, subtract, multiply (two-word product), compare and bitwise AND, and the structure uses `O(N)` words. The constants in the bounds do not depend on `b`.
- **B-tree with word-sized fan-out decisions.** Node degree `B` grows with `N`, and the child on a search path is found in constant time regardless of `B`, so search costs `o(log N)`.
- **Compressed keys (sketches).** For a node's key set `S`, recursively collect the most significant bit positions that split `S`. That gives at most `|S| − 1` distinguishing bits. Each key keeps only those bits, extracted with one multiplication by a constant and a mask.
- **Fusion.** The compressed keys are packed into one word `K_S` (hence "fusion"). Ranking a query's compressed key against all of them takes one multiply/OR, a subtraction, an AND on the field lead bits, and a multiplication that sums those bits. A lemma, an msb computation and an `O(B²)` lookup table then recover the true rank.
- **Amortizing updates.** Updating an internal node costs `B⁴`, so the B-tree's leaves are weight-balanced binary search trees of size about `B⁴`. That divides internal updates by `B⁴` and adds only `log B` to searches.
- **Extensions.** With randomization and integer division, or with more space, switching to van Emde Boas trees or dynamic y-fast tries for large `N` gives O(√log N) search and O(N√log N) sorting.

## Caveats

- **Theory only, by the authors' own statement.** They write that the constant factors make the algorithms impractical. Use the techniques, not the data structure as written.
- **Model assumptions.** The bounds depend on unit-cost multiplication with a double-word product and on word-level tricks such as msb computation. The main bounds are amortized; the authors say worst-case bounds follow from refining the structure.
- **Static parts.** The node's table and constants are rebuilt on update, which is why the `B⁴` leaf buckets are needed. Fusion nodes are not a drop-in replacement for cache-tuned B-tree nodes.

## Links

- PDF (JCSS article, course mirror, as read): https://users.cs.utah.edu/~pandey/courses/cs6968/spring23/papers/fusiontree.pdf
- DOI (Journal of Computer and System Sciences): https://doi.org/10.1016/0022-0000(93)90040-4
