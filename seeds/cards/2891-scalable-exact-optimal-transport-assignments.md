---
title: "Scalable Exact Optimal Transport Assignments"
authors:
  - "Baptiste Genest"
  - "David Coeurjolly"
year: 2026
venue: "arXiv preprint (cs.GR), 14 Dec 2026"
arxiv: "2612.22399"
doi: null
source: "https://arxiv.org/abs/2612.22399"
version_reviewed: "v1 (14 Dec 2026): abstract, introduction, related work, Sections 5-7 (fixed-point PrimalDualBSPOT algorithm, partial OT, implementation details), Section 8 applications, limitations, conclusion"
topics:
  - "optimal-transport"
  - "assignment-problem"
  - "auction-algorithm"
  - "bsp-trees"
  - "collision-free-trajectories"
  - "formation-assignment"
seed_rank: 2891
seed_batch: "craft-2026-12-15"
reviewed: "2026-12-15"
pool: "graphics"
relevance_score: 7
lineage: crowd-steering
cites:
  - title: "BSP-OT: Sparse transport plans between discrete measures in loglinear time"
    url: "https://doi.org/10.1145/3763281"
    year: 2025
    arxiv: null
    doi: "10.1145/3763281"
  - title: "The auction algorithm: A distributed relaxation method for the assignment problem"
    url: "https://doi.org/10.1007/bf02186476"
    year: 1988
    arxiv: null
    doi: "10.1007/bf02186476"
  - title: "CAPT: Concurrent assignment and planning of trajectories for multiple robots"
    url: "https://doi.org/10.1177/0278364913515307"
    year: 2014
    arxiv: null
    doi: "10.1177/0278364913515307"
---

# Scalable Exact Optimal Transport Assignments

## One-sentence takeaway

To find the one-to-one assignment between two equal-size point sets that minimises total moved distance, merge a handful of fast random BSP-tree matchings with a sparse auction, use the auction's dual prices to slide the source points towards their targets, and repeat: the BSP matchings get better as the points align, the duality gap gives a stopping certificate, and a few hundred lines of CPU C++ reach the certified global optimum for two sets of a million points in under a minute when points do not overlap.

## Why it matters here

GRID COMMAND has to move groups of units into formations, and assigning each unit to a slot is this exact problem. Section 8.1 makes the link explicit: with the squared-distance cost, units following an optimal assignment in straight lines do not collide (Turpin et al.'s CAPT result), as long as the minimum spacing in both the start and goal sets exceeds 2√2 times the unit radius. The paper's demo moves 200k particles of non-zero radius between shapes with none colliding, while the approximate BSP-OT, given the same time (about 4 s per matching), makes 62% of them collide over the run. At RTS selection sizes (tens to a few thousand units) the method should be very cheap, and the same solver does partial assignment (more slots than units), which is the usual case. The game reading is mine; the paper's examples are drones, N-body simulations, colour transfer and persistence diagrams.

## Key ideas

- **BSP matchings as proposals.** Random binary-space-partition matchings (the authors' BSP-OT, TOG 2025) give bijections in near-linear time but with no quality guarantee. B = 8 of them are computed in parallel each round and their edges are the candidate set.
- **Sparse auction over the candidates.** Bertsekas's auction algorithm, restricted to proposed edges, merges them into one assignment and produces dual prices. The ε of the auction is annealed by the outer loop, from the duality gap, rather than inside each auction call. Assignments and prices warm-start the next round.
- **Dual-guided alignment (the fixed point).** The c-transform of the prices is a nearest-neighbour query in a lifted space, done with a kd-tree in near O(n log n). Its argmins become new candidate edges, and each source is moved to its suggested target before the next BSP matchings, so later matchings split fewer related pairs. The true cost is still measured from the original points. At optimality the moved set equals the targets and every BSP matching returns the identity. Convergence is proved in an appendix.
- **Certified answers.** It stops when the primal-dual gap falls below ε. For exactness, "label-correcting" price updates in exact integer arithmetic end only if the assignment is optimal, and every run at ε = 10⁻¹² passed that check. Candidate memory is bounded by keeping only the last 3 rounds of BSP edges (argmin edges stay).
- **Scale.** Two 1M-point N-body clouds solved to optimum in 41 s on an 8-core Xeon W-2245, CPU only. 16.7M clustered points took 43 min, or 18 min for a less clustered instance of the same size. The partial-OT colour uniformisation maps 250k pixel colours injectively into 500k gamut samples in 34 s, where BSP-OT given the same time costs 2.0% more and shows grain. For persistence diagrams it is about two orders of magnitude faster than the Hera library on large instances.

## Caveats

It inherits the auction algorithm's weakness on overlapping or heavily clustered points: prices rise by only about ε between coincident points, so runtimes grow (colour maps of two paintings at 10⁵ pixels: 4.3 s when jittered, 25 s on raw 8-bit colours), and clustering also hurts the kd-tree. Non-uniform masses were too dense for the sparse auction to be efficient. The authors also note that exact OT can hurt inside non-convex pipelines, where noise or entropic smoothing helps. The code is in supplementary material, which I did not inspect, and the CPU path is for low dimensions (a GPU variant for higher dimensions is only discussed in the supplement). The no-collision guarantee is for straight-line motion with no other obstacles, which a real RTS map breaks.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.22399
- PDF: https://arxiv.org/pdf/2612.22399
- BSP-OT (ACM TOG 2025): https://doi.org/10.1145/3763281
- CAPT (IJRR 2014): https://doi.org/10.1177/0278364913515307
