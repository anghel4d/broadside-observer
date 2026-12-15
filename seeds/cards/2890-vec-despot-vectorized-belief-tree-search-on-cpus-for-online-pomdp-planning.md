---
title: "Vec-DESPOT: Vectorized Belief-Tree Search on CPUs for Online POMDP Planning"
authors:
  - "Xuanjin Jin"
  - "Wenjing Tang"
  - "Panpan Cai"
year: 2026
venue: "arXiv preprint (cs.RO), 12 Dec 2026"
arxiv: "2612.19910"
doi: null
source: "https://arxiv.org/abs/2612.19910"
version_reviewed: "v1 (12 Dec 2026): abstract, introduction, Section III (vectorized step, bi-level symbolic vectorization, multi-threaded search, rollout optimizations), experimental protocol, conclusion and references"
topics:
  - "pomdp-planning"
  - "belief-tree-search"
  - "simd"
  - "structure-of-arrays"
  - "bitset-rule-matching"
  - "game-ai-under-uncertainty"
seed_rank: 2890
seed_batch: "craft-2026-12-15"
reviewed: "2026-12-15"
pool: "game-ai"
relevance_score: 7
lineage: game-ai-planning
cites:
  - title: "DESPOT: Online POMDP Planning with Regularization"
    url: "https://arxiv.org/abs/1609.03250"
    year: 2017
    arxiv: "1609.03250"
    doi: "10.1613/jair.5328"
  - title: "HyP-DESPOT: A Hybrid Parallel Algorithm for Online Planning under Uncertainty"
    url: "https://arxiv.org/abs/1802.06215"
    year: 2021
    arxiv: "1802.06215"
    doi: null
  - title: "Parallel Monte-Carlo Tree Search"
    url: "https://doi.org/10.1007/978-3-540-87608-3_6"
    year: 2008
    arxiv: null
    doi: "10.1007/978-3-540-87608-3_6"
see:
  - "354-parallel-monte-carlo-tree-search"
---

# Vec-DESPOT: Vectorized Belief-Tree Search on CPUs for Online POMDP Planning

## One-sentence takeaway

Planning under hidden information becomes real-time on a 4-core CPU when the belief (a set of K sampled world states) is stored structure-of-arrays so one SIMD step simulates many scenarios at once, symbolic states are bit-packed into 64-bit words so rule preconditions and effects are single mask operations, and leaf rollouts from different tree nodes are batched by action: up to 789.7× the tree-building throughput of sequential DESPOT, and better return at 0.1 s than DESPOT gets at 10 s.

## Why it matters here

GRID COMMAND's AI plays under fog of war, which is exactly a POMDP: the opponent's units and intent are hidden, and good play means choosing actions that reveal information (scouting) as well as ones that pay off. This paper is a data-oriented recipe for that search, not a learned policy, and it runs on CPU cores in a 0.1 s budget, the same order as a per-decision AI tick. The symbolic part is directly reusable outside planning: an action is applicable iff `(s & P+) == P+ && (s & P-) == 0`, and effects apply as `s' = (s | add) & ~del`. That is a bitset production-rule matcher, the cheap end of the Rete/TREAT thread already in the library, vectorised four scenarios per AVX2 instruction. The RTS readings are mine; the paper's domains are robot manipulation and household tasks.

## Key ideas

- **Belief as SoA.** Each belief node stores its K scenarios with each state field in its own contiguous array, so a SIMD lane processes one scenario under a shared action. Experiments use K = 500 scenarios per planning step.
- **Bi-level vectorisation for symbolic models (PO-PDDL).** Each grounded predicate is one bit, so a state of Np predicates is ⌈Np/64⌉ words. Corresponding words of different scenarios fill SIMD lanes, so each 256-bit AVX2 instruction works on 4 scenarios. Preconditions are positive and negative masks, determinised add and delete effects are masks, and observation rules are masked tests that write into an observation bit vector, `z ← (z & ¬m) | z_i`.
- **Compile-time state compression.** Before search, truth values are propagated from the initial belief across all actions (a Boolean DAG evaluates whether preconditions and effect conditions can hold). Predicates that never change are folded into constants or pruned, shrinking Np.
- **Shared tree, many threads.** Worker threads search one belief tree (DESPOT's sparse, scenario-determinised tree with lower and upper bounds), reserve paths, and back bounds up to the root. Three accelerations: a child that changes no particle and does not branch reuses its parent's SoA slice without copying; a shared hash table caches initial bound pairs by depth and scenario state; leaf rollouts regroup belief SoAs from different nodes that pick the same default-policy action and step them together.
- **Results.** Against DESPOT (1 core), HyP-DESPOT (CPU-only, 4 cores) and Vec-QMDP (4 cores, SIMD) on an Intel Xeon CPU Max 9462, with 30 runs per task and budgets from 0.1 to 10 s: near-100% success at 0.1 s per decision on all three suites. It matches DESPOT's return in about 1/26 (numerical) and 1/60 (table-top) of the time. Vec-QMDP is faster but loses return on tasks that need active information gathering, because it assumes full observability after the first action.

## Caveats

This is a robotics preprint with no code link in the version I read. The domains are RockSample-style numerical tasks, table-top tasks and household scene graphs, not adversarial games: DESPOT plans against a stochastic world model, not an opponent, so using it for RTS needs an opponent model folded into the transition function. The authors name the main weakness: observation branching splits scenarios into small groups, which leaves SIMD lanes idle, and batched rollouts only combine scenarios that chose the same action. The speedups are relative to the authors' baselines on a server Xeon, and I did not read the per-task tables in detail.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.19910
- PDF: https://arxiv.org/pdf/2612.19910
- DESPOT (JAIR 2017): https://arxiv.org/abs/1609.03250
- HyP-DESPOT: https://arxiv.org/abs/1802.06215
