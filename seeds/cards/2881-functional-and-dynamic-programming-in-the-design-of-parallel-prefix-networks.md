---
title: "Functional and dynamic programming in the design of parallel prefix networks"
authors:
  - "Mary Sheeran"
year: 2011
venue: "Journal of Functional Programming 21(1):59–114 (first published online 6 December 2010)"
arxiv: null
doi: "10.1017/S0956796810000304"
source: "https://www.cambridge.org/core/services/aop-cambridge-core/content/view/BF6065585BE32438CDF081A44741A5B8/S0956796810000304a.pdf/div-class-title-functional-and-dynamic-programming-in-the-design-of-parallel-prefix-networks-div.pdf"
version_reviewed: "Cambridge University Press PDF (56 pages; free to read). Read: abstract, introduction, the prefix problem and classic networks (Sklansky, Brent–Kung, Ladner–Fischer, Kogge–Stone), the Haskell network combinators and non-standard interpretation for depth, size, fanout and drawing, depth-size optimality (Snir's bound) and waist-size optimality, the context-based search for DSO networks with fanout as a parameter, the generalised and searched Ladner–Fischer constructions, the new minimum-depth construction with Table 6, discussion and conclusion. The Haskell appendix listings and the full DP search code were skimmed, not traced line by line"
topics:
  - "parallel-prefix"
  - "scan"
  - "prefix-networks"
  - "functional-programming"
  - "haskell"
  - "dynamic-programming"
  - "circuit-design"
  - "array-languages"
seed_rank: 2881
seed_batch: "archive-2026-12-14"
reviewed: "2026-12-14"
pool: "languages"
relevance_score: 6
lineage: prefix-sums
cites:
  - title: "Prefix Sums and Their Applications"
    url: "https://www.cs.cmu.edu/~guyb/papers/Ble93.pdf"
    year: 1990
    arxiv: null
    doi: null
  - title: "Parallel Prefix Computation"
    url: "https://doi.org/10.1145/322217.322232"
    year: 1980
    arxiv: null
    doi: "10.1145/322217.322232"
  - title: "A Regular Layout for Parallel Adders"
    url: "https://doi.org/10.1109/TC.1982.1675982"
    year: 1982
    arxiv: null
    doi: "10.1109/TC.1982.1675982"
  - title: "A Parallel Algorithm for the Efficient Solution of a General Class of Recurrence Equations"
    url: "https://doi.org/10.1109/TC.1973.5009159"
    year: 1973
    arxiv: null
    doi: "10.1109/TC.1973.5009159"
  - title: "Depth-size trade-offs for parallel prefix computation"
    url: "https://doi.org/10.1016/0196-6774(86)90003-9"
    year: 1986
    arxiv: null
    doi: "10.1016/0196-6774(86)90003-9"
  - title: "New bounds for parallel prefix circuits"
    url: "https://doi.org/10.1145/800061.808738"
    year: 1983
    arxiv: null
    doi: "10.1145/800061.808738"
  - title: "Lava: hardware design in Haskell"
    url: "https://doi.org/10.1145/291251.289440"
    year: 1998
    arxiv: null
    doi: "10.1145/291251.289440"
  - title: "An Algebra of Scans"
    url: "https://doi.org/10.1007/978-3-540-27764-4_11"
    year: 2004
    arxiv: null
    doi: "10.1007/978-3-540-27764-4_11"
see:
  - "1571-prefix-sums-and-their-applications"
---

# Functional and dynamic programming in the design of parallel prefix networks

## One-sentence takeaway

Describe prefix (scan) networks as small Haskell combinators parameterised by the operator, run the same description under non-standard interpretations (depth, size, fanout, a picture), and wrap it in a memoised search over recursive decompositions "within a context" (allowed depth, fanout, and when each input arrives); this generates depth-size-optimal networks with fanout as a parameter, beats Ladner–Fischer for awkward widths and small slack, and suggested a new minimum-depth construction smaller than Ladner–Fischer and Fich (for 1,024 inputs at depth 10: 3,327 operators vs 3,487 and 3,402).

## Why it matters here

ano lowers `scan` and `+\`-style prefix operations onto SIMD lanes, GPU subgroups and workgroups, where the choice between Kogge–Stone (shallow, many operators), Brent–Kung (fanout 2, few operators, deep) and Sklansky or Ladner–Fischer hybrids is exactly a depth/size/fanout trade-off, in my reading. This paper is the clearest map of that design space and, more usefully, a working method: keep the network a first-class value, measure it by reinterpreting it, and search small decompositions under constraints instead of hand-picking one textbook network. It complements Blelloch's scan-as-primitive view (1571) and the GPU single-pass scan cards with the circuit-level question of which network to emit for a given lane width and operator cost. The ano reading is mine; the paper targets adders and VLSI.

## Key ideas

- **Problem and metrics.** A width-n network computes all `a1∘…∘ai` for associative `∘`. Depth (delay), size (operator count, power/area), fanout (load per output). Snir's bound `d + s ≥ 2n − 2` defines depth-size optimal (DSO) networks, reachable only for depths from about `2·log2 n − 2` up to `n − 1`; shallower networks must be larger. Sheeran also uses waist-size optimality (WSO) after Lin et al.
- **Classic networks, precisely.** Sklansky (divide and conquer, minimum depth, high fanout), Brent–Kung (fanout 2 via duplicating nodes, about twice the depth), Kogge–Stone (fast, large) and Ladner–Fischer, whose minimum-depth case recurses with slack 1 on the left half and slack 0 on the right, a point she notes is widely misread as being the same as Sklansky.
- **Combinators plus non-standard interpretation.** A network is a function over lists parameterised by the operator; passing an operator that tracks delays yields depth, one that counts yields size, another draws the diagram. The same code is specification, cost model and picture.
- **Search in context.** DSO networks with a given fanout and depth are found by searching for a particular recursive decomposition given the arrival times and fanout budget of the inputs, with a purely functional memo function for dynamic programming; the same idea, generalised, builds small shallow networks where DSO ones do not exist, still under fanout control.
- **Results.** Systematic DSO generation with fanout as a parameter; smaller shallow networks than Ladner–Fischer for non-power-of-two widths and slack one and two; and a new non-search minimum-depth construction that refines Fich's thesis construction and, as far as she knows, gives the smallest known depth-d networks for 2^d inputs (Table 6, depths 6–24). The Haskell code is published with the paper.

## Caveats

The cost model is circuit-level: unit-delay operators, fanout as electrical load, size as area/power. On SIMD/GPU hardware the relevant costs differ (shuffles and shared-memory round trips, not fanout; memory-bound scans where the network barely matters), so the optimal network for ano is not the paper's optimum (my note). Most improvements over the literature are a few percent in size. The searched networks are for moderate widths (the large-width results in Table 6 come from the non-search construction), and the search has no general complexity guarantee; she credits finding ways to keep the search space small rather than a clever search strategy. Large parts of the paper are a Haskell tutorial, which is deliberate but long.

## Links

- PDF (Cambridge University Press, free to read, as read): https://www.cambridge.org/core/services/aop-cambridge-core/content/view/BF6065585BE32438CDF081A44741A5B8/S0956796810000304a.pdf/div-class-title-functional-and-dynamic-programming-in-the-design-of-parallel-prefix-networks-div.pdf
- DOI: https://doi.org/10.1017/S0956796810000304
- Haskell code accompanying the paper: https://www.cse.chalmers.se/~ms/PPSearch/
