---
title: "Exact residual entropy of the monotile artificial spin ice and the sign of Pauling's error"
authors:
  - "Josep Batle"
year: 2026
venue: "arXiv preprint (cond-mat.stat-mech); to be submitted to J. Phys. A"
arxiv: "2612.06383"
doi: null
source: "https://arxiv.org/abs/2612.06383"
version_reviewed: "v1, 3 Dec 2026 (abstract, introduction, §2 model and the antihat frequency, section plan, references)"
topics:
  - "aperiodic-monotile"
  - "hat-tiling"
  - "artificial-spin-ice"
  - "residual-entropy"
  - "kac-ward-determinant"
  - "statistical-mechanics"
seed_rank: 2837
seed_batch: "curiosity-2026-12-09"
reviewed: "2026-12-09"
pool: "maths-foundations"
relevance_score: 7
lineage: aperiodic-monotiles
cites:
  - title: "Exact residual entropy of the monotile artificial spin ice and the sign of Pauling's error"
    url: "https://arxiv.org/abs/2612.06383"
    year: 2026
    arxiv: "2612.06383"
    doi: null
  - title: "Excitation caging in a vertex-frustrated quasiperiodic Einstein artificial spin ice"
    url: "https://arxiv.org/abs/2609.04854"
    year: 2026
    arxiv: "2609.04854"
    doi: null
  - title: "An aperiodic monotile"
    url: "https://arxiv.org/abs/2303.10798"
    year: 2024
    arxiv: "2303.10798"
    doi: null
  - title: "The structure and entropy of ice and of other crystals with some randomness of atomic arrangement"
    url: "https://doi.org/10.1021/ja01315a102"
    year: 1935
    arxiv: null
    doi: "10.1021/ja01315a102"
  - title: "A combinatorial solution of the two-dimensional Ising model"
    url: "https://doi.org/10.1103/PhysRev.88.1332"
    year: 1952
    arxiv: null
    doi: "10.1103/PhysRev.88.1332"
see: ["1023-an-aperiodic-monotile"]
---

# Exact residual entropy of the monotile artificial spin ice and the sign of Pauling's error

## One-sentence takeaway

Put nanomagnets on the edges of the hat (einstein) tiling and the ground states reduce exactly to a zero-temperature Ising antiferromagnet on a network of corner-sharing triangles. That gives a closed-form Pauling estimate of 0.063360 per magnet and an exact Kac–Ward evaluation of 0.06260(1) k_B, so Pauling is 1.2% too high: the same size as his error for water ice, but the opposite sign.

## Why it's lovely

It brings together three things that rarely meet: the 2023 aperiodic monotile, Pauling's 1935 counting trick for the entropy of ice, and the Kac–Ward determinant of the planar Ising model. Wang et al. had fabricated and simulated the "Einstein artificial spin ice". They found one magnetic excitation caged on every reflected tile (antihat) and estimated the residual entropy at about 0.062 k_B from Monte Carlo, against 0.072 from an independent-cluster estimate, leaving an analytic answer for future work. Batle supplies it. The key reduction is that the two vertices able to carry an antihat's excitation act together as a single not-all-equal constraint. After that every local frequency is exactly computable from the tiling's golden-ratio statistics. Antihats occur with frequency f = (3 − √5)/6 ≈ 0.1273, because hats and antihats come in the ratio φ⁴ : 1. The sign result is the sparkle: for the ice rule Pauling's count is a rigorous lower bound, and the paper shows exactly which loop conditions the monotile network breaks to flip it. For Anoptic, hat tilings are an appealing procedural-texture and level-layout primitive. This shows how to count configurations on them exactly with a determinant instead of sampling.

## Key ideas

- **Reduction.** Ground states of the monotile spin ice are those of a T = 0 Ising antiferromagnet on a planar network of corner-sharing triangles, with one triangle per tile and one more per antihat.
- **Closed Pauling estimate.** (1/10)[ln(3/2) + f ln 6] = 0.063360 per magnet, with f = (3 − √5)/6.
- **Exact count.** Writing each vertex rule as a decorated star turns the ground-state count into a Kac–Ward determinant, evaluated exactly on patches of up to 54,289 tiles. A supertile expansion then gives a bulk value of 0.06260(1) k_B per magnet.
- **Sign of Pauling's error.** Pauling is a lower bound for not-all-equal networks where every magnet group has at most two legs and every high-temperature loop is positive. The monotile network violates both, with every antihat lying on two negative shortest loops.
- **Structure.** The caged excitation takes its doubly degenerate position with probability about 0.64 rather than 2/3, in two bands. Correlations decay exponentially, with a correlation length of 4.2 short edges.

## Caveats

This is a single-author v1, not yet refereed. The model is the nearest-neighbour pair Hamiltonian of Wang et al., not real dipolar arrays. The bulk entropy is extrapolated from finite patches through a supertile expansion, so it is a numerical value with an error bar, not a closed form. I read the abstract, introduction, §2 and the section plan, not the Kac–Ward evaluation or the loop-expansion proofs. The procedural-content bridge is mine.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.06383
- PDF: https://arxiv.org/pdf/2612.06383
- Prior experiment/simulation (Wang et al.): https://arxiv.org/abs/2609.04854
