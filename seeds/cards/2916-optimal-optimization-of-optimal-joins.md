---
title: "Optimal Optimization of Optimal Joins"
authors:
  - "Zheng Luo"
  - "Wim Van den Broeck"
  - "Sean Hoffmeister"
  - "Yisu Remy Wang"
year: 2026
venue: "arXiv preprint, cs.DB, v1 (16 Dec 2026); UCLA and University of Bergen"
arxiv: "2612.27524"
doi: null
source: "https://arxiv.org/abs/2612.27524"
version_reviewed: "arXiv v1 PDF read 2026-12-18: abstract, 1 (introduction), 2 (related work), 4 (O3 algorithm overview), 7–8 (ESP DuckDB implementation, TPC-H/JOB/SQLStorm and million-relation evaluation, Tables 2–3, Figures 9–10, and Section 8.4 EXPLAIN bottleneck analysis), and conclusion"
topics:
  - "relational-ecs-queries"
  - "ecs-data-oriented-simulation"
seed_rank: 2916
seed_batch: "frontier-2026-12-18"
reviewed: "2026-12-18"
pool: "language"
relevance_score: 8
lineage: worst-case-optimal-joins
cites:
  - title: "Free Join: Unifying Worst-Case Optimal and Traditional Joins"
    url: "https://arxiv.org/abs/2301.10841"
    year: 2023
    arxiv: "2301.10841"
    doi: null
see:
  - "1554-free-join-unifying-worst-case-optimal-and-traditional-joins"
  - "1553-adopting-worst-case-optimal-joins-in-relational-database-systems"
  - "1593-flowlog-re-thinking-datalog-for-fast-and-extensible"
  - "1559-run-time-performance-comparison-of-sparse-set-and-archetype-ecs"
---

# Optimal Optimization of Optimal Joins

## One-sentence takeaway

$O_3$ constructs an optimal join tree for any $\alpha$-acyclic query in linear time via radix-sorted maximum cardinality search, planning multi-million-relation queries in under one second and—as the Efficient Semi-join Planner (ESP) in DuckDB—speeding up end-to-end query optimization by 22× over RPT+ and 35× over stock DuckDB with no regression on small queries.

## Why it matters here

In `ano`'s columnar/relational ECS model and standing-rule triggers, multi-component and multi-entity queries look like acyclic relational joins over archetype tables, where join-tree planning overhead directly eats into compile or frame budgets as rules compose. Extending the UCLA Free Join line (1554), $O_3$ shows that planning instance-optimal semi-join trees does not need quadratic greedy search or exponential DP, and reveals a sharp systems lesson for any query planner: representing multi-way attribute joins as a linear-sized query hypergraph instead of a transitively closed clique graph removes the superlinear blowup in every downstream optimizer pass. The `ano`/Anoptic reading is this card's, not the paper's.

## Key ideas

- **Linear-time join tree construction ($O_3$).** For $\alpha$-acyclic queries, any join tree achieves instance-optimal asymptotic complexity, but practical speed favors placing smaller relations at the leaves and larger ones near the root so bottom-up semi-joins filter early. $O_3$ radix-sorts relations by size and runs a linear-time queue-based maximum cardinality search with amortized $O(1)$ watermark maintenance, matching the exact tree quality of quadratic LargestRoot+ (RPT+) in $O(|Q|)$ time.
- **Null-protected outer joins, deepening, and pruning (ESP).** Integrated into DuckDB v1.3.0 atop RPT+'s Bloom-filter semi-join executor, ESP handles real-world outer joins via protection-aware root selection, derives the bottom-up deep tree in log-linear time, and trims ineffective leaves with Leaf-Pruning.
- **Million-relation standalone scalability.** Within a 1-second planning budget (Table 2), standalone $O_3$ plans queries up to 10.1M relations on chains (777× ALinDP's 13K), 8.0M on cliques (1000× ALinDP's 8K), 8.0M on stars (2× ALinDP's 3.9M), and 2.8M on trees (2× ALinDP's 1.4M).
- **Hypergraph representation unlocks 22–35× end-to-end EXPLAIN speedup.** On TPC-H SF100 (21 acyclic queries), JOB (113 queries), and SQLStorm-DBA (10,351 acyclic queries), ESP matches RPT+ end-to-end runtime with no regression. On synthetic queries up to 1,000 relations, ESP optimizes 1,000 relations in 30.2 s versus 11.0 min for RPT+ (22×) and 17.6 min for stock DuckDB (35×)—crucially because ESP suspends DuckDB's transitive clique expansion and passes a linear-sized hypergraph to downstream passes.

## Caveats

- **Strictly $\alpha$-acyclic scope.** Cyclic queries (such as TPC-H q05) are excluded; handling cyclic queries still requires tree decompositions or generalized hypertree decompositions outside $O_3$.
- **Proxy cost model.** $O_3$ optimizes the larger-relation-near-root size heuristic rather than a calibrated semi-join selectivity cost model; the authors note there is still no focused cost-estimation literature for semi-joins.
- **Downstream passes still dominate end-to-end planning.** Once semi-join planning drops to milliseconds, simpler DuckDB passes (predicate pushdown and post-reduction join ordering) run in superlinear time and dominate total EXPLAIN latency at 1,000 relations.

## Links

- [arXiv abstract](https://arxiv.org/abs/2612.27524)
- [arXiv PDF](https://arxiv.org/pdf/2612.27524.pdf)
- [Code repository (ucla-repl/o3)](https://github.com/ucla-repl/o3)
