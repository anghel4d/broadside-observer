---
title: "Feel the swirl: how whisker bending signals encode vortices for underwater perception"
authors:
  - "Biao Geng"
  - "Sandhya Vaidyanathan"
  - "Samuel Scheinbach"
  - "Jessica Shang"
  - "Qian Xue"
  - "Xudong Zheng"
year: 2026
venue: "arXiv preprint (physics.flu-dyn)"
arxiv: "2612.15318"
doi: null
source: "https://arxiv.org/abs/2612.15318"
version_reviewed: "v1, 9 Dec 2026 (abstract, introduction, vortex-encoding and event-extraction results, perception results, conclusions, AI statement)"
topics:
  - "seal-whiskers"
  - "hydrodynamic-sensing"
  - "vortex-streets"
  - "bio-inspired-sensors"
  - "event-based-perception"
  - "fluid-structure-interaction"
seed_rank: 2856
seed_batch: "curiosity-2026-12-11"
reviewed: "2026-12-10"
pool: "game-ai"
relevance_score: 6
lineage: bio-inspired-sensing
cites:
  - title: "Feel the swirl: how whisker bending signals encode vortices for underwater perception"
    url: "https://arxiv.org/abs/2612.15318"
    year: 2026
    arxiv: "2612.15318"
    doi: null
  - title: "Hydrodynamic trail-following in harbor seals (Phoca vitulina)"
    url: "https://doi.org/10.1126/science.1060514"
    year: 2001
    arxiv: null
    doi: "10.1126/science.1060514"
see: []
---

# Feel the swirl: how whisker bending signals encode vortices for underwater perception

## One-sentence takeaway

A blindfolded harbour seal can follow the wake of an object that passed seconds earlier. This paper shows the mechanism that makes it decodable: each passing vortex bends a compliant, undulated whisker in a stereotyped lift/drag waveform whose shape gives away the vortex's rotation, core radius, circulation and passing side. A causal algorithm turns nine-whisker array signals into discrete "vortex events", and a small recurrent model reads those events to detect and locate one or two unseen upstream bodies. On physical sensors it reached 0.91 presence accuracy and about 10 mm cross-stream localisation.

## Why it's lovely

The biology is gorgeous. The whisker's flattened, wavy shaft suppresses its *own* vortex-induced vibration, so it becomes a quiet antenna for other bodies' vortices. Because lift follows the local angle of attack, the bending signal is close to a direct trace of the transverse velocity profile of a Lamb–Oseen vortex sweeping past. Theory, one-way-coupled 3D simulations and physical sensors in a water channel all show the same waveform. That is the paper's argument that the encoding comes from mechanics, not from dataset correlations.

The bridge for Broadside is the architecture, and it is my framing. Dense, noisy multichannel signals are compressed into sparse, physically meaningful *events*, and only then integrated over time by a small GRU. That is a clean pattern for game-AI perception in GRID COMMAND: units that "hear" or "feel" wakes, footsteps or projectiles as discrete events with properties, instead of reading the raw world state. It is also a reminder that presence comes before identity. In simulation the model knew *something* was upstream (0.70 at 0.5 s) long before it knew its shape (0.34).

## Key ideas

- **Setup.** Wakes from one or two cylinders with circular, square or triangular cross-sections pass a staggered nine-sensor biomimetic whisker array with 17 mm pitch. In simulation the virtual array sat at nearly 2,000 downstream locations on a 10 mm grid, with six-second records. Physically, 21 flow configurations × 33 array placements.
- **Encoding.** Vortex rotation, core radius, circulation and passing side produce distinct lift and drag features. The time delay between upstream and downstream sensors gives the convection speed.
- **Events, then memory.** Each event is embedded as a learned 64-dim vector and fed to a GRU (state width 96), with two output heads (one per possible object) for presence, shape and position. Training truncates event lists at random fractions so the model predicts at any time and refines as vortices arrive.
- **Numbers (simulation test set).** Presence/shape accuracy 0.70/0.34 after 0.5 s, 0.83/0.49 after 1 s, 0.94/0.83 after 6 s, with expected calibration error 0.003. Most shape errors confuse circles with triangles, whose wakes look alike under the tested conditions.
- **Biology question left open.** The same encoding should exist in a real whisker's bending, but whether seals use it has not been tested.

## Caveats

The scope is narrow: one or two bluff bodies, three shapes, one frontal width and a single flow speed. The simulations are one-way coupled, so whiskers do not disturb the flow, although the physical sensors include that feedback. The sensors are biomimetic, not seal tissue. Claude Code was used to develop analysis and visualisation code, and the authors state that they reviewed and verified all AI-assisted output. The game-AI framing is mine.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.15318
- PDF: https://arxiv.org/pdf/2612.15318
- Dehnhardt et al., harbour-seal trail following (Science 2001), DOI: https://doi.org/10.1126/science.1060514
