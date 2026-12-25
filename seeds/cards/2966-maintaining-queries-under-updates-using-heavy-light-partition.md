---
title: "Maintaining Queries under Updates Using Heavy-Light Partitioning of the Input Relations"
authors:
  - "Mahmoud Abo-Khamis"
  - "Eden Chmielewski"
  - "Andrei Draghici"
  - "Ahmet Kara"
  - "Dan Olteanu"
year: 2026
venue: "arXiv:cs.DB"
arxiv: "2605.08397"
doi: null
source: "https://arxiv.org/abs/2605.08397"
topics:
  - "relational-ecs-queries"
  - "production-rules-triggers"
  - "array-programming-apl-bqn-q"
seed_rank: 2966
seed_batch: "craft-2026-12-25"
reviewed: "2026-12-25"
pool: "systems"
relevance_score: 8
lineage: incremental-view-maintenance
cites: []
see: []
---

# Maintaining Queries under Updates Using Heavy-Light Partitioning of the Input Relations

## One-sentence takeaway

Combining delta queries, trees of materialized views, and heavy-light partitioning of input relations generalizes worst-case-optimal incremental view maintenance with constant-delay enumeration to arbitrary join queries, parameterized by a single optimizable "maintenance width."

## Why it matters here

`ano` combines columnar ECS tables with standing rules and relational triggers that must react incrementally as entities spawn, move, and die. Rather than hand-crafting custom maintenance plans for each trigger pattern (like triangle or 2-hop queries), this framework derives an optimal heavy-light split and view tree for any join query while guaranteeing constant-delay result enumeration.

## Key ideas

- Addresses dynamic incremental view maintenance (IVM) under single-tuple inserts and deletes with constant-delay enumeration of query outputs after every update.
- Unifies three mechanisms—delta queries, trees of materialized views, and heavy-light partitioning of input relations by degree—into one general algorithm covering arbitrary join queries instead of hand-tuned special cases.
- Introduces "maintenance width," a query complexity measure parameterized by the heavy-light degree threshold that directly bounds update time.
- Provides a method to compute the heavy-light threshold that minimizes maintenance width for a given join query, matching or improving the best known update times from prior specialized algorithms.

## Caveats

- Theoretical database-theory formulation focused on asymptotic update complexity and constant-delay enumeration; constant factors, cache layout, and batched-tick updates (typical of a 60 Hz ECS) are not addressed in the abstract.
- Heavy-light re-partitioning under shifting degree distributions requires amortized rebalancing in a live engine.
- Reviewed from the arXiv abstract only; concrete view-tree construction rules and empirical benchmarks (if any) were not checked in the PDF.

## Links

- arXiv: [2605.08397](https://arxiv.org/abs/2605.08397)
- PDF: https://arxiv.org/pdf/2605.08397
