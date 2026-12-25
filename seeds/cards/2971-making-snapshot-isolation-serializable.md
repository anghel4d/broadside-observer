---
title: "Making Snapshot Isolation Serializable"
authors:
  - "Alan Fekete"
  - "Dimitrios Liarokapis"
  - "Elizabeth O'Neil"
  - "Patrick O'Neil"
  - "Dennis Shasha"
year: 2005
venue: "ACM Transactions on Database Systems 30(2), pp. 492–528"
arxiv: null
doi: "10.1145/1071610.1071615"
source: "https://www.cse.iitb.ac.in/infolab/Data/Courses/CS632/2009/Papers/p492-fekete.pdf"
version_reviewed: "Published ACM TODS Vol. 30 No. 2 (June 2005) PDF (37 pages, pp. 492–528), read: abstract, introduction, serialization-graph theory under SI and dangerous-structure theorem, TPC-C static dependency graph analysis (Section 4), and program-modification remedies"
topics:
  - "snapshot-isolation"
  - "serializability"
  - "mvcc"
  - "concurrency-control"
  - "write-skew"
  - "databases"
seed_rank: 2971
seed_batch: "archive-2026-12-26"
reviewed: "2026-12-26"
pool: "systems"
relevance_score: 8
lineage: concurrency-control
cites:
  - title: "A Critique of ANSI SQL Isolation Levels"
    url: "https://doi.org/10.1145/223784.223785"
    year: 1995
    arxiv: null
    doi: "10.1145/223784.223785"
see:
  - "850-serializable-snapshot-isolation-in-postgresql"
  - "870-clock-si-snapshot-isolation-for-partitioned-data-stores-usin"
---

# Making Snapshot Isolation Serializable

## One-sentence takeaway

Every non-serializable execution under Snapshot Isolation contains a "dangerous structure" of two consecutive vulnerable read-write antidependency edges (`T1 -rw-> T2 -rw-> T3`) in the serialization graph, enabling both static proof that workloads like TPC-C are serializable under SI and targeted fixes for those that are not.

## Why it matters here

Snapshot Isolation is the workhorse concurrency model for MVCC databases, versioned world-state stores, and optimistic game/simulation state transitions, because readers never block writers. This 2005 TODS landmark gives the exact graph-theoretic characterization of when SI breaks serializability—directly enabling both static audit of transaction mixes and the runtime Serializable Snapshot Isolation (SSI) algorithm later built into PostgreSQL (850). The Broadside systems bridge is mine.

## Key ideas

- **Dangerous structure characterization.** Using Adya's multiversion serialization graph (DSG) with `ww`, `wr`, and `rw` (antidependency) edges, the authors prove that every cycle in an SI execution must contain at least two consecutive *vulnerable* `rw` edges `T1 -rw-> T2 -rw-> T3` where `T1` and `T2` are concurrent and `T2` and `T3` are concurrent (with `T3` committing first).
- **Static Dependency Graph (SDG) analysis.** Lifting conflicts to the level of application transaction programs produces a static graph whose vertices are transaction types and whose edges are possible dependencies. If the SDG contains no cycle with a pivot vertex having both an incoming and outgoing vulnerable `rw` edge, then *every* possible execution of that application under SI is guaranteed serializable.
- **Proof that TPC-C is serializable under SI.** Modeling all five TPC-C transaction types—and splitting the Delivery transaction into two sub-cases (`DLVY1`, `DLVY2`) to sharpen conflict tracking—the authors show that `SDG(TPC-C)` has no dangerous structure, explaining why TPC-C never exhibits write-skew anomalies under SI.
- **Application-level remedies without switching isolation levels.** When a dangerous structure exists, serializability can be restored under unmodified SI engines by converting a vulnerable `rw` conflict into a `ww` conflict (which SI's First-Committer-Wins rule already forbids concurrently)—either via a dummy update (`UPDATE` to the read row) or by materializing the conflict into a dedicated lock/conflict row.

## Caveats

- **Conservative static analysis.** Because the SDG over-approximates runtime conflicts, it can flag false-positive dangerous structures when complex predicate conditions or row-level disjointness prevent two transactions from actually conflicting at runtime (Section 4.4 notes multi-row updates and skew read-writes as subtle cases).
- **Manual program modeling.** Constructing an accurate SDG requires knowing all transaction programs in the workload (including predicate reads and future ad-hoc queries); adding a new transaction type can introduce a dangerous structure.
- **Pre-runtime SSI.** This paper provides static verification and application-level rewrites; automatic engine-level detection and abort of dangerous structures arrived later with Cahill et al. and PostgreSQL SSI (850).

## Links

- Course archive PDF (ACM TODS 2005 published copy, as read): https://www.cse.iitb.ac.in/infolab/Data/Courses/CS632/2009/Papers/p492-fekete.pdf
- DOI (ACM Transactions on Database Systems): https://doi.org/10.1145/1071610.1071615
