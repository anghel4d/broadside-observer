---
title: "Internally Deterministic Parallel Algorithms Can Be Fast"
authors:
  - "Guy E. Blelloch"
  - "Jeremy T. Fineman"
  - "Phillip B. Gibbons"
  - "Julian Shun"
year: 2012
venue: "Proceedings of the 17th ACM SIGPLAN Symposium on Principles and Practice of Parallel Programming (PPoPP '12), pp. 181–192"
arxiv: null
doi: "10.1145/2145816.2145840"
source: "https://www.cs.cmu.edu/~guyb/papers/BFGS12.pdf"
version_reviewed: "Author PDF from CMU (12 pages), read in full: introduction and the spectrum of determinism (1), programming model with nested parallelism, the internal-determinism definition, commutativity and linearizability, Theorem 1 (2), commutative building blocks: priority write, priority reserve, dynamic map, disjoint sets (3), the benchmark problems (4), approaches: functional, deterministic reservations, algorithms for each benchmark with the spanning-forest and MIS code (5), experiments on a 32-core machine with Tables 2–3 and Figure 7 (6), conclusion (7)"
topics:
  - "deterministic-parallelism"
  - "nested-parallelism"
  - "commutativity"
  - "linearizability"
  - "deterministic-reservations"
  - "priority-write"
  - "parallel-graph-algorithms"
  - "deterministic-lockstep"
seed_rank: 2877
seed_batch: "archive-2026-12-14"
reviewed: "2026-12-14"
pool: "systems"
relevance_score: 9
lineage: work-stealing-schedulers
cites:
  - title: "Making asynchronous parallelism safe for the world"
    url: "https://doi.org/10.1145/96709.96731"
    year: 1990
    arxiv: null
    doi: "10.1145/96709.96731"
  - title: "Linearizability: A Correctness Condition for Concurrent Objects"
    url: "https://doi.org/10.1145/78969.78972"
    year: 1990
    arxiv: null
    doi: "10.1145/78969.78972"
  - title: "Cilk: An Efficient Multithreaded Runtime System"
    url: "https://doi.org/10.1006/jpdc.1996.0107"
    year: 1996
    arxiv: null
    doi: "10.1006/jpdc.1996.0107"
  - title: "Programming parallel algorithms"
    url: "https://doi.org/10.1145/227234.227246"
    year: 1996
    arxiv: null
    doi: "10.1145/227234.227246"
  - title: "Strongly History-Independent Hashing with Applications"
    url: "https://doi.org/10.1109/FOCS.2007.4389499"
    year: 2007
    arxiv: null
    doi: "10.1109/FOCS.2007.4389499"
  - title: "Deterministic parallel random-number generation for dynamic-multithreading platforms"
    url: "https://doi.org/10.1145/2145816.2145841"
    year: 2012
    arxiv: null
    doi: "10.1145/2145816.2145841"
  - title: "Safe nondeterminism in a deterministic-by-default parallel language"
    url: "https://doi.org/10.1145/1926385.1926447"
    year: 2011
    arxiv: null
    doi: "10.1145/1926385.1926447"
  - title: "Heuristics for Ray Tracing Using Space Subdivision"
    url: "https://doi.org/10.1007/BF01911006"
    year: 1990
    arxiv: null
    doi: "10.1007/BF01911006"
see:
  - "203-linearizability-a-correctness-condition-for-concurrent-objec"
  - "430-cilk-an-efficient-multithreaded-runtime-system"
  - "1840-heuristics-for-ray-tracing-using-space-subdivision"
---

# Internally Deterministic Parallel Algorithms Can Be Fast

## One-sentence takeaway

If every pair of logically parallel operations in a nested fork-join program commutes and is implemented linearizably, the program has a unique trace for each input (Theorem 1), and with three cheap building blocks (priority write, priority reserve, a history-independent hash map) plus a "deterministic reservations" loop (process a deterministic prefix of iterates in reserve and commit rounds, retry losers in priority order), sorting, BFS, spanning forest, MSF, MIS, Delaunay triangulation and refinement, suffix arrays, k-NN and n-body all ran internally deterministic on 32 cores at speeds matching or beating nondeterministic codes.

## Why it matters here

