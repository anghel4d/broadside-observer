---
title: "TLA+ Model Checking 4,600× Faster on a GPU: PaxosCommit in 3.65 Seconds (warpspec)"
authors:
  - "Praveen Perera"
year: 2026
venue: "praveenperera.com blog, 1 Dec 2026; warpspec repository (Apache-2.0)"
arxiv: null
doi: null
source: "https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/"
version_reviewed: "web 2026-12-01"
topics:
  - "model-checking"
  - "tla-plus"
  - "bit-packed-state"
  - "gpu-hash-table"
  - "warp-divergence"
  - "breadth-first-search"
  - "cuda-oxide"
  - "rust"
seed_rank: 2793
seed_batch: "craft-2026-12-03"
reviewed: "2026-12-03"
pool: "systems"
relevance_score: 8
lineage: concurrent-data-structures
cites:
  - title: "TLA+ Model Checking 4,600× Faster on a GPU: PaxosCommit in 3.65 Seconds"
    url: "https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/"
    year: 2026
    arxiv: null
    doi: null
  - title: "praveenperera/warpspec (GitHub repository)"
    url: "https://github.com/praveenperera/warpspec"
    year: 2026
    arxiv: null
    doi: null
see:
  - "1624-what-irregularity-costs-cuda-c-rust-and-triton"
  - "1019-formally-verified-lock-free-software-transactional-memory-for-scientific-measurement"
---

# TLA+ Model Checking 4,600× Faster on a GPU: PaxosCommit in 3.65 Seconds (warpspec)

## One-sentence takeaway

warpspec compiles a TLA+ spec plus its `.cfg` into a fixed-width, bit-packed `no_std` Rust state machine (sets → bitsets, strings → enums, records → fields, bounded integers → minimal bit fields). It then runs TLC's exact breadth-first search on all CPU cores or on an NVIDIA GPU with a lock-free CAS hash table in VRAM. On every model both finish, it reproduces TLC's distinct-state, generated-state and depth counts exactly. PaxosCommit (RM = 3, 1.36 G states) takes 3.65 s on an RTX 5090 against TLC's 4 h 40 min on 24 workers.

## Why it matters here

There are two payoffs for Anoptic and GRID COMMAND. The first is direct: wait-free buses, the timer-wheel inbox (card 2771) and lockstep command protocols are exactly the small, fixed-shape protocols TLA+ is good at. A checker that turns an overnight TLC run into seconds makes "model-check the bus before shipping it" a routine habit rather than a heroic one. The second is the technique. The *divergence fix* is a reusable GPU pattern for any branchy per-item state machine, unit AI or sim step included: first compute a bitmask of enabled actions, then loop over set bits through one shared emit path. Writing the hash/insert/append inside each of 28 action branches stalled warps about 95% of the time on instruction fetch, and the split took LamportMutex from 4.21 s to 0.568 s. The engine uses are my reading.

## Key ideas

- **Why TLC is slow.** Profiling EWD998 put 76% of the time in next-state evaluation and 22% in hashing and the seen set, with the queue at 0.4%. The cost is dynamic value trees. Fixed layout makes adding a message one OR and membership one AND. PaxosCommit RM = 2 fits in 3 × u64, and RM = 3 in five words.
- **CPU wins first.** The generated CPU code is 13–73× faster than tla-mc and 47–123× faster than everystate on 24 cores, before any GPU.
- **One model, two sinks.** Generated successors push into a `Sink` trait. The CPU sink is a hash table plus a Vec, and the GPU sink is an atomic CAS into VRAM. Rust monomorphizes both, with no virtual calls. Divergences between CPU and GPU therefore localize to the driver.
- **Traces off the hot path.** Neither driver records parent pointers. On a violation, the host replays a bounded CPU search with parents to emit a TLC-format shortest trace.
- **Memory.** It uses 8-byte slots, a lossless reversible hash for states under 64 bits, and a 64-bit fingerprint otherwise (as TLC does). A compact bucketed table at about 5.9 B/state (90% full) uses expand-then-insert passes and fits 2.1 G states on a 32 GB card. TLC-style SYMMETRY is supported via canonical forms.
- **Validation.** Of the 191 exhaustive configs in `tlaplus/Examples`, 152 compile and match TLC with zero wrong counts or verdicts. The other 39 are refused at compile time with the unsupported construct named.

## Caveats

GPU mode is safety-only. Liveness and fairness run on the CPU driver. There is no disk spill, so everything must fit in VRAM or RAM. Types must be fixed (from TypeOK or Init); VIEW, infinite sets, runtime recursion and stateful parameterized INSTANCE are refused. Every spec edit recompiles Rust (~1.5 s warm). The headline 4,600× compares GPU search time against TLC's reported total on one RTX 5090. The CPU-only number (224× on 24 threads) is the fairer like-for-like figure. These are the author's benchmarks. I read the full post but did not run the tool.

## Links

- Post: https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/
- Repository: https://github.com/praveenperera/warpspec
- Architecture notes: https://github.com/praveenperera/warpspec/blob/master/docs/architecture.md
- Benchmarks: https://github.com/praveenperera/warpspec/blob/master/docs/benchmarks.md
