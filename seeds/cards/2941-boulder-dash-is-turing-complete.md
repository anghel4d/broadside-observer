---
title: "Boulder Dash is Turing-complete"
authors:
  - "Soroush Hajizadeh"
  - "Michael S. Lawrence"
year: 2026
venue: "arXiv preprint (cs.CC), 21 Dec 2026"
arxiv: "2612.35115"
doi: null
source: "https://arxiv.org/abs/2612.35115"
version_reviewed: "v1: abstract, introduction and conclusion; gadget constructions not checked, code not run"
topics:
  - "cellular-automata"
  - "turing-completeness"
  - "games"
  - "rule-110"
seed_rank: 2941
seed_batch: "curiosity-2026-12-23"
reviewed: "2026-12-23"
pool: "engines"
relevance_score: 8
cites: []
see: []
---

# Boulder Dash is Turing-complete

## One-sentence takeaway

Left to run with no player, the 1984 game Boulder Dash can compute anything on an unbounded cave: fireflies, butterflies and brick walls suffice to implement Rule 110.

## Why it's lovely

A fly only ever turns left or right and never changes the cave, yet groups of them behave as gliders, springs and eaters, the toolkit of Conway's Life, hiding in a home-computer game. The bridge (mine): a fixed grid update with two tiny movement rules shows how much emergent behaviour a tile-simulation engine can carry, and why its update rules are part of the semantics.

## Key ideas

- Gliders carry signals, springs release gliders when struck, eaters absorb them, and "fiber" (one fly racing along a wall) beats glider speed limits.
- One Rule 110 cell uses 60 flies and 98 wall squares in about 340 x 80 cave squares.
- A 200-generation run (20,700 cells) and a glider-gun run (488,601 cells) reproduced every Rule 110 value.
- Earlier work showed solving a Boulder Dash level is NP-hard; this is about the cave as a dynamical system.

## Caveats

Universality needs an unbounded cave and no time limit; original caves were 40 x 22. It is inherited from Cook's Rule 110 proof. Unrefereed. The engine bridge is mine.

## Links

- arXiv: https://arxiv.org/abs/2612.35115
- PDF: https://arxiv.org/pdf/2612.35115
- Code and caves: https://github.com/m0s0lawrence/boulderdash-turing
- Video: https://youtu.be/HRq1BEgVNGo