GRID COMMAND's lockstep simulation (016, 2826) needs every peer to compute the same state, which today usually means a single-threaded sim. This paper is the recipe for a multicore sim tick that is still bit-for-bit reproducible, in my reading: write unit, pathing and collision phases as parallel loops whose shared-state operations commute within a phase (priority write to pick a deterministic winner for a contested tile, reserve then commit for greedy claims like "one unit per cell" or "one builder per site"), and the result does not depend on thread count or scheduling. That also makes replays and desync debugging sequential: any serial traversal of the DAG reproduces the run. For ano, the same model is a semantic target: if parallel operations on shared arrays are restricted to commuting, linearizable ones, the language can promise sequential semantics without a sequential implementation. Both bridges are mine, not the paper's.

## Key ideas

- **Definition.** A trace is the fork-join DAG annotated with every operation's arguments and return values plus the final state; a program is internally deterministic if all executions on an input give equivalent traces. This is stronger than external determinism (same output) and implies a sequential semantics; it does not fix the schedule. Their Figure 1 shows the gap: parallel `AtomicAdd`s always produce the same final value but different intermediate return values, so the program is externally but not internally deterministic.
- **Theorem 1.** In a nested-parallel program, if all logically parallel operations commute (same final state and same return values in either order, after Steele 1990) and are linearizable, the program is internally deterministic; the proof swaps commuting operations in the linearization history to match a single-core run. Commutativity is defined on abstract operations, not machine instructions, so implementations may use CAS internally.
- **Building blocks.** *Priority write* `x.pwrite(v)` keeps the max and returns nothing, so parallel pwrites commute (CAS loop). *Priority reserve* with `reserve(p)`, `check(p)`, `checkR(p)` lets the highest-priority claimant win. *Dynamic map* is a history-independent linear-probing hash table: on collision the higher-priority key stays and the lower is evicted onward, so the final layout equals sequential insertion in priority order. *Disjoint sets* use asymmetric `link(S, x)` (which commutes when first arguments differ) and `find` in separate phases, since symmetric union does not commute.
- **Deterministic reservations.** Iterates are kept in priority order; each round takes a prefix and runs a parallel reserve phase, then a parallel commit phase that checks the reservations, and failed iterates are carried to the next round by a filter. Only commutativity within each phase has to be checked. Spanning forest is about ten lines of C++ (Figure 4) and returns a deterministic forest; MIS needs no explicit reserve; Delaunay reserves the vertices around each point's cavity. Prefix size trades parallelism against failed retries (spanning forest uses 0.02·|E| and sees under 10% failures).
- **Numbers (4 × 8-core Xeon X7560 with hyperthreading, Cilk++, median of three trials).** Sample sort reached 31.6× on 64 hardware threads and on average beat STL sort even on one core (not on doubles, where cache effects matter less); almost all speedups exceed 16. Internally deterministic BFS was competitive with the nondeterministic one; deterministic MIS was faster than the lock-based nondeterministic MIS; spanning forest was about 2× slower than a good sequential code on one core; Delaunay triangulation beat the Galois implementation. Algorithms are 20–500 lines (the PBBS suite).

## Caveats

The guarantee covers nested fork-join with commuting, linearizable operations only; pipeline parallelism and inherently nondeterministic problems are excluded, and nothing checks commutativity automatically (they suggest race-detector-style runtime checks as future work). "Equivalent" states are defined semantically and left informal for heap objects, so pointer identities or allocation addresses can still differ between runs — for a lockstep sim that means the state that is hashed or sent must not depend on addresses. Some results depend on a deterministically chosen prefix schedule (the one-sided spanning forest returns a different forest from the sequential one, deterministically). The authors did not study programmability or debuggability empirically. Floating-point reductions are not discussed; the fixed DAG does not by itself fix the association order of a parallel sum, so a sim would still need a fixed reduction tree (my note).

## Links

- Author PDF (CMU, as read): https://www.cs.cmu.edu/~guyb/papers/BFGS12.pdf
- DOI: https://doi.org/10.1145/2145816.2145840
- Problem Based Benchmark Suite (code): https://www.cs.cmu.edu/~pbbs/
- PBBS benchmarks on GitHub: https://github.com/cmuparlay/pbbsbench
