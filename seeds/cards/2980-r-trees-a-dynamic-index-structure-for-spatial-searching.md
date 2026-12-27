---
title: "R-Trees: A Dynamic Index Structure for Spatial Searching"
authors:
  - "Antonin Guttman"
year: 1984
venue: "ACM SIGMOD Record 14(2) (Proceedings of SIGMOD '84), pp. 47–57"
arxiv: null
doi: "10.1145/971697.602266"
source: "https://sigmodrecord.org/?smd_process_download=1&download_id=11684"
version_reviewed: "Published SIGMOD '84 / SIGMOD Record 14(2) scan (11 pages, pp. 47–57) from sigmodrecord.org, read in full: structure, search, insertion, deletion, node-splitting algorithms, performance tests, and conclusions"
topics:
  - "r-tree"
  - "spatial-index"
  - "bounding-boxes"
  - "databases"
  - "dynamic-index"
  - "range-search"
seed_rank: 2980
seed_batch: "archive-2026-12-28"
reviewed: "2026-12-28"
pool: "systems"
relevance_score: 9
lineage: spatial-indexes
cites:
  - title: "Organization and Maintenance of Large Ordered Indices"
    url: "https://doi.org/10.1007/BF00288683"
    year: 1972
    arxiv: null
    doi: "10.1007/BF00288683"
  - title: "Multidimensional Binary Search Trees Used for Associative Searching"
    url: "https://doi.org/10.1145/361002.361007"
    year: 1975
    arxiv: null
    doi: "10.1145/361002.361007"
see:
  - "764-organization-and-maintenance-of-large-ordered-indices"
---

# R-Trees: A Dynamic Index Structure for Spatial Searching

## One-sentence takeaway

An R-tree is a height-balanced, B-tree-like hierarchy of minimum bounding rectangles that dynamically indexes spatial objects with extent and answers overlap queries by descending only into overlapping subtrees.

## Why it matters here

Spatial queries over entities with extent are routine in Anoptic and GRID COMMAND: area selection, broad-phase collision, visibility, and map lookups. The R-tree is the canonical dynamic, page-oriented answer, and its insertion and split heuristics are the ancestor of much later bounding-volume work. For `ano`, it is a concrete design for indexing rectangular or volumetric columns. The Anoptic/`ano` bridge is mine.

## Key ideas

- **Balanced hierarchy of bounding rectangles.** Leaves store `(rectangle, tuple-id)` and internal nodes store `(covering rectangle, child)`. Every non-root node holds between `m` and `M` entries, all leaves are at the same level, and each rectangle is the smallest that contains what it covers.
- **Overlap search.** Search recurses into every child whose rectangle overlaps the query rectangle. Because sibling rectangles may overlap, several subtrees can be visited and good worst-case performance cannot be guaranteed.
- **Least-enlargement insertion.** `ChooseLeaf` descends into the child needing the least area enlargement (ties go to the smaller rectangle), and `AdjustTree` tightens covering rectangles and propagates splits upward.
- **Reinsertion on underflow.** Underfull nodes are removed and their entries reinserted at the same level. Guttman prefers this to B-tree-style merging because it reuses insertion and incrementally refines the tree's spatial structure. Moving an object is a delete followed by a reinsert.
- **Three split algorithms.** Splits aim to minimize total covering area. The quadratic algorithm seeds the two groups with the most wasteful pair and assigns the entry with the strongest preference next; the linear algorithm seeds with the pair of greatest normalized separation along any axis. In tests on RISC-II VLSI layout data, most combinations came within 10% of the best search performance, and Guttman concludes the linear split is as good as the costlier ones.

## Caveats

- **No worst-case guarantee.** Overlapping covering rectangles can force search into many branches; performance depends on the data and the update heuristics.
- **Small, dated evaluation.** The main test set is 1,057 two-dimensional VLSI rectangles on a VAX 11/780, with larger samples built by combining circuit cells.
- **Area-only heuristic.** The original algorithms optimize covering area alone; later R-tree variants revisit this choice.

## Links

- PDF (SIGMOD Record archive, as read): https://sigmodrecord.org/?smd_process_download=1&download_id=11684
- Landing page: https://sigmodrecord.org/1984/06/01/r-trees-a-dynamic-index-structure-for-spatial-searching/
- DOI (ACM SIGMOD Record): https://doi.org/10.1145/971697.602266
- DOI (SIGMOD '84 proceedings): https://doi.org/10.1145/602259.602266
