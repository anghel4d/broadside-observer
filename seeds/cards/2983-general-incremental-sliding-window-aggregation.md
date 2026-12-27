---
title: "General Incremental Sliding-Window Aggregation"
authors:
  - "Kanat Tangwongsan"
  - "Martin Hirzel"
  - "Scott Schneider"
  - "Kun-Lung Wu"
year: 2015
venue: "Proceedings of the VLDB Endowment 8(7), pp. 702–713"
arxiv: null
doi: "10.14778/2752939.2752940"
source: "https://vldb.org/pvldb/vol8/p702-tangwongsan.pdf"
version_reviewed: "Published PVLDB 8(7) PDF (12 pages, pp. 702–713), read in full: query semantics, lift/combine/lower interface, FlatFAT, Reactive Aggregator, evaluation, and related work"
topics:
  - "sliding-window"
  - "incremental-computation"
  - "aggregation"
  - "stream-processing"
  - "monoids"
  - "flat-arrays"
seed_rank: 2983
seed_batch: "archive-2026-12-28"
reviewed: "2026-12-28"
pool: "systems"
relevance_score: 8
lineage: incremental-computation
cites:
  - title: "Resource Sharing in Continuous Sliding-Window Aggregates"
    url: "https://doi.org/10.1016/B978-012088469-8.50032-2"
    year: 2004
    arxiv: null
    doi: "10.1016/B978-012088469-8.50032-2"
  - title: "An Experimental Analysis of Self-Adjusting Computation"
    url: "https://doi.org/10.1145/1596527.1596530"
    year: 2009
    arxiv: null
    doi: "10.1145/1596527.1596530"
  - title: "The CQL Continuous Query Language: Semantic Foundations and Query Execution"
    url: "https://doi.org/10.1007/s00778-004-0147-z"
    year: 2006
    arxiv: null
    doi: "10.1007/s00778-004-0147-z"
  - title: "Finger Trees: A Simple General-purpose Data Structure"
    url: "https://doi.org/10.1017/S0956796805005769"
    year: 2006
    arxiv: null
    doi: "10.1017/S0956796805005769"
see:
  - "1441-finger-trees-a-simple-general-purpose-data-structure"
  - "823-differential-dataflow"
  - "042-rete-a-fast-algorithm-for-the-many-pattern-many-object-patte"
  - "1464-incremental-computation-via-function-caching"
---

# General Incremental Sliding-Window Aggregation

## One-sentence takeaway

Reactive Aggregator maintains sliding-window aggregates in a pointerless, array-backed binary tree of partial results, needing only an associative combine and updating `m` changes on an `n`-element window in `O(m + m log(n/m))` time.

## Why it matters here

Rolling statistics, recent-event windows, and standing aggregates over ECS or telemetry streams come up in both `ano` queries and Anoptic runtime monitoring. This paper gives a small, cache-friendly recipe: describe an aggregate as a monoid-like lift/combine/lower triple and let a flat array tree do the incremental work. It is a specialized, lower-overhead cousin of general incremental computation (823, 1464). The `ano` bridge is mine.

## Key ideas

- **Lift, combine, lower.** An aggregation is three functions over input, partial-aggregate, and output types. Only `combine` must be associative; invertibility and commutativity are not required, so Min, Max, ArgMax, and string concatenation work directly.
- **FlatFAT.** A complete binary tree stores lifted values in its leaves and `left ⊕ right` in each internal node, laid out in one heap-ordered array of `2n − 1` entries. Updates propagate bottom-up level by level, touching only affected ancestors.
- **Prefix and suffix queries.** Any prefix or suffix aggregate combines at most `log2 n` nodes. When the circular buffer wraps around, the window aggregate is `suffix(front) ⊕ prefix(back)`, which preserves order for non-commutative operations.
- **Variable and non-FIFO windows.** Evicted slots hold a neutral marker. The structure compacts or doubles when full and halves below one-quarter occupancy, for amortized constant cost per arrival or eviction.
- **Measured behavior.** As a drop-in replacement for IBM InfoSphere Streams' Aggregate operator, with code generation to remove dynamic dispatch, it broke even at window sizes of 10 to 370 and reached 10× speedup between 700 and 5,810 elements.

## Caveats

- **Not for every aggregate.** It never breaks even for Count, which is constant time anyway, or Collect, whose output is as large as the window. On small windows of 1 to 100 elements, most operations were at most 10% slower than recomputation.
- **Latency spikes.** Resizing is amortized, so an occasional firing pays linear cost; fixing a large capacity avoids this.
- **Memory and associativity.** The tree holds about twice as many partial aggregates as window elements, and the complexity bounds assume constant-time lift, combine, and lower with an associative combine.

## Links

- PDF (PVLDB, as read): https://vldb.org/pvldb/vol8/p702-tangwongsan.pdf
- DOI (Proceedings of the VLDB Endowment): https://doi.org/10.14778/2752939.2752940
