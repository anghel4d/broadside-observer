---
title: "A Unifying Framework for Iteration Reordering Transformations"
authors:
  - "Wayne Kelly"
  - "William Pugh"
year: 1995
venue: "University of Maryland CS-TR-3430 / UMIACS-TR-95-29 (February 1995); also in Proceedings of the 1st International Conference on Algorithms and Architectures for Parallel Processing (ICA3PP '95), pp. 153–162, IEEE"
arxiv: null
doi: "10.1109/ICAPP.1995.472180"
source: "https://api.drum.lib.umd.edu/server/api/core/bitstreams/23f4a3a4-27b7-42c3-9fc2-7efebf8d26d3/content"
version_reviewed: "UMD DRUM technical-report PDF (CS-TR-3430, 10 pages), read in full: introduction and the general form of a mapping (1), tuple relations, control and data dependences, gist/approx/hull (2), traditional transformations as mapping edits (3, Figure 3), the legality test (4), the level-by-level code generation algorithm with stride handling and elementary statements (5, Figure 4), related work, implementation status and conclusions (6–8). The ICA3PP proceedings version was not read"
topics:
  - "loop-transformations"
  - "iteration-space-mappings"
  - "polyhedral-compilation"
  - "omega-library"
  - "loop-fusion"
  - "code-generation"
  - "dependence-analysis"
  - "array-languages"
seed_rank: 2876
seed_batch: "archive-2026-12-14"
reviewed: "2026-12-14"
pool: "languages"
relevance_score: 8
lineage: array-languages
cites:
  - title: "A practical algorithm for exact array dependence analysis"
    url: "https://doi.org/10.1145/135226.135233"
    year: 1992
    arxiv: null
    doi: "10.1145/135226.135233"
  - title: "Going beyond Integer Programming with the Omega Test to Eliminate False Data Dependences"
    url: "https://doi.org/10.1109/71.342135"
    year: 1992
    arxiv: null
    doi: "10.1109/71.342135"
  - title: "A data locality optimizing algorithm"
    url: "https://doi.org/10.1145/113445.113449"
    year: 1991
    arxiv: null
    doi: "10.1145/113445.113449"
  - title: "A general framework for iteration-reordering loop transformations"
    url: "https://doi.org/10.1145/143103.143132"
    year: 1992
    arxiv: null
    doi: "10.1145/143103.143132"
  - title: "Some efficient solutions to the affine scheduling problem. Part II. Multidimensional time"
    url: "https://doi.org/10.1007/BF01379404"
    year: 1992
    arxiv: null
    doi: "10.1007/BF01379404"
  - title: "Automatic translation of FORTRAN programs to vector form"
    url: "https://doi.org/10.1145/29873.29875"
    year: 1987
    arxiv: null
    doi: "10.1145/29873.29875"
see:
  - "2860-going-beyond-integer-programming-with-the-omega-test-to-eliminate-false-data-dependences"
---

# A Unifying Framework for Iteration Reordering Transformations

## One-sentence takeaway

Instead of a toolbox of loop transformations (interchange, distribution, fusion, skewing, tiling, index-set splitting, statement reordering), each with its own legality rule, give every statement its own piecewise pseudo-affine mapping from its old iteration space into one shared new space executed in lexicographic order; then one Presburger query decides legality for any composition, and one recursive code generator (project, `gist`, `approx`, `hull`, split on non-hull constraints) emits loops with few guards.

## Why it matters here

This is the step after 2860 in the dependence-analysis line the ano compiler needs, in my reading: 2860 says which array dependences are real; Kelly & Pugh say how to express "fuse these two array ops, tile that one, split off the boundary" as data (a per-statement mapping), check it against those dependences with a single satisfiability test, and lower it to loops. For ano that means fusion and tiling decisions can be a search over mappings with a cheap legality oracle, rather than a sequence of pattern rewrites whose composition is hard to reason about. The paper is also explicit that the framework only represents and checks transformations and does not choose them; choosing is a separate cost-model problem (their follow-up, Kelly & Pugh 1994, *Determining schedules based on performance estimation*). This is the conceptual ancestor of the schedule trees and affine maps in modern polyhedral compilers, though that lineage claim is mine, not the paper's.

## Key ideas

- **Mappings.** Each statement `s_p` gets `T_p : [i1..im] → [f1..fn] | C_p`. Compared with unimodular transformations: a separate mapping per statement; components may be pseudo-affine (integer `div`/`mod` by known constants), so strip-mining and tiling fit; the mapping must be invertible but not unimodular; old and new dimensionality may differ; mappings may be piecewise over disjoint conditions (index-set splitting). Constant "syntactic" components encode textual order, so fusion, distribution and statement reordering become edits to those constants.
- **Original order as a mapping.** A recursive walk of the AST yields mappings for the original program (for example `[i,j] → [i,1,j]` and `[i,k] → [i,2,k]` for two statements in one `i` loop); Figure 3 then gives each traditional transformation as a rewrite on these mappings with side conditions (common syntactic level, loop vs syntactic components), so any sequence of them composes.
- **Legality in one query.** Dependences are exact tuple relations `d_pq` (no distance/direction summaries, which cannot judge fusion). A mapping is legal iff `¬∃ i, j, p, q, Sym : i→j ∈ d_pq ∧ T_p(i) ⪰ T_q(j)`, plus a 1-1 check, both decided by the Omega Library. Flow, anti and output dependences are treated alike; removing the latter by expansion is assumed to happen beforehand.
- **Code generation.** Level by level: the new space for a statement is `range(restrict_domain(T_p, I_p))`; at level L take `J_p = gist(project_{1..L}(I'_p)) given known`, drop stride constraints with `approx`, take the `hull` of active statements, and if some statement's bound is not in the hull, split on that constraint (two loops in order, or an if/else if it does not involve the current index), recursing until every remaining constraint is in the hull. Strides are restored with the greatest common step across active statements as the loop step; leftover conditions become guards on the elementary statement, and original indices are recovered by inverting the mapping.
- **Payoff example.** Gaussian elimination from KIJ to IJK (which Wolfe notes needs imperfect triangular interchange, distribution and index-set splitting) is one pair of mappings; naive generation leaves about 6n³ redundant comparisons, the algorithm produces clean nested loops. Figure 1 shows Perfect Club and BLAS kernels (OLDA, CHOSOL, LU blocked by 64, banded SYR2K) each transformed by a single mapping.

## Caveats

This is a 10-page technical report: no performance measurements, and the authors note their implementation (an extension of Wolfe's *tiny* tool, distributed with the Omega release) "cannot handle all cases" of blocking and index-set splitting. Programs must be guarded assignments in affine loop nests with affine bounds; data-dependent control flow is out of scope. The worst-case number of loops produced by the splitting code generator is not analysed, and later polyhedral work (CLooG-style generation) replaced this algorithm in practice. Choosing a good mapping is explicitly left to a surrounding system. The ano reading above is mine.

## Links

- Technical-report PDF (UMD DRUM, as read): https://api.drum.lib.umd.edu/server/api/core/bitstreams/23f4a3a4-27b7-42c3-9fc2-7efebf8d26d3/content
- DRUM record: https://hdl.handle.net/1903/708
- DOI (ICA3PP '95 version): https://doi.org/10.1109/ICAPP.1995.472180
