---
title: "Self-organized cell flows recorded in the microstructure of tooth enamel"
authors:
  - "Pearson W. Miller"
  - "Zongxin Yu"
  - "Mackie C. O'Hara"
year: 2026
venue: "arXiv preprint (nlin.PS)"
arxiv: "2612.04589"
doi: null
source: "https://arxiv.org/abs/2612.04589"
version_reviewed: "v1 (abstract, introduction, Fig. 1, AI disclosure)"
topics:
  - "pattern-formation"
  - "active-matter"
  - "collective-cell-migration"
  - "biomaterials"
  - "hunter-schreger-bands"
seed_rank: 2808
seed_batch: "curiosity-2026-12-05"
reviewed: "2026-12-04"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Self-organized cell flows recorded in the microstructure of tooth enamel"
    url: "https://arxiv.org/abs/2612.04589"
    year: 2026
    arxiv: "2612.04589"
    doi: null
see: []
---

# Self-organized cell flows recorded in the microstructure of tooth enamel

## One-sentence takeaway

The alternating light and dark stripes in mammal tooth enamel (Hunter–Schreger bands) are a fossil record of enamel-making cells flowing in opposite directions in alternating belts. A minimal active-flow model, in which polarity-driven motion competes with spatial coupling, reproduces the bands measured by synchrotron tomography in a lion, a snow leopard, an African wild dog and a gray wolf.

## Why it's lovely

Each enamel rod is literally the track of one ameloblast. A tooth therefore stores years of cell-migration trajectories that can be read off histology. Most collective cell motion is either convergent extension or flocking, where everyone goes one way. Here neighbouring belts slide past each other with no imposed geometry forcing it, and the resulting crossing (decussation) deflects and arrests cracks. That's why the pattern is strongest where chewing loads are highest, and why it tracks diet across mammals. So a self-organized stripe instability is doing structural engineering. For Anoptic or the RTS, it's a gorgeous reference for procedural banded or zigzag materials and lane-forming crowd flows: alternating lanes from a local polarity rule, with no global planner.

## Key ideas

- **Model.** A continuum polarity field for a monolayer moving outward while depositing enamel. In-plane motion follows polarity, and a spatial coupling kernel competes with it. Bands of alternating orientation emerge as the self-organized state (weakly nonlinear analysis in the supplement).
- **Data.** Cell flows were reconstructed from synchrotron tomography of molar enamel from four carnivores, and the model was fitted by PDE-constrained optimization. It reproduces flow direction and large-scale structure.
- **Unification.** The same model qualitatively accounts for straight, zigzag and reoriented band patterns reported across the literature.
- **Microscopic realization.** The supplement gives an interacting-cell model whose noise-free mean-field limit is the continuum equation.

## Caveats

The fit matches flow direction and large-scale structure only, rests on four carnivore specimens, and makes no molecular-level claim. Claude Code wrote and ran the simulation, data-analysis and figure code, checked the analysis and drafted text, with the authors directing and verifying. I read the abstract, introduction, Fig. 1 and the disclosure, not the weakly nonlinear analysis.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.04589
- PDF: https://arxiv.org/pdf/2612.04589
