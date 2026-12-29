---
title: "OpenIVM: a SQL-to-SQL Compiler for Incremental Computations"
authors:
  - "Ilaria Battiston"
  - "Kriti Kathuria"
  - "Peter Boncz"
year: 2024
venue: "SIGMOD 2024 demo / arXiv:cs.DB"
arxiv: "2404.16486"
doi: null
source: "https://arxiv.org/abs/2404.16486"
version_reviewed: "arXiv v1 abstract"
topics:
  - "production-rules-triggers"
  - "relational-ecs-queries"
seed_rank: 2992
seed_batch: "craft-2026-12-29"
reviewed: "2026-12-29"
pool: "systems"
relevance_score: 8
lineage: contemporary-databases
cites: []
see: []
---

# OpenIVM: a SQL-to-SQL Compiler for Incremental Computations

## One-sentence takeaway
OpenIVM compiles materialized-view definitions into plain SQL that propagates deltas, following DBSP principles and using DuckDB's parser and optimizer. It runs incremental view maintenance inside an existing engine, as a DuckDB extension or across systems from PostgreSQL to DuckDB, instead of in a separate engine like DBToaster.

## Why it matters here
GRID COMMAND triggers and relational-ECS queries are standing views over a changing world, and recomputing them every tick is the naive baseline. OpenIVM shows the cheap path: express the view once, compile it to delta rules in the host query language, and let the existing engine run them. That is the same move a Rete-style trigger compiler for ano or the RTS rules layer would make.

## Key ideas
- An SQL-to-SQL compiler. The view definition goes in, and SQL that applies insert, update and delete deltas to the materialized table comes out.
- Builds on DBSP's incremental semantics, with no separate IVM runtime and no duplicated query engine.
- Reuses DuckDB as a library to parse, transform and optimize the maintenance logic.
- Two demos: a DuckDB IVM extension, and cross-system HTAP where PostgreSQL takes base-table updates and DuckDB hosts the views.

## Caveats
- A demo paper. Only the abstract was read, so the supported view classes and any performance numbers were not checked.
- Delta SQL running through a general optimizer will be slower than a hand-specialized in-memory trigger network at game-tick scale.
- It is 2024 work. Check the GitHub project's current state before borrowing code.

## Links
- arXiv: https://arxiv.org/abs/2404.16486
- PDF: https://arxiv.org/pdf/2404.16486
