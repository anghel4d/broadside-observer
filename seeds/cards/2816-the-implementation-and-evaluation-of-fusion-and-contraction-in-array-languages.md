---
title: "The Implementation and Evaluation of Fusion and Contraction in Array Languages"
authors:
  - "E Christopher Lewis"
  - "Calvin Lin"
  - "Lawrence Snyder"
year: 1998
venue: "PLDI '98 (ACM SIGPLAN Conference on Programming Language Design and Implementation), 50–59, May 1998"
arxiv: null
doi: "10.1145/277650.277663"
source: "https://www.cs.utexas.edu/~lin/papers/pldi98.pdf"
version_reviewed: "Author PDF from Calvin Lin's UT Austin page (10 pages), read in full for the representation, problem statement, algorithms and evaluation setup; the result tables were skimmed"
topics:
  - "array-languages"
  - "loop-fusion"
  - "array-contraction"
  - "zpl"
  - "compiler-optimization"
  - "temporaries"
  - "data-locality"
seed_rank: 2816
seed_batch: "archive-2026-12-06"
reviewed: "2026-12-06"
pool: "languages"
relevance_score: 7
lineage: array-languages
cites:
  - title: "Collective Loop Fusion for Array Contraction"
    year: 1992
    arxiv: null
    doi: null
  - title: "Optimization of Array Accesses by Collective Loop Transformations"
    year: 1991
    arxiv: null
    doi: null
  - title: "Fusion of Loops for Parallelism and Locality"
    year: 1997
    arxiv: null
    doi: null
  - title: "Optimizing for Parallelism and Data Locality"
    year: 1992
    arxiv: null
    doi: null
  - title: "A Data Locality Optimizing Algorithm"
    year: 1991
    arxiv: null
    doi: null
  - title: "Dependence Analysis of Fortran90 Array Syntax"
    year: 1996
    arxiv: null
    doi: null
  - title: "Programming Guide to ZPL"
    year: 1998
    arxiv: null
    doi: null
---

# The Implementation and Evaluation of Fusion and Contraction in Array Languages

## One-sentence takeaway

Array languages create large temporary arrays, both user-written and compiler-inserted, and the paper shows that fusing whole array statements and contracting those temporaries at the array level, before scalarization, beats leaving it to a scalar back end. In the ZPL compiler this typically gave more than 20% runtime improvement and sometimes up to 400%, with memory use comparable to hand-written scalar code.

## Why it matters here

ano compiles columnar, whole-array statements. Its masked effects and selection pipelines naturally produce intermediate columns, the same "temporary array R" problem this paper opens with. The paper gives a concrete recipe for removing those columns at the level ano actually reasons in. Normalize statements to `[region] f(A1@d1, …)`, build a statement dependence graph whose distance vectors are per array dimension, then greedily fuse statements so the heaviest temporaries can shrink to scalars or lower-rank buffers. It also warns that contracting only compiler temporaries is not enough. That points at contracting user-named intermediate columns too, when they do not escape. The fit to ano's IR is my reading; ZPL is a dense, regular-array language.

## Key ideas

- **Normalized array statements.** An element-wise statement over an index set (a ZPL *region*). No array is both read and written, all arrays share a rank, and every reference is a constant offset `@d` from the region. That makes the conformability of every term explicit and gives the representation that fusion and contraction operate on.
- **Array statement dependence graph (ASDG).** Nodes are array statements, and edges carry *unconstrained distance vectors* indexed by array dimension rather than loop. Loop structure is decided after fusion, so dependences are not tied to a loop nest yet.
- **Fusion partitions.** A legal grouping of statements into fusible clusters that preserves inter- and intra-cluster dependences. Choosing one to maximize the weighted set of contractible arrays (the "contraction benefit"), or to maximize locality, is NP-complete. They give a greedy Fusion-for-Contraction algorithm that visits arrays in decreasing reference weight, gathers every cluster that references the array (grown to absorb clusters on dependence cycles between them), and fuses them when the array would then be contractible and the grouping is a legal fusion partition. A locality variant drops the contractibility test.
- **Loop structure last.** After fusion, a loop-structure vector picks loop order and direction per cluster to respect the distance vectors and favour spatial locality. This is cheap because array rank is small.
- **Evaluation.** The scheme is implemented in ZPL and run on a Cray T3E, an IBM SP-2 and an Intel Paragon with NAS SP and EP, SPEC Tomcatv, SIMPLE and Fibro. Of the commercial HPF/F90 compilers compared, most eliminated compiler-inserted temporaries, but PGI and IBM did no statement fusion and relied on a Fortran 77 back end that fuses loops without contracting. The authors also report that performance suffers when fusion and communication optimization are not planned together, which argues for one integrated array-level strategy.

## Caveats

The setting is dense, regular data-parallel arrays with constant-offset references on distributed-memory machines of the late 1990s. Irregular or data-dependent selections, which ano needs, are outside the normal form and cannot be fused under it. The fusion problem is solved greedily, with no optimality guarantee. I skimmed the per-benchmark tables rather than checking each number; the headline figures above are the abstract's. The ano bridge is my reading.

## Links

- DOI: https://doi.org/10.1145/277650.277663
- PDF (author copy, UT Austin, as read): https://www.cs.utexas.edu/~lin/papers/pldi98.pdf
