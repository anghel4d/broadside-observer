---
title: "Kyber: an in-database reactivity engine for live queries in Postgres (whitepaper)"
authors:
  - "Colin McDonnell"
year: 2026
venue: "kybersql.com whitepaper, December 2026; open-source Postgres C extension github.com/reylosql/kyber (MIT)"
arxiv: null
doi: null
source: "https://kybersql.com/whitepaper"
version_reviewed: "whitepaper read in full as fetched 2026-12-17; repository metadata via GitHub API (created 2 Nov 2026, last push 17 Dec 2026, MIT)"
topics:
  - "incremental-view-maintenance"
  - "live-queries"
  - "read-set-tracking"
  - "predicate-indexing"
  - "priority-search-tree"
  - "production-systems"
  - "contemporary-db"
seed_rank: 2906
seed_batch: "craft-2026-12-17"
reviewed: "2026-12-17"
pool: "systems"
relevance_score: 7
lineage: incremental-view-maintenance
cites:
  - title: "DBSP: Automatic Incremental View Maintenance for Rich Query Languages"
    url: "https://arxiv.org/abs/2203.16684"
    year: 2023
    arxiv: "2203.16684"
    doi: "10.14778/3587136.3587137"
  - title: "Differential Dataflow"
    url: "https://www.cidrdb.org/cidr2013/Papers/CIDR13_Paper111.pdf"
    year: 2013
    arxiv: null
    doi: null
  - title: "Kyber design notes (docs/design.md)"
    url: "https://github.com/reylosql/kyber/blob/main/docs/design.md"
    year: 2026
    arxiv: null
    doi: null
see:
  - "1489-dbsp-automatic-incremental-view-maintenance-for-rich-query-languages"
  - "823-differential-dataflow"
---

# Kyber: an in-database reactivity engine for live queries in Postgres (whitepaper)

## One-sentence takeaway

Kyber turns any deterministic Postgres `SELECT` into a live query without a sidecar: while the query runs, an `ExecutorStart_hook` records the read set it actually used (index ranges with their predicates, the replica-identity keys it returned, the relations it depended on). Each decoded WAL commit is then matched against all registered read sets through a per-relation equality hash, a priority search tree over byte-ordered ranges and a row-key dictionary, and only the queries a commit could change are re-run. That is either a full re-run or a keyed delta probe through Postgres's own executor, and only row edits are shipped.

## Why it matters here

This is the many-pattern / many-object matching problem from production systems (Rete, card 042; TREAT, card 1004) solved for SQL, with an engineering paper trail. GRID COMMAND triggers and an ano rule layer face the same question every tick: which of N standing conditions could this change affect? Kyber's answer is worth copying almost literally. (1) Record what a condition actually read at run time, not what static analysis says it might read. (2) Index those read sets by predicate kind: hash for equalities, an interval structure for ranges, a key set for rows already returned. (3) Verify the candidates with the real operator. (4) Prefer a keyed delta probe to a full re-evaluation, and audit the delta path against full runs. The correctness argument is short and reusable: a commit can change a result only by changing what the first affected scan returns, and that requires a write into a recorded range or to a returned key. The mapping to triggers and rules is mine; the whitepaper is about Postgres.

## Key ideas

- **Runtime read sets.** Per scan node: the range and conditions, with values binary-encoded and paired with operator OID and collation; the returned row keys; and dependent relations, including views, partitions, composite types and catalog objects. RLS comparisons are recorded with the concrete value (`owner = (SELECT auth.uid())` becomes `owner = 'ada'`). A top-level `LIMIT` over an ordered index scan tightens the range to a watermark at the last returned row, so appends past the page never wake the query.
- **Commit matching by index, not scan.** Equalities on byte-exact types go into a hash table. Ranges, `BETWEEN` and LIMIT watermarks on types with an order-preserving big-endian encoding (sign bit flipped) go into a priority search tree, which answers stabbing queries in O(log N + k). `numeric`, `float`, `citext`, nondeterministic collations and similar fall back to a per-relation scan list. Ablation with 10,000 `owner = $1` text queries: 2.02 ms per write by linear scan versus 0.012 ms indexed (168×).
- **Delta path through the real executor.** Instead of evaluating changed tuples in C (an earlier prototype broke on joins, RLS, TOAST and collations), Kyber injects `WHERE pk = $changed_key` (or `= ANY($array)` for four or more keys) into the driving table's security quals and probes. Built-in aggregates with inverse transition functions are maintained in memory, including across 2–5 inner-joined tables via signed-bag deltas when one input changes per turn. For a 1,000-row list: 631 → 59 µs per write (10.7×).
- **Self-auditing.** Delta-path queries are re-run in full periodically (default 60 s) and during idle time (2% of worker time). Any mismatch repairs subscribers with a full run and bans that statement from the delta path until restart. Without a flush before probing, 115 of 125,303 states in their transfer oracle showed half a transaction, and that is why the flush exists.
- **Strict refusals.** Queries whose results can change without a commit (`now()`, `random()`, unlogged or foreign tables, `nextval()`, `pg_stat_*`, `TABLESAMPLE`) are rejected with a named reason rather than silently going stale.
- **Sharing and batching.** Identical (SQL, params, role, settings) subscriptions share one re-run. Queries differing only by parameters share a generic plan and execute as a family (capped at 256 queries, 5 ms or 4 MB): 5,000 RLS identities cost 90 ms versus 390 ms. Under write bursts, auto-batching waits up to 5 ms between passes, which roughly halves worker CPU. Quiet-load commit-to-event latency is 0.3–0.4 ms p50.

## Caveats

These are vendor-authored benchmarks from one worker on Postgres 18.6–18.7 (Apple M1 Max, plus an 8-vCPU VM for memory), median of 3 runs. There is no independent replication, and I did not run it. The `wal_level = logical` cost is real: up to 6.8× WAL bytes on narrow updates beside wide text columns. As a C background worker it shares Postgres's failure domain, so a segfault forces crash recovery unless the worker is offloaded to a standby. Delta-path eligibility has many carve-outs (OFFSET, `WITH TIES`, multi-input join changes in one turn, unscaled numeric MIN/MAX), and anything outside them falls back to full re-runs. The project is about six weeks old. The production-rule framing above is my analogy and not a claim the authors make.

## Links

- Whitepaper: https://kybersql.com/whitepaper
- Repository: https://github.com/reylosql/kyber
- Design notes and benchmarks: https://github.com/reylosql/kyber/blob/main/docs/design.md
- Benchmark script: https://github.com/reylosql/kyber/blob/main/kybersql/bench/whitepaper.ts
- HN discussion: https://news.ycombinator.com/item?id=50907117
