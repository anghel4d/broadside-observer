---
title: "Efficient Extraction for Effectful E-graphs"
authors:
  - "Oliver Flatt"
  - "Anjali Pal"
  - "Yihong Zhang"
  - "Ryan Tjoa"
  - "Kirsten Graham"
  - "Alex Fischman"
  - "Chandrakana Nandi"
  - "Eli Rosenthal"
  - "Zachary Tatlock"
  - "Haobin Ni"
year: 2026
venue: "arXiv:2609.31887 [cs.PL], September 2026"
arxiv: "2609.31887"
doi: null
source: "https://arxiv.org/abs/2609.31887"
version_reviewed: "arXiv:2609.31887v2 (29 Sep 2026), full PDF read"
topics:
  - "equality-saturation"
  - "e-graphs"
  - "compiler-optimization"
  - "effect-systems"
  - "dynamic-programming"
  - "extraction"
seed_rank: 2924
seed_batch: "craft-2026-12-21"
reviewed: "2026-12-21"
pool: "languages"
relevance_score: 8
lineage: array-languages
cites:
  - title: "Equality Saturation: A New Approach to Optimization"
    url: "https://doi.org/10.1145/1480881.1480915"
    year: 2009
    arxiv: null
    doi: "10.1145/1480881.1480915"
  - title: "egg: Fast and Extensible Equality Saturation"
    url: "https://arxiv.org/abs/2004.03082"
    year: 2021
    arxiv: "2004.03082"
    doi: "10.1145/3434304"
see:
  - "1152-egg-fast-and-extensible-equality-saturation"
  - "1567-a-simple-graph-based-intermediate-representation"
---

# Efficient Extraction for Effectful E-graphs

## One-sentence takeaway

Statewalk DP replaces brittle ILP solvers for effect-safe extraction from regionalized e-graphs with a dynamic program parameterized by *statewalk width*—which is 1 on 94.7% of real regions—cutting extraction time on a 2,503-line raytracer to 0.598s total where Gurobi ILP times out after 5 minutes on 35 of 724 regions.

## Why it matters here

Equality saturation is attractive for `ano`'s array/columnar ECS compiler and Anoptic's shader/IR pipelines, but real engine code is full of side effects (arena writes, component mutations, I/O) where naive e-graph congruence breaks execution order. Prior effect-safe extraction (Peggy) offloaded ordering constraints to ILP solvers that time out unpredictably even when ignoring cost; Statewalk DP gives a clean, solver-free extraction algorithm that guarantees effect safety, runs in milliseconds per region, and matches LLVM-level code quality in the `eggcc` prototype compiler.

## Key ideas

- **NP-completeness of effect-safe extraction.** Even finding *any* effect-safe extraction (ignoring cost completely) is proved NP-complete because effect tokens threaded through an e-graph induce incompatible ordering constraints across shared e-classes.
- **Statewalk DP parameterized by statewalk width.** Rather than encoding global ordering into ILP, Statewalk DP walks the linear chain of effect states within each regionalized e-graph and tracks live dataflow interactions across effect boundaries. Complexity scales with *statewalk width*, which empirically equals 1 in 94.7% of Bril + PolyBench regions and ≤5 in 98.4%.
- **Liveness analysis + AC mitigation.** Independent memory operations with no data dependencies can explode raw statewalk width (two outliers reached width 106,259 due to associativity/commutativity of commuting effects). Adding liveness analysis and Associativity-Commutativity (AC) mitigation caps the max DP table size for a single e-class at 24 and holds extraction time below 0.0619s across every benchmark region (vs. 4.9s unoptimized).
- **Large-program case study (`eggcc` on a Rust-to-Bril raytracer).** Across 724 regionalized e-graphs totaling 158,593 pruned terms (max 4,016 terms in one region), Statewalk DP's search takes 0.598s total (max 0.0181s on any single region), whereas ILP extraction times out after 5 minutes on 35 regions—and even with zero cost objective, Gurobi still times out on 4 benchmarks (averaging 30.589s).

## Caveats

Statewalk DP is a best-effort greedy cost optimizer rather than globally cost-optimal (it guarantees effect safety, not minimum cost). In the `eggcc` raytracer run, serialization and process overhead around the extractor still took ~22s of the 22.6s extraction phase while DP search itself was 0.598s, and equality saturation itself took 171.6s. The implementation targets imperative Bril programs via regionalized e-graphs rather than full production SSA/CFG compilers with arbitrary unstructured control flow or multi-threaded memory models.

## Links

- arXiv abstract: https://arxiv.org/abs/2609.31887
- PDF: https://arxiv.org/pdf/2609.31887.pdf
