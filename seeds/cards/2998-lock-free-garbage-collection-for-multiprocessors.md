---
title: "Lock-Free Garbage Collection for Multiprocessors"
authors:
  - "Maurice P. Herlihy"
  - "J. Eliot B. Moss"
year: 1992
venue: "IEEE Transactions on Parallel and Distributed Systems 3(3), pp. 304–311"
arxiv: null
doi: "10.1109/71.139204"
source: "https://bitsavers.org/pdf/dec/tech_reports/CRL-90-9.pdf"
version_reviewed: "DEC Cambridge Research Lab technical report CRL 90/9, 'Non-Blocking Garbage Collection for Multiprocessors' (revision dated September 27, 1993; 10-page PDF), read in full: model, versioned objects, handshake-bit rounds, correctness, extensions, related work. The TPDS 1992 and SPAA 1991 texts were not read (ACM DL returned HTTP 403)."
topics:
  - "garbage-collection"
  - "lock-free"
  - "compare-and-swap"
  - "memory-reclamation"
  - "copying-collector"
  - "multiprocessors"
seed_rank: 2998
seed_batch: "archive-2026-12-30"
reviewed: "2026-12-30"
pool: "systems"
relevance_score: 8
lineage: memory-reclamation
cites:
  - title: "Wait-Free Synchronization"
    url: "https://doi.org/10.1145/114005.102808"
    year: 1991
    arxiv: null
    doi: "10.1145/114005.102808"
  - title: "Linearizability: A Correctness Condition for Concurrent Objects"
    url: "https://doi.org/10.1145/78969.78972"
    year: 1990
    arxiv: null
    doi: "10.1145/78969.78972"
  - title: "On-the-Fly Garbage Collection: An Exercise in Cooperation"
    url: "https://doi.org/10.1145/359642.359655"
    year: 1978
    arxiv: null
    doi: "10.1145/359642.359655"
  - title: "List Processing in Real Time on a Serial Computer"
    url: "https://doi.org/10.1145/359460.359470"
    year: 1978
    arxiv: null
    doi: "10.1145/359460.359470"
  - title: "Multilisp: A Language for Concurrent Symbolic Computation"
    url: "https://doi.org/10.1145/4472.4478"
    year: 1985
    arxiv: null
    doi: "10.1145/4472.4478"
  - title: "Lock-Free Garbage Collection for Multiprocessors (SPAA 1991 conference version)"
    url: "https://doi.org/10.1145/113379.113400"
    year: 1991
    arxiv: null
    doi: "10.1145/113379.113400"
see:
  - "036-wait-free-synchronization"
  - "203-linearizability-a-correctness-condition-for-concurrent-objec"
  - "2353-on-the-fly-garbage-collection-an-exercise-in-cooperation"
---

# Lock-Free Garbage Collection for Multiprocessors

## One-sentence takeaway

The first garbage collector for shared-memory multiprocessors that needs no global synchronization: each process copies and collects only its own memory region, objects are updated by compare&swap-linked versions, and a from-space is freed once asynchronous handshake bits show a clean round in which every process completed a scan.

## Why it matters here

Anoptic's job system and lock-free buses face the same problem this paper solves: when is it safe to free memory that other threads might still reach, without stopping everyone? The owner/scanner handshake bits and the "clean round" rule look much like later epoch-based reclamation, and per-thread regions match the arena-per-worker allocators already in the engine. That comparison is my reading, not the authors'. The paper is also a compact, proof-carrying example of the version-chain/CAS pattern for publishing whole-object updates, as when `ano` or ECS systems swap in a new component snapshot.

## Key ideas

- **Model.** `n` asynchronous processes share memory and use only read, write and compare&swap. There are no locks, no busy-waiting, no inter-process interrupts, and no process can inspect another's registers. Objects are fixed-size arrays of values or pointers, and `fetch`/`store` must be linearizable.
- **Per-process regions.** Memory is split into one contiguous region per process. Each process allocates and collects only in its own region, so it chooses its own collection times and allocator, which also suits NUMA machines.
- **Objects as version chains.** `store` copies the current version, changes one slot, and CASes the old version's `next` pointer from nil to the copy. Copying also lets the collector move a live object without locking it. Some process always makes progress (a CAS fails only if another succeeds), but a single process can starve.
- **Incremental copying, Baker/Halstead style.** Each region has one to-space, zero or more from-spaces and free spaces. A process *flips* by marking its to-space old and opening a new one. While scanning local variables and its own to-space, each process evacuates any reachable old object into its own to-space.
- **Handshake bits and clean rounds.** Shared arrays `owner[n]`, `scanner[n][n]` and `dirty[n]` let an owner tell, without waiting, when every process has started and finished a scan since its flip. If none of those scans found a pointer into its from-space, the round was clean and the space can be reclaimed.
- **Extensions.** Section 5 adds update-in-place for the owning process (a mod-2 sequence number plus a pending index/value in the version header, installed by CAS), a lock-per-object alternative, earlier reclamation of some from-spaces, and a generational variant.

## Caveats

- **Not fault-tolerant.** The algorithm tolerates delays, not halting failures. A stalled or dead process blocks reclamation, and the other processes block once their free storage runs out. The authors leave failure detection and restart as future work.
- **Copy-heavy.** In the basic algorithm every `store` allocates a new version, and objects also move between processes' to-spaces. The authors flag the copying versus blocking trade-off as open.
- **No measurements.** The report has proofs but no implementation or performance data; the authors say practical experience is still needed.
- **Version read.** This card is based on the 1993 revision of the DEC tech report. The 1992 TPDS article may differ in details.

## Links

- PDF (DEC CRL 90/9 technical report, as read): https://bitsavers.org/pdf/dec/tech_reports/CRL-90-9.pdf
- DOI (IEEE TPDS 1992): https://doi.org/10.1109/71.139204
- DOI (SPAA 1991 conference version): https://doi.org/10.1145/113379.113400
