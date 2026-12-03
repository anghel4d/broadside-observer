---
title: "Using Multiset Discrimination to Solve Language Processing Problems Without Hashing"
authors:
  - "Jiazhen Cai"
  - "Robert Paige"
year: 1995
venue: "Theoretical Computer Science 145(1–2), 189–228, July 1995 (preliminary version: \"Look Ma, No Hashing, And No Arrays Neither\", POPL 1991)"
arxiv: null
doi: "10.1016/0304-3975(94)00183-J"
source: "https://cs.nyu.edu/home/people/in_memoriam/paige/papers/hash.ps"
version_reviewed: "Author PostScript from Paige's NYU page (May 1995 ditroff build), text extracted by a small script and read for the introduction, basic discrimination, sequence and tree discrimination, symbol-table application and the conclusion; the left-factoring and strength-reduction proofs were not read in detail"
topics:
  - "multiset-discrimination"
  - "hash-free"
  - "group-by"
  - "symbol-tables"
  - "common-subexpression"
  - "worst-case-linear-time"
  - "compilers"
seed_rank: 2798
seed_batch: "archive-2026-12-04"
reviewed: "2026-12-04"
pool: "languages"
relevance_score: 7
lineage: algorithms-and-complexity
cites:
  - title: "Three Partition Refinement Algorithms"
    url: "https://doi.org/10.1137/0216062"
    year: 1987
    arxiv: null
    doi: "10.1137/0216062"
  - title: "Universal classes of hash functions"
    url: "https://doi.org/10.1016/0022-0000(79)90044-8"
    year: 1979
    arxiv: null
    doi: "10.1016/0022-0000(79)90044-8"
see:
  - "1033-towards-efficient-hash-maps-in-functional-array-languages"
  - "1550-size-bounds-and-query-plans-for-relational-joins"
  - "207-space-efficient-lock-free-linear-probing-hash-table"
---

# Using Multiset Discrimination to Solve Language Processing Problems Without Hashing

## One-sentence takeaway

Cai and Paige show that "find the duplicates in a batch" (multiset discrimination: bucket every item under its discriminator value, using an array or pointer directory instead of a hash function) can replace hashing across compilation, with worst-case time and space that match or beat the *expected* time of the best hash-based algorithms: symbol tables, tree-to-dag conversion and value numbering, left factoring, and an iterated strength reduction with useless-code elimination in Θ(|L|+|L′|) where the Cocke–Kennedy algorithm took Ω(|L|³|L′|) hash operations.

## Why it matters here

Multiset discrimination is the batch "classify and group" primitive that array languages expose directly (BQN-style classify and group, APL's key). Doing it by direct addressing and level-by-level passes instead of hashing is the ancestor of the sort-free group-by that a columnar engine wants. For ano's selection-as-reference model and relational hops, it suggests how equal-key detection (joins, dedupe, common-subexpression sharing between standing rules) can be done in linear worst-case time per batch with no hash table in the hot path. The same height-by-height scheme discriminates whole trees and dags, which fits rule or expression sharing. The ano reading is mine. The paper itself says it is "not clear whether they have any computational advantage" in practice.

## Key ideas

- **Basic discrimination.** Given locations and a discriminator, a driver loop appends each location to the image set of its discriminator's directory entry, and the distinct values are the entries touched. With an array directory or pointer-dereference directory it is O(#locs) time and space when the discriminator costs unit time.
- **Sequences (Paige–Tarjan extended).** The 1987 string discrimination is generalized: the discriminator range is not a ready-made directory, so the algorithm builds F as a directory itself. It is made polymorphic in the element datatype and works on list as well as array representations. Numeric constants are treated as strings over a k-bit alphabet with a directory of size 2^k.
- **Trees and dags.** Subtree equivalence (common subexpressions, nonlinear pattern matching from linear, type-expression equality, input to Paterson–Wegman unification) was done by Cocke–Schwartz value numbers with heavy hashing, or by lexicographic sorting. Discriminating node lists by height over a forest does it in linear time without hashing or numeric identifiers. Discriminating dags gives acyclic coarsest partition.
- **Applications.** Two-pass lexical scanning with pointer-accessed symbol tables (supporting block scope and Clinger–Rees hygienic macro expansion), a new linear-time left-factoring transformation, basic block optimization without hashed value numbers, and three progressively stronger Cocke–Kennedy strength-reduction variants.
- **Argument about hashing.** Even ignoring collisions, a universal hash costs far more than an array access, and Mairson's result shows bad inputs for any minimal universal class. The authors attribute SETL's slowness to hash overuse, and frame the move as replacing an on-line subproblem with a batch one.

## Caveats

All the algorithms are batch, since the whole input must be present, and the paper contrasts that with the incremental on-line style hashing supports. The bounds are on a RAM or pointer machine with unit-cost directory access, and directory arrays can need space proportional to the alphabet. The authors give no measurements and say an empirical comparison against hash-based versions would be worthwhile. Real hash tables are very fast in practice and modern radix and group-by implementations differ from these 1990s constructions. I did not read the left-factoring or strength-reduction proofs in detail. The ano and columnar-engine connection is my reading, not the authors'.

## Links

- DOI: https://doi.org/10.1016/0304-3975(94)00183-J
- PostScript (author copy, NYU, as read): https://cs.nyu.edu/home/people/in_memoriam/paige/papers/hash.ps
- Author's research summary: https://cs.nyu.edu/home/people/in_memoriam/paige/research.html
