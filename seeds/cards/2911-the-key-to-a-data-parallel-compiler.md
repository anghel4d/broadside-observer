---
title: "The Key to a Data Parallel Compiler"
authors:
  - "Aaron W. Hsu"
year: 2016
venue: "Proceedings of the 3rd ACM SIGPLAN International Workshop on Libraries, Languages, and Compilers for Array Programming (ARRAY '16), pp. 32–40"
arxiv: null
doi: "10.1145/2935323.2935331"
source: "https://raw.githubusercontent.com/Co-dfns/Co-dfns_Research/master/2016-spring-array/hsu-2016-key_data_parallel_compiler.pdf"
version_reviewed: "Author PDF from Co-dfns/Co-dfns_Research (9 pages), read in full: introduction, APL background and flat AST representation, Node Coordinate Matrix construction and prefix-predicate ancestor queries, the Key operator, function-lifting and expression-flattening case studies, Co-dfns compiler pass breakdown (Table 1), future work and primitive tables"
topics:
  - "array-languages"
  - "apl"
  - "data-parallel-compilers"
  - "ast-representation"
  - "key-operator"
  - "co-dfns"
  - "gpu-compilers"
seed_rank: 2911
seed_batch: "archive-2026-12-18"
reviewed: "2026-12-18"
pool: "languages"
relevance_score: 9
lineage: array-languages
cites:
  - title: "An Introduction to Function Rank"
    url: "https://doi.org/10.1145/44225.44228"
    year: 1987
    arxiv: null
    doi: "10.1145/44225.44228"
  - title: "An SPMD/SIMD parallel tokenizer for APL"
    url: "https://doi.org/10.1145/979695.979699"
    year: 2003
    arxiv: null
    doi: "10.1145/979695.979699"
  - title: "Programming parallel algorithms"
    url: "https://doi.org/10.1145/227234.227246"
    year: 1996
    arxiv: null
    doi: "10.1145/227234.227246"
  - title: "APL since 1978"
    url: "https://doi.org/10.1145/1238844.1238848"
    year: 2007
    arxiv: null
    doi: "10.1145/1238844.1238848"
see:
  - "091-apl-since-1978"
---

# The Key to a Data Parallel Compiler

## One-sentence takeaway

By encoding a pre-order linearized AST's depth vector into a Node Coordinate Matrix via an outer product and prefix sum, and pairing ancestor prefix-matching with APL's Key (`⌸`) grouping operator, entire compiler passes such as function lifting and expression flattening can be written as branchless, recursion-free compositions of data-parallel array primitives.

## Why it matters here

In my reading this is one of the sharpest demonstrations in the APL/BQN lineage of how to handle *hierarchical, irregular* data (trees, ASTs, nested scopes) using pure flat columnar arrays — directly relevant to both `ano`'s language/compiler design and Anoptic's data-oriented ECS hierarchies. Instead of pointer-chasing trees with recursive visitors, an AST (or scene/entity hierarchy) becomes parallel flat columns `(depth, type, value)` plus a coordinate matrix where ancestor queries are a single Boolean inner product `C ∧.(= ∨ 0=⊢) ⍉P` and sub-tree grouping is a single `Key` (`⌸`) call. It pairs naturally with 2895 (LIFT) on the array-compiler thread and 091/156/1838 on APL design. These `ano` and Anoptic bridges are mine; the paper's target is the Co-dfns APL compiler.

## Key ideas

- **Data-parallel by construction.** The compiler core forbids branching, recursion, explicit loops, and pattern matching, restricting passes to function trains and flat data-parallel array primitives (`+⍀`, `∘.=`, `∧.`, `⌈/`, `⌸`, rank `⍤`, take `↑`, replicate `/`).
- **Node Coordinate Matrix from a depth vector.** Given a pre-order depth vector `d` of length `N` and max depth `D`, expand `d ∘.= ⍳1+⌈⌿d` to an `N × D` Boolean matrix, run a column-wise sum scan (`+⍀`), and zero trailing entries past column `d+1` via `(1+d) ↑⍤¯1`. Each row is a unique lexicographically ordered coordinate where every ancestor's coordinate is a prefix (ignoring zeros) of its descendants' coordinates.
- **Branchless ancestor queries via inner product.** Stripping the last non-zero coordinate element yields parent-match coordinates `cp`. Testing which selected ancestor nodes `P` (e.g., all function nodes `F` or expression nodes `E`) contain each node is one inner product `cp ∧.(= ∨ 0=⊢) ⍉P`; multiplying by column indices and taking row max (`⌈/`) gives every node's *closest* enclosing ancestor in one parallel step.
- **Sub-tree transforms via the Key operator (`⌸`).** Feeding the closest-ancestor coordinate vector as keys into `keys { ... }⌸ ast` partitions all AST nodes into ordered sub-tree groups in a single operator call. The paper walks through full implementations of **function lifting** (hoisting nested dfns to top level) and **expression flattening** (converting nested expressions into flat three-address form).
- **Compact real-world compiler.** In Co-dfns (compiling a lexically scoped functional dialect of APL with nested functions to CPU and GPU), the entire core logic is ~150 lines of code (~250 with tables; ~1,500 lines total with parser, generator, and runtime), and Table 1 catalogs its passes by traversal pattern and Key/Coordinate usage.

## Caveats

The paper contains no runtime benchmarks or quantitative performance comparison against traditional Nanopass/recursive compilers (the author explicitly lists empirical performance evaluation as future work). Node Coordinate Matrices have size `N × D` (node count × tree depth), which can become large on very deep, skewed trees (later Co-dfns work moved toward parent-vector representations). Co-dfns at this 2016 stage targeted an untyped functional APL subset with naïve type inference and no exception/signal handling or advanced optimization passes.

## Links

- Author PDF (Co-dfns Research repo, as read): https://raw.githubusercontent.com/Co-dfns/Co-dfns_Research/master/2016-spring-array/hsu-2016-key_data_parallel_compiler.pdf
- LaTeX source (Co-dfns Research repo): https://raw.githubusercontent.com/Co-dfns/Co-dfns_Research/master/2016-spring-array/2016-array-key.tex
- DOI (ARRAY 2016): https://doi.org/10.1145/2935323.2935331
