---
title: "Using Datalog with Binary Decision Diagrams for Program Analysis"
authors:
  - "John Whaley"
  - "Dzintars Avots"
  - "Michael Carbin"
  - "Monica S. Lam"
year: 2005
venue: "Programming Languages and Systems: Third Asian Symposium (APLAS 2005), LNCS 3780, pp. 97–118"
arxiv: null
doi: "10.1007/11575467_8"
source: "https://people.csail.mit.edu/mcarbin/papers/aplas05.pdf"
version_reviewed: "MIT CSAIL author PDF (22 pages), read in full: introduction, Datalog with stratified negation and finite domains, mapping relations to ROBDDs and BDD operations (relprod, restrict, replace), bddbddb compiler pipeline (semi-naïve incrementalization, def-use chains, physical domain assignment via union-find with non-equivalence constraints, GVN/copy-prop/liveness, active-learning variable ordering), Java/C pointer-analysis benchmarks (Figures 4–7) and related work"
topics:
  - "datalog"
  - "binary-decision-diagrams"
  - "deductive-databases"
  - "program-analysis"
  - "rule-compilation"
  - "incremental-evaluation"
  - "bddbddb"
seed_rank: 2912
seed_batch: "archive-2026-12-18"
reviewed: "2026-12-18"
pool: "languages"
relevance_score: 8
lineage: production-rules
cites:
  - title: "From Datalog rules to efficient programs with time and space guarantees"
    url: "https://doi.org/10.1145/888251.888268"
    year: 2003
    arxiv: null
    doi: "10.1145/888251.888268"
  - title: "Graph-Based Algorithms for Boolean Function Manipulation"
    url: "https://doi.org/10.1109/TC.1986.1676819"
    year: 1986
    arxiv: null
    doi: "10.1109/TC.1986.1676819"
  - title: "What You Always Wanted to Know About Datalog (And Never Dared to Ask)"
    url: "https://doi.org/10.1109/69.43410"
    year: 1989
    arxiv: null
    doi: "10.1109/69.43410"
  - title: "Cloning-based context-sensitive pointer alias analysis using binary decision diagrams"
    url: "https://doi.org/10.1145/996841.996859"
    year: 2004
    arxiv: null
    doi: "10.1145/996841.996859"
see:
  - "2896-from-datalog-rules-to-efficient-programs-with-time-and-space-guarantees"
  - "039-what-you-always-wanted-to-know-about-datalog-and-never-dared"
---

# Using Datalog with Binary Decision Diagrams for Program Analysis

## One-sentence takeaway

`bddbddb` compiles declarative Datalog rules (with stratified negation and finite domains) into an optimized intermediate representation over Reduced Ordered Binary Decision Diagrams (ROBDDs) — automating semi-naïve incrementalization, physical BDD domain assignment to eliminate expensive renames, and active-learning variable ordering — so 30-line Datalog pointer analyses run roughly twice as fast as thousands of lines of hand-tuned BDD code.

## Why it matters here

In my reading this is the natural counterweight to Liu & Stoller's tuple-at-a-time Datalog compiler (2896, which Whaley et al. directly cite) and Rete/TREAT (042, 1004) in the production-rules lineage. Where explicit-table Datalog engines scale with the number of tuples, `bddbddb` operates on entire relations at once in time proportional to the shared DAG size rather than tuple count — a key insight whenever an `ano` static analysis, standing-rule engine, or GRID COMMAND state-space/reachability query faces combinatorial explosion across redundant contexts or bit-encoded domains. The compiler-style optimization pass for physical domain assignment (union-find with non-equivalence constraints, prioritized by loop depth and `relprod` cost) is also a clean, reusable IR-lowering recipe. These bridges are mine, not the paper's.

## Key ideas

- **Relations as Boolean functions over ROBDDs.** Each finite-domain relation is encoded as a binary characteristic function stored as a maximally reduced ordered BDD (ROBDD). Natural join + projection maps to a single fused `relprod` operation, select + project to `restrict`, union to `or`, difference to `diff`, and attribute renaming to `replace`. Cost tracks BDD DAG size and structural sharing, not tuple count.
- **Datalog-to-BDD compiler pipeline.** Rules are stratified, decomposed into binary joins, converted to semi-naïve incrementalized fixpoint loops (iterating inner loops first for BDD cache locality), and lowered to a BDD IR.
- **Physical domain assignment.** A BDD `replace` that changes relative variable order can blow up exponentially. `bddbddb` models attribute-to-physical-domain assignment as a union-find problem with non-equivalence constraints (attributes in the same relation must differ), adding constraints in priority order (inner loops before outer, `relprod` before cheaper ops) so `replace` ops are eliminated or pushed out of hot loops.
- **Standard IR passes on relations.** After domain assignment, global value numbering (hoisting loop invariants and factoring shared subexpressions across rules), copy propagation, and liveness analysis (freeing dead BDDs immediately) shrink both time and memory.
- **Active-learning variable ordering.** Because BDD size is acutely sensitive to variable order (and bad orders exhaust memory), `bddbddb` triggers an embedded active-learning episode whenever a rule application exceeds a time threshold, trialing the least-known candidate orderings online.
- **Evaluation.** Across six Java benchmarks (including `joeq`, `jedit`, and `megamek`), 30 lines of Datalog replaced 1,975 lines of hand-tuned context-insensitive Java BDD code and ran ~2× faster with learned variable ordering (e.g., `jedit`: 35.7 s vs. 67.0 s; `megamek`: 17.4 s vs. 35.8 s). For context-sensitive Java pointer analysis, 33 lines replaced 3,451 lines and outperformed the hand-coded version on every benchmark (e.g., `megamek`: 858.3 s vs. 1219.2 s). Context-insensitive C pointer analysis shrank from 1,363 to 308 lines.

## Caveats

BDD performance depends heavily on structural regularity and variable ordering: as the authors note, the difference between a good and bad variable order can be termination versus out-of-memory exhaustion, and relations with poor sharing (such as arbitrary random graphs or non-finite/continuous numeric domains) do not compress well in ROBDDs. Datalog is restricted to finite totally-ordered domains with stratified negation (no function symbols or dynamic domain creation). Benchmarks were run on a single-core 2005 AMD Opteron 150 (4 GB RAM) using BuDDy/JavaBDD; later explicit-relation Datalog compilers (e.g., Soufflé) often beat BDDs on sparser, less context-duplicated workloads.

## Links

- Author PDF (MIT CSAIL, as read): https://people.csail.mit.edu/mcarbin/papers/aplas05.pdf
- DOI (APLAS 2005, Springer LNCS 3780): https://doi.org/10.1007/11575467_8
