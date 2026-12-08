---
title: "Building monostable Platonic solids"
authors:
  - "Gergő Almádi"
  - "Gábor Domokos"
year: 2026
venue: "arXiv preprint (math.MG)"
arxiv: "2612.06550"
doi: null
source: "https://arxiv.org/abs/2612.06550"
version_reviewed: "v1, 3 Dec 2026 (full text: background, Table 1, main result, construction details, tipping graphs, references)"
topics:
  - "monostability"
  - "convex-polyhedra"
  - "equilibria"
  - "platonic-solids"
  - "rigid-body-physics"
  - "structural-design"
seed_rank: 2836
seed_batch: "curiosity-2026-12-09"
reviewed: "2026-12-09"
pool: "maths-foundations"
relevance_score: 7
lineage: discrete-geometry
cites:
  - title: "Building monostable Platonic solids"
    url: "https://arxiv.org/abs/2612.06550"
    year: 2026
    arxiv: "2612.06550"
    doi: null
  - title: "What shape is a loaded die?"
    url: "https://doi.org/10.1007/BF03024844"
    year: 1999
    arxiv: null
    doi: "10.1007/BF03024844"
  - title: "Building a monostable tetrahedron"
    url: "https://doi.org/10.1016/j.ijsolstr.2026.114068"
    year: 2026
    arxiv: null
    doi: "10.1016/j.ijsolstr.2026.114068"
  - title: "On equilibria of tetrahedra"
    url: "https://doi.org/10.1007/s00283-023-10294-2"
    year: 2024
    arxiv: null
    doi: "10.1007/s00283-023-10294-2"
  - title: "Balancing polyhedra"
    url: "https://doi.org/10.26493/1855-3974.2120.085"
    year: 2020
    arxiv: null
    doi: "10.26493/1855-3974.2120.085"
  - title: "Stability of polyhedra (Conway and Guy)"
    url: null
    year: 1969
    arxiv: null
    doi: null
see: []
---

# Building monostable Platonic solids

## One-sentence takeaway

Domokos's group built the first physical regular octahedron and icosahedron that can rest on only one face: put down on any other face, they tip, face by face, until they reach it. Dawson and Finbow had proved in 1999 that such loadings exist but called building them physically impossible.

## Why it's lovely

This is the Gömböc group doing what they do best: taking an existence theorem that everyone agreed was unbuildable and building it. The tetrahedron and the cube can never be monostable because none of their dihedral angles is obtuse, so every face is stable whatever the mass distribution. The other three Platonic solids can be monostable, but only with the centre of mass pushed almost onto the boundary. The models are 10 cm carbon-fibre frames with a dense core. The octahedron needs a density ratio of 4128 (tungsten-carbide core in a 1 mm tube) and the icosahedron 442 (aluminium-alloy core in 2 mm rods). The authors describe the physical tipping graphs (faces as nodes, possible tips as edges, everything draining to one face) and show the motion in slow-motion videos. The paper's Table 1 also works as a short history, from Stewart and Goldberg's forgotten 1966 Cornell model through Conway and Guy's 19-face polyhedron to the 2025 monostable tetrahedron. For Anoptic and GRID COMMAND, a tipping graph is exactly the rest-state graph a rigid-body solver should reproduce, which makes these shapes nice adversarial test cases for contact and resting-stability code, and a fun idea for self-righting units or dice.

## Key ideas

- **Stability rule.** A face is a stable equilibrium iff the vertical projection of the centre of mass falls in its interior. A face can tip only across an edge with an obtuse dihedral angle, which rules out the tetrahedron and cube for any density.
- **Minimal density ratio.** From the authors' earlier work, the loading that achieves a desired centre of mass c with the smallest density ratio µ* is binary: one heavy part and one light part separated by a plane through c. Computed values here: µ*(octahedron) = 4128 and µ*(icosahedron) = 442. They cite µ*(dodecahedron) = 36660, obtained analytically in a manuscript in preparation. The dodecahedron was not built.
- **Tipping graphs.** For a face f, signed tipping moments Mᵢ(f) about its edges classify it as stable, simple-choice (one negative edge) or multiple-choice. The physically observed tipping graphs matched those computed for the geometric designs.
- **Solution levels.** A (existence), B (explicit geometry and density), C (a physical model). This paper supplies level C for problem 2(b), the fully constrained Platonic shapes.

## Caveats

This is a short engineering-geometry note, not a new theorem: Dawson and Finbow (1999) already proved existence. The minimal-density algorithm is in a cited manuscript in preparation, not this paper. The tipping graphs need not be unique, so other monostable icosahedra with different graphs may exist. In multiple-choice faces the real path depends on dynamics that the authors ignore. The game-physics bridge is my suggestion.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.06550
- PDF: https://arxiv.org/pdf/2612.06550
- Octahedron tipping video (slow motion): https://youtu.be/vwMS4HuyJtw
- Icosahedron tipping video (slow motion): https://youtu.be/OQ4Zzxq9B2Y
