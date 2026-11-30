---
title: "Nature's simplest perfect strategy"
authors:
  - "Emmanuel Zambrini Cruzeiro"
  - "Adán Cabello"
year: 2026
venue: "arXiv preprint (quant-ph)"
arxiv: "2611.36617"
doi: null
source: "https://arxiv.org/abs/2611.36617"
version_reviewed: "v1"
topics:
  - "nonlocal-games"
  - "magic-square"
  - "quantum-pseudo-telepathy"
  - "kochen-specker"
  - "minimality"
seed_rank: 2768
seed_batch: "curiosity-2026-12-01"
reviewed: "2026-11-30"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Nature's simplest perfect strategy"
    url: "https://arxiv.org/abs/2611.36617"
    year: 2026
    arxiv: "2611.36617"
    doi: null
see: []
---

# Nature's simplest perfect strategy

## One-sentence takeaway

No bipartite quantum correlation in which one party has three measurements with at most three outcomes each can win a nonlocal game with certainty. This holds for any state, POVMs and dimension. The magic-square correlation (three inputs, four outputs) is therefore the simplest bipartite "perfect strategy", proving a 2025 conjecture.

## Why it's lovely

The Mermin–Peres magic square is the most famous quantum party trick: two players who can't talk fill in rows and columns of a 3×3 grid with parities no classical pair can always satisfy, and with shared entanglement they win every time. A superconducting-circuit experiment recently pushed its win rate to 98.30 ± 0.01%. This paper answers the natural minimality question. With two inputs a perfect strategy was already impossible. Now three inputs with three outcomes are ruled out too, so the 3-input, 4-output square is the floor. The proof avoids classifying forbidden patterns. Bob's conditional states give three ternary decompositions of the same density operator, and a support lemma (Q⁰_{a0} + Q¹_{a1} + Q²_{a2} > 2) always yields a deterministic assignment. That works like a pigeonhole on operator supports. For a game-AI reader it's a sharp minimal-gadget result. The smallest game in which coordination without communication beats every classical policy turns out to be exactly the classic puzzle. The bridge is mine, not the paper's.

## Key ideas

- **Theorem 1.** Every finite-dimensional quantum correlation in the scenario (3, m, 3, n), for any finite m and n, admits a deterministic support assignment, so it allows no perfect strategy. By swapping the players, this covers every scenario where either party has at most three inputs with three outputs.
- **Support formulation.** A perfect strategy exists iff no deterministic assignment (α, β) puts positive probability on p(α(x), β(y)|x, y) for all x, y. This is equivalent to full nonlocality and to an all-versus-nothing conflict with EPR.
- **Common-density support lemma.** Alice's three measurements give σ^x_a ⪰ 0 with Σ_a σ^x_a = ρ_B. Their support projectors need not be orthogonal, yet some triple of outcomes has summed support > 2. The proof combines a ternary-ensemble inequality with the equality case of an operator variance identity.
- **Exact, not numerical.** The argument uses functionals and explicit polynomial identities, and no numerical tolerance enters the proof.

## Caveats

This is a v1 preprint, unrefereed. The authors state that ChatGPT (GPT-6 Astra) helped explore and refine candidate arguments and organise the manuscript, and that they verified all claims. The result concerns finite-dimensional correlations. I read the introduction, the main theorem and the support-lemma derivation, not the appendices.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.36617
- PDF: https://arxiv.org/pdf/2611.36617
