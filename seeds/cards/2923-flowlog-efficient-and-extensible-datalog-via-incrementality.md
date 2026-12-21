---
title: "FlowLog: Efficient and Extensible Datalog via Incrementality"
authors:
  - "Hangdong Zhao"
  - "Zhenghong Yu"
  - "Srinag Rao"
  - "Simon Frisk"
  - "Zhiwei Fan"
  - "Paraschos Koutris"
year: 2025
venue: "PVLDB 19(3), 2025; arXiv:2511.00865 [cs.DB]"
arxiv: "2511.00865"
doi: "10.14778/3778092.3778098"
source: "https://arxiv.org/abs/2511.00865"
version_reviewed: "arXiv:2511.00865v4 (17 Nov 2025), full PDF read"
topics:
  - "datalog"
  - "differential-dataflow"
  - "incremental-computation"
  - "relational-ir"
  - "production-rules"
  - "query-optimization"
seed_rank: 2923
seed_batch: "craft-2026-12-21"
reviewed: "2026-12-21"
pool: "languages"
relevance_score: 8
lineage: production-rules
cites:
  - title: "Differential Dataflow"
    url: "https://github.com/TimelyDataflow/differential-dataflow"
    year: 2013
    arxiv: null
    doi: null
  - title: "Soufflé: On Synthesis of Program Analyzers"
    url: "https://doi.org/10.1007/978-3-319-41540-6_23"
    year: 2016
    arxiv: null
    doi: "10.1007/978-3-319-41540-6_23"
  - title: "Differential Datalog (DDlog)"
    url: "https://github.com/vmware/differential-datalog"
    year: 2019
    arxiv: null
    doi: null
see:
  - "823-differential-dataflow"
  - "2559-souffle-on-synthesis-of-program-analyzers"
  - "2598-fixing-incremental-computation-derivatives-of-fixpoints-and-datalog"
  - "2521-distributed-datalog-at-scale-with-worst-case-optimal-joins"
---

# FlowLog: Efficient and Extensible Datalog via Incrementality

## One-sentence takeaway

FlowLog cleanly separates recursive control (semi-naïve fixpoint iteration) from per-rule logical plans via an explicit relational IR compiled onto Differential Dataflow, cutting DDlog's notorious memory bloat and beating Soufflé, DDlog, RecStep, DuckDB, and Umbra on 36 of 41 recursive benchmarks at 64 threads while supporting both batch and incremental Datalog without per-program Rust compilation.

## Why it matters here

For `ano`'s standing production rules and relational ECS queries—and any incremental rule/trigger substrate in Anoptic or GRID COMMAND—the central architectural dilemma is Soufflé-style compiled speed vs. Differential Dataflow's incrementality without DDlog's 100s+ compile times and order-of-magnitude memory blowup. FlowLog shows that inserting a thin per-rule relational IR between Datalog and DD operators unlocks SQL-style logical optimizations (logic fusion, subplan reuse, structural join ordering, sideways information passing) plus recursion-aware Boolean/algebraic specialization, yielding an interpreted engine that scales across 64 cores and stays incremental by construction.

## Key ideas

- **Per-rule relational IR boundary.** Instead of lowering Datalog directly into raw Differential Dataflow dataflows (DDlog) or wrapping a black-box SQL engine per iteration (RecStep), FlowLog represents each rule's body as an explicit relational IR separate from the semi-naïve recursive control loop. This keeps Datalog-specific multi-iteration optimizations at the logical layer while reusing off-the-shelf DD streaming operators at execution.
- **Logical-level memory reduction.** Because DDlog's main bottleneck is arrangement/trace memory overhead, FlowLog applies logic fusion (collapsing linear chains of maps/filters/projections before materialization) and subplan reuse across rules, slashing intermediate arrangements.
- **Robustness-first planning without static statistics.** Cost-based SQL optimizers break down under recursion where cardinalities are volatile. FlowLog pairs a structural join optimizer (avoiding worst-case blowup plans) with sideways information passing (SIP / semijoin prefiltering) to prune tuples early.
- **Boolean (algebraic) specialization.** Exploits set/Boolean semantics inside recursive strata to avoid maintaining redundant multiplicities and heavy general-purpose diffs when only existence/reachability matters.
- **Measured runtime and scaling.** On a 64-core AMD EPYC 7543 box (256 GB RAM) across 41 program–dataset pairs (graph analytics, DOOP's 136-rule Java analysis, Polonius, DDISASM, CSPA/CSDA), FlowLog is fastest on 21/41 cases at 4 threads and 36/41 cases at 64 threads—e.g. scaling 7.8× on CSPA (httpd) where compiled Soufflé scales only 1.3× (ending 3.5× slower than FlowLog), cutting Polonius from 215s to 41.4s, and avoiding Soufflé's 10–30s and DDlog's >100s per-program compilation times.

## Caveats

At low thread counts (4 threads) on short-iteration or single-join workloads, maintaining incremental arrangements still carries overhead: DuckDB/Umbra beat FlowLog on Reach (twitter, 12 iterations) via vectorized hash joins and faster CSV ingestion, and compiled Soufflé is 1.6× faster on CSPA (httpd) at 4 threads. Peak memory—though dramatically lower than DDlog (e.g., saving ~20 GB on DOOP)—remains 2–3× higher than Soufflé's lean compiled baseline. All evaluated benchmarks pre-hash string attributes to integers, and FlowLog currently lacks cost-aware cardinality estimation and elastic scale-out execution.

## Links

- arXiv abstract: https://arxiv.org/abs/2511.00865
- PDF: https://arxiv.org/pdf/2511.00865.pdf
- DOI (PVLDB): https://doi.org/10.14778/3778092.3778098
- Artifact repository: https://github.com/hdz284/FlowLog
