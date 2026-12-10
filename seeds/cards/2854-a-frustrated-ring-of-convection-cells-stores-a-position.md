---
title: "A frustrated ring of convection cells in water stores a position and computes with it"
authors:
  - "Vladimir A. Baulin"
year: 2026
venue: "arXiv preprint (physics.flu-dyn)"
arxiv: "2612.13927"
doi: null
source: "https://arxiv.org/abs/2612.13927"
version_reviewed: "v1, 8 Dec 2026 (main text §§I–VIII and XIII discussion, use-of-AI and data statements, skim of supplementary tables)"
topics:
  - "rayleigh-benard-convection"
  - "memory-in-matter"
  - "geometric-frustration"
  - "physical-computing"
  - "bifurcations"
  - "lorenz-model"
seed_rank: 2854
seed_batch: "curiosity-2026-12-11"
reviewed: "2026-12-10"
pool: "maths-foundations"
relevance_score: 8
lineage: physical-computing
cites:
  - title: "A frustrated ring of convection cells in water stores a position and computes with it"
    url: "https://arxiv.org/abs/2612.13927"
    year: 2026
    arxiv: "2612.13927"
    doi: null
  - title: "Memory formation in matter"
    url: "https://doi.org/10.1103/RevModPhys.91.035002"
    year: 2019
    arxiv: null
    doi: "10.1103/RevModPhys.91.035002"
  - title: "Deterministic nonperiodic flow"
    url: "https://doi.org/10.1175/1520-0469(1963)020<0130:DNF>2.0.CO;2"
    year: 1963
    arxiv: null
    doi: "10.1175/1520-0469(1963)020<0130:DNF>2.0.CO;2"
see: []
---

# A frustrated ring of convection cells in water stores a position and computes with it

## One-sentence takeaway

Take a ring-shaped trough of water heated from below and split it into an odd number N of cells with partitions that block flow but conduct heat. Neighbouring convection rolls prefer to turn in opposite senses, so the odd ring must contain exactly one "frustrated" partition between rolls turning alike. Its position, together with the overall sense, stores one of 2N states. In simulation, a weak thermal bias at onset writes that state, stronger heating protects it, and cooling erases it. Far above onset, a heating cycle that doubles as clock and power supply can shift the defect one cell or make the ring count cycles modulo 2N.

## Why it's lovely

It is an antiferromagnet on an odd cycle, built out of soup. Each cell is a Lorenz-style thermal vortex that stores one bit (its sense of rotation, picked by a tiny asymmetry as heating crosses onset). Coupling odd-many of them makes the *defect*, not any single cell, the stored variable, and no single cell carries it. The heating cycle plays the role of the pump in a parametron, the 1950s computer in which the pump modulation was both power and clock. The paper even says how to read the memory without seeing the flow: the frustrated partition carries about twenty times more heat than the others, roughly a 0.1 K difference across its faces, so a pair of thermocouples per partition gives the position.

For ano and GRID COMMAND it is a tidy model of a state machine whose state is a *topological defect* rather than a register: writes happen only during a transition window, and order matters. Two sequences of the same signals in different orders leave the defect in different places and reverse the later heat-loss imbalance, a physical non-commutativity. It would make a lovely puzzle mechanic; that suggestion is mine.

## Key ideas

- **Cell model.** Each cell has three modes (circulation x, horizontal temperature difference y, profile distortion z), Saltzman–Lorenz style, coupled through partition conductance c: ẏᵢ = R xᵢ − xᵢzᵢ − yᵢ − c(2yᵢ + yᵢ₋₁ + yᵢ₊₁) + hᵢ(t). Mirror pairs (yᵢ₊₁ = −yᵢ) feel no coupling, so they start convecting first.
- **Frustration.** The rest-state coupling matrix 2·𝟙 + A (A the ring adjacency) has eigenvalues 2 + 2cos(2πm/N). On an odd ring the first pattern to start leaves exactly one partition between like-turning rolls, with 2N preferred phases. Direct 2D Boussinesq simulations for water (Pr = 7, glass partitions) of rings of three and five cells settle with exactly one such partition in every run.
- **Write, protect, erase.** Write probability follows a closed law in bias, noise and sweep rate. In 3D a warm spot of 10⁻⁴ ΔT, a fraction of a millikelvin, wrote the position in every run. Spots up to 100× stronger applied during storage leave no trace, and dropping below onset erases the record.
- **Compute.** Far above onset (around 13× onset in 2D) the defect has two stable forms. Cycling between them passes two bifurcations where small signals decide, which moves the defect ±1 cell or makes the ring count. In 3D the single-roll junction persists to at least 24× onset, beyond the onset of time-dependent flow, so in a 3D trough the ring stores and rewrites a position, but computing with it needs rolls that stay two-dimensional up to the change of form.

## Caveats

Everything is simulation plus the cell model; no laboratory ring has been built yet. Section XII sketches a device: nine cells 5 mm deep with 0.4 mm glass partitions, onset near 2.2 K, and a write plus settling of about half an hour. Its noise is a numerical forcing, not calibrated to real thermal fluctuations. Claude was used to write simulation and analysis code, run simulations, prepare figures and edit, and the author states he checked the results. It is a single-author preprint. The puzzle-mechanic and ano framings are mine.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.13927
- PDF: https://arxiv.org/pdf/2612.13927
- Simulation and construction software (Zenodo): https://doi.org/10.5281/zenodo.23965343
