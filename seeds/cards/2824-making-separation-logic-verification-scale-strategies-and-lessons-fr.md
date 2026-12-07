---
title: "Making Separation Logic Verification Scale: Strategies and Lessons from a Large-Scale Case Study"
authors:
  - "João Pereira"
  - "Marco Eilers"
  - "Felix A. Wolf"
  - "Peter Müller"
year: 2026
venue: "arXiv preprint (cs.PL), 4 Dec 2026"
arxiv: "2612.07538"
doi: null
source: "https://arxiv.org/abs/2612.07538"
version_reviewed: "v1"
topics:
  - "formal-verification"
  - "separation-logic"
  - "symbolic-execution"
  - "smt-performance"
  - "gobra-viper"
  - "zero-copy-buffers"
  - "concurrent-systems-code"
seed_rank: 2824
seed_batch: "craft-2026-12-07"
reviewed: "2026-12-07"
pool: "systems"
relevance_score: 8
lineage: type-safety
cites:
  - title: "Separation Logic: A Logic for Shared Mutable Data Structures"
    url: "https://doi.org/10.1109/LICS.2002.1029817"
    year: 2002
    arxiv: null
    doi: "10.1109/LICS.2002.1029817"
  - title: "Gobra: Modular Specification and Verification of Go Programs"
    url: "https://doi.org/10.1007/978-3-030-81685-8_17"
    year: 2021
    arxiv: null
    doi: "10.1007/978-3-030-81685-8_17"
  - title: "Viper: A Verification Infrastructure for Permission-Based Reasoning"
    url: "https://doi.org/10.1007/978-3-662-49122-5_2"
    year: 2016
    arxiv: null
    doi: "10.1007/978-3-662-49122-5_2"
see:
  - "134-separation-logic-a-logic-for-shared-mutable-data-structures"
  - "2811-building-correct-systems-software-lease-client-aeneas-to-lean-proofs-veil-m"
  - "2793-tla-model-checking-4-600-faster-on-a-gpu-paxoscommit-in-3-65-seconds-warpsp"
  - "1019-formally-verified-lock-free-software-transactional-memory-for-scientific-measurement"
---

# Making Separation Logic Verification Scale: Strategies and Lessons from a Large-Scale Case Study

## One-sentence takeaway

The VerifiedSCION team verified about 4,700 lines of concurrent, throughput-optimised Go: the SCION border router's data plane, which works on the received byte buffer, keeps overlapping slice views of it and pools its parser objects. The proofs cover memory safety, race freedom, termination, functional correctness of parsing and header updates, and I/O compliance with an Isabelle protocol model, using Gobra/Viper with about 16,700 lines of annotations. This paper is the performance post-mortem. 77% of SMT time went to heap reasoning and 17% to path-pruning checks; only 6% went to the functional properties themselves. Which symbolic-execution settings were chosen (path joining, heap algorithm) often decided whether a function verified at all.

## Why it matters here

Anoptic's buses, arenas and SoA buffers are the same kind of code: zero-copy views into shared buffers, pooled objects, early-exit error paths, and invariants that are temporarily broken inside a function. If we ever verify that code with a separation-logic tool (Gobra/Viper, VeriFast, Verus-style permissions), this paper is the cost model to plan around. In my reading, three lessons transfer directly. (1) **Overlapping views are the expensive part.** Iterated separating conjunctions (ISCs) over slices appeared about 1,000 times through one byte-slice predicate. They account for 141 of the 162 SMT queries that took more than a second. So scope buffer-view permissions tightly, behind predicates and outlined blocks. (2) **Specification style is a performance decision.** The paper's comparison is "just like programmers need to be aware of hidden performance costs of programming abstractions". (3) **Tune each function.** One global verifier configuration failed on the hottest functions. Read next to Brooker's lease-client stack (2811), this is the separation-logic layer, measured on code that was not written to be verified.

## Key ideas

- **Setting.** 345 functions in 12 packages. About 3.6 annotation lines per line of code, plus 2,600 lines of trusted library specs. The code was verified as is, apart from three small, local workarounds for tool limitations, while an independent team kept changing it. A full sequential run takes about 45 minutes on an M2 Max (Gobra 26.02, Viper 26.02, Z3 4.8.7).
- **Why the router is hard.** There are overlapping views of one packet buffer, and stages of validity (uninitialised, decoded but possibly malformed, valid, model-supported), each expressed with implications that cause case splits. Data is kept twice, as bytes and as decoded structs, and pooled path objects need permission transfers to and from the pool.
- **Automatic context reduction.** A sound slicer in Viper computes, for each member, the declarations that may affect its verification. It also partitions a package into a bounded number of programs (10 here). The run takes 2,424 s, 11% faster than unsliced. SMT queries rise from 1,316,837 to 1,734,664 because slices overlap, yet pure SMT time falls from about 2,000 s to 1,600 s, and queries over one second drop from 162 to 91.
- **Manual context reduction.** New *outline statements* verify a block separately, as if it were extracted into a function. In the router package they saved between −1.7% and 28.8% per function; four of the seven functions with outlines were at least 9% faster. They are also a debugging tool for isolating timeouts. Opaque pure functions and isorecursive predicates hide definitions until revealed.
- **Path joining.** Three configurations were tried: pure-only joining (Viper's default), impure-conditional joining, and control-flow joining. Under the default, three of the five slowest functions time out at 20 minutes. Impure-conditional joining is fastest for four of the five. Control-flow joining is the only one that verifies `closureCall_Run`, but it causes spurious errors on `processPkt`. Fewer terminal paths does not mean faster verification, because joined states get more complex.
- **Heap algorithm.** SE-PS (find one chunk) is incomplete for the router's aliasing, so SE-PC (sum permissions across chunks) was used everywhere. A hybrid that tries SE-PS first and falls back to SE-PC was worse: verification time went from 2,648 s to 3,814 s, heap queries from 118,911 to 336,608, and runs were less stable.
- **Where the time goes.** 95% of pure functions verify in under 2 s, and 95% of impure ones in under 9 s. Two functions dominate (849 s and 770 s). SMT is 77% of total time, the p99 query is under 27 ms, and the longest query is 11 s. Hence "Lesson 6": use short per-query SMT timeouts, since slow proofs were rarely ones that later succeed.

## Caveats

This is a single case study with one tool stack (Gobra/Viper/Z3 4.8.7). The authors say their observations "do not establish a causal relationship" between the optimisations and proof stability. The numbers are wall-clock on one laptop. All annotations were written by hand without AI support, so the human cost (16,700 lines) is real and is not addressed. The functional and security results are in the earlier VerifiedSCION paper (Pereira et al., their ref. [29]), not here. The mapping to Anoptic buffers is my inference.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.07538
- PDF: https://arxiv.org/pdf/2612.07538
- Gobra verifier: https://github.com/viperproject/gobra
- VerifiedSCION project: https://github.com/viperproject/VerifiedSCION
