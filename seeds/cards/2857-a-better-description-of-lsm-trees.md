---
title: "A better description of lsm trees (deletes, MVCC and a clock-driven merge schedule, with Lean proofs)"
authors:
  - "Jamie Brandon"
year: 2026
venue: "scattered-thoughts.net blog, 6 Dec 2026 (companion Lean repo jamii/a-better-description-of-lsm-trees)"
arxiv: null
doi: null
source: "https://www.scattered-thoughts.net/writing/a-better-description-of-lsm-trees/"
version_reviewed: "web post and repo README, as fetched 2026-12-11"
topics:
  - "lsm-tree"
  - "compaction"
  - "write-amplification"
  - "space-amplification"
  - "tombstones"
  - "mvcc"
  - "lean-proofs"
seed_rank: 2857
seed_batch: "craft-2026-12-11"
reviewed: "2026-12-11"
pool: "systems"
relevance_score: 8
lineage: contemporary-databases
cites:
  - title: "The log-structured merge-tree (LSM-tree)"
    url: "https://doi.org/10.1007/s002360050048"
    year: 1996
    arxiv: null
    doi: "10.1007/s002360050048"
  - title: "a-better-description-of-lsm-trees (Lean implementations of four LSM merge policies with proofs of their asymptotics)"
    url: "https://github.com/jamii/a-better-description-of-lsm-trees"
    year: 2026
    arxiv: null
    doi: null
---

# A better description of lsm trees (deletes, MVCC and a clock-driven merge schedule, with Lean proofs)

## One-sentence takeaway

The textbook LSM merge rules ("merge a level when it holds more than 2^i keys", "merge when a level holds two runs", "keep a small merge result on its level") all look the same for insert-only sets, but once deletes (negative counts / tombstones) and MVCC history enter, each of them lets read amplification, space amplification or *lag* (how long a deleted key's bytes survive) grow without bound under very ordinary churn workloads; Brandon's fix is to drive merges from the operation counter — after operation N, for the largest i with 2^i | N, merge levels 0..i and place the result on the lowest level j that fits 2^j keys — which bounds read by O(log(n_last)²), write by O(log n), space by O(n_last) and lag by O(n_last), where n_last is the live size at the last full merge, and the companion repo proves these bounds (and tightness) in Lean.

## Why it matters here

Anything we build that keeps a sorted, append-mostly store with deletes — a secondary index or materialised view in a Broadside data service, an ano persistent collection, a replay/event log for GRID COMMAND with a retention window — hits exactly the "churn on a small live set" pattern that Brandon shows is the *worst case* for the naive policies: storage stays at the high-water mark after a spike, or a TTL reduction never frees space. The clock rule is a few lines of code, needs no per-level size bookkeeping beyond the result-placement test, and comes with machine-checked asymptotics, so it is a good default compaction policy to copy rather than re-derive. It also gives us vocabulary (n, n_max, n_total, n_last; read/write/space amplification plus lag) for reviewing any storage design. It extends card 820 (the original LSM-tree) with the delete/MVCC analysis that the 1996 paper does not cover.

## Key ideas

- **Four variables, not one.** With deletes, n (live rows), n_max (largest live size ever), n_total (operations so far) and n_last (live size at the last full merge) all diverge; bounds that look like O(log n) in the insert-only case are really functions of these.
- **Algorithm 0 (KeyCount: merge level i when it exceeds 2^i keys, drop empty results).** Read and space become n_max · 2^√(2 log(n_total/n_max)) and lag is unbounded: a bulk-insert/bulk-delete workload keeps old runs alive forever (`KeyCount.stuck_forever`).
- **Algorithm 1 (RunCount: merge when a level has two runs, push to the next level).** Read O(log n_total · log n_max), space O(n_max · (1 + log(n_total/n_max))), lag O(n_total): the common "constant insert + delete, at most n keys live" pattern (secondary index, TTL table) slowly degrades forever.
- **Algorithm 2 (KeepSmall: keep a merge result on level i if it fits 2^i keys).** Removes n_total from read/space (O(log(n_max)²), O(n_max)) but lag is unbounded again: shrink the table from 64 to 4 keys and the oldest array is never merged. Fixed-depth MVCC history makes it worse — changing *which* keys are updated is enough to strand old versions.
- **Algorithm 3 (Clock).** Merge on a schedule set by the operation counter (levels 0..i when 2^i divides N), then place the result by size. Every array, including the oldest, is merged at least once every ~2·n_last operations, so read O(log(n_last)²), write O(log n), space O(n_last), lag O(n_last); if n shrinks, n_last catches up within 2·n_max operations (`Clock.recovers`). With MVCC, n counts rows needed to represent the retained history and lag is measured from when a row leaves the history window.
- **Levels become optional.** The post re-describes Clock as a newest-to-oldest list of sorted arrays: when n_total passes a multiple of 2^i, merge the oldest array with ≤ 2^i keys together with all newer arrays; skipping merges for i ≤ K recovers level-0 tiering.
- **Proofs.** The repo has Lean files per policy (KeyCount, RunCount, KeepSmall, Clock, Mvcc, General) with upper-bound and tightness theorems for each cell of the read/write/space/lag table.

## Caveats

This is a blog post plus a Lean model, not a peer-reviewed paper or a production engine: the cost model counts keys touched with a binary search of every run (no Bloom filters, fence pointers, block caches or real I/O), and there are no wall-clock or device measurements. The post itself calls the companion Lean "lean slop", so treat the proofs as a sketch-quality artefact; the README says the proofs check with `lake build`, but I did not build them. The write bound is stated as an amortised window limit, and core Lean has no limits or square roots, so the formal statements are reformulations of the table entries. Extending the clock rule to general tiering and partial compaction is explicitly "not fully thought through yet". Whether Clock beats RocksDB-style leveled/universal compaction on real workloads is untested — that comparison is my question, not the author's claim.

## Links

- Post: https://www.scattered-thoughts.net/writing/a-better-description-of-lsm-trees/
- Lean proofs and results table: https://github.com/jamii/a-better-description-of-lsm-trees
- Original LSM-tree paper (DOI): https://doi.org/10.1007/s002360050048
