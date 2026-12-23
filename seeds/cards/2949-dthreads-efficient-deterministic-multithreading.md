---
title: "Dthreads: Efficient Deterministic Multithreading"
authors:
  - "Tongping Liu"
  - "Charlie Curtsinger"
  - "Emery D. Berger"
year: 2011
venue: "Proceedings of the 23rd ACM Symposium on Operating Systems Principles (SOSP '11), pp. 327–336"
arxiv: null
doi: "10.1145/2043556.2043587"
source: "https://www.sigops.org/s/conferences/sosp/2011/current/2011-Cascais/23-liu-online.pdf"
version_reviewed: "ACM SIGOPS online proceedings PDF (10 pages), read: abstract, introduction and related deterministic systems (Kendo, CoreDet, Grace, Determinator, dOS), design (process isolation, fence and token, twinning and diffing commit), evaluation and scalability, Section 7 limitations"
topics:
  - "determinism"
  - "deterministic-multithreading"
  - "virtual-memory"
  - "copy-on-write"
  - "concurrency"
  - "replay"
  - "pthreads"
seed_rank: 2949
seed_batch: "archive-2026-12-24"
reviewed: "2026-12-24"
pool: "systems"
relevance_score: 8
lineage: game-networking
cites: []
see:
  - "016-deterministic-lockstep"
  - "276-floating-point-determinism"
  - "2877-internally-deterministic-parallel-algorithms-can-be-fast"
---

# Dthreads: Efficient Deterministic Multithreading

## One-sentence takeaway

Replace pthreads with a library that runs each thread as its own process on private copy-on-write mappings of shared memory, and commit each thread's writes to shared state in a fixed token order at synchronization points, so unmodified C/C++ programs run deterministically even with data races, often at close to pthreads speed.

## Why it matters here

Deterministic lockstep for GRID COMMAND (016) and replay need the same inputs to give the same state on every run and machine. Dthreads is a clean historical design for making parallel execution internally deterministic without rewriting the program: isolate, then publish in a fixed order. That is close in spirit to Jacobi-style parallel ticks that compute privately and merge deterministically, and it is a useful contrast to instruction-counting schemes like CoreDet. The lockstep bridge is mine; the paper targets multithreaded C/C++ applications.

## Key ideas

- **Isolation by processes.** Each thread becomes a process created with `clone`, sharing memory through private copy-on-write mappings, so writes stay local until commit. Standard virtual-memory protection tracks modified pages.
- **Transactions between synchronization points.** Thread creation/exit, mutex lock/unlock, condition wait/signal, signals and barriers delimit transactions; between them each thread runs as if atomic.
- **Deterministic commit.** An internal fence makes all threads arrive before any departs, and a single global token passed thread to thread fixes the order in which threads commit. Commits diff modified pages against "twin" copies and write only changed bytes.
- **Synchronization determinism.** Lock acquisition, wakeups and barrier release are ordered by the same token, removing OS scheduling nondeterminism.
- **Bonus.** Separating updates removes false sharing; some benchmarks scale better than pthreads.
- **Results.** Outperforms CoreDet on 12 of 14 benchmarks (14% to 11.2× faster), and matches or beats pthreads on 8.

## Caveats

- Internal determinism only: external inputs such as system time or network packet arrival order are not controlled (the paper points to dOS for that).
- Programs using ad-hoc synchronization outside the pthreads API do not work without modification.
- Stack variables shared across threads are not supported; three PARSEC benchmarks were excluded for this and one for ad-hoc synchronization.
- Determinism is release-consistent at synchronization points, so results can differ from the most common pthreads interleaving (always a valid one).
- Extra memory for private copies of modified pages, though transient.

## Links

- SOSP 2011 proceedings PDF (SIGOPS, as read): https://www.sigops.org/s/conferences/sosp/2011/current/2011-Cascais/23-liu-online.pdf
- DOI (SOSP 2011): https://doi.org/10.1145/2043556.2043587
- Source code: https://github.com/emeryberger/dthreads
