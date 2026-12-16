---
title: "Turing's Equations are Turing Universal"
authors:
  - "Jordan Cotler"
  - "Julian Rubinfien"
year: 2026
venue: "arXiv preprint (nlin.CD), 11 Dec 2026"
arxiv: "2612.19500"
doi: null
source: "https://arxiv.org/abs/2612.19500"
version_reviewed: "v1 (11 Dec 2026), 7 + 95 pp.: abstract; Sections I-IV of the main text incl. informal Theorem II.1, the error-correcting polynomial computer (Fig. 2) and the compactification and diffusion estimate (IV.1-IV.5); acknowledgements; references. Supplemental Material (precise Theorem S3.12) not read"
topics:
  - "reaction-diffusion"
  - "turing-patterns"
  - "analog-computation"
  - "turing-completeness"
  - "polynomial-odes"
  - "undecidability"
  - "error-correction"
seed_rank: 2903
seed_batch: "curiosity-2026-12-17"
reviewed: "2026-12-16"
pool: "maths-foundations"
relevance_score: 8
lineage: foundations-of-computing
cites:
  - title: "The chemical basis of morphogenesis"
    url: "https://doi.org/10.1098/rstb.1952.0012"
    year: 1952
    arxiv: null
    doi: "10.1098/rstb.1952.0012"
  - title: "Computability with polynomial differential equations"
    url: "https://doi.org/10.1016/j.aam.2007.02.003"
    year: 2008
    arxiv: null
    doi: "10.1016/j.aam.2007.02.003"
  - title: "Computational Dynamical Systems"
    url: "https://arxiv.org/abs/2409.12179"
    year: 2024
    arxiv: "2409.12179"
    doi: null
see:
  - "521-the-chemical-basis-of-morphogenesis"
  - "546-theory-of-self-reproducing-automata"
  - "2231-universal-computation-in-forced-navierstokes-flows"
  - "2261-a-repeating-sequence-of-simple-rules-creates-a-universal-computer"
---

# Turing's Equations are Turing Universal

## One-sentence takeaway

A single reaction-diffusion system, with finitely many chemical concentrations and one fixed polynomial reaction law, can simulate any Turing machine from spatially uniform starting concentrations, robustly against perturbations of the initial profile and against persistent incompressible stirring, so Turing's 1952 morphogenesis equations can run Turing's 1936-37 machine.

## Why it's lovely

It is a perfect title and a real theorem. Turing invented both objects, and here one robustly contains the other. The twist is that space is not used to compute at all. Earlier universal reaction-diffusion media carry signals in waves and collisions. Here diffusion's only job is to erase spatial structure fast enough that the spatial average behaves like an ODE computer. The authors bound the fluctuation energy by the Poincaré inequality: (1/2) d/dt ‖w‖² ≤ −(λ₁ − εL_F)‖w‖², so slow enough reactions keep the field almost homogeneous whatever the stirring does.

The ODE computer has its own lovely engineering. Its registers are kept honest by σ(x) = x − 0.2 sin(2πx), which pulls a value within 1/4 of an integer back toward it, since |σ(x) − n| ≤ (0.4π − 1)|x − n|. An internal clock alternates "compute and write" with "hold and copy" half-cycles, and auxiliary oscillators are reset each cycle. The authors frame this explicitly with von Neumann's self-reproducing automata (card 546): each cycle must compute the next configuration and also rebuild the machinery that computes it. To fit an unbounded tape into bounded concentrations, the state is mapped onto a hemisphere, Z ↦ (Z, 1)/√(1 + |Z|²), and time is slowed near the equator. For Anoptic, the bridge (mine) is that a GPU reaction-diffusion shader is, in principle, a general-purpose computer, and that the error-correcting clocked design is a nice pattern for any long-running lockstep simulation that must not drift.

## Key ideas

- **Theorem II.1 (informal).** For a fixed Turing machine M, side length L and accuracy 0 < η < 1/4, there are finitely many concentration fields and a polynomial reaction law F, independent of the input, such that from an L∞ neighbourhood of the homogeneous encoding of any configuration the system simulates every step of M to accuracy η. Concentrations stay positive and uniformly bounded. The same neighbourhood works under any admissible incompressible stirring. Taking M universal gives one fixed system that runs any program.
- **Undecidability.** Reaching a fixed region defined by strict affine inequalities on spatial averages is undecidable, even from homogeneous initial conditions.
- **Encoding.** The tape is two base-10 integers (left of the head; head and right) plus an integer for the state, following Graça, Campagnolo and Buescu. Head moves and writes are arithmetic, so the number of variables does not grow with the tape.
- **Robust to forcing.** The authors' polynomial computer tolerates persistent bounded forcing in every variable, including the auxiliary variables introduced to make analytic dynamics polynomial. The prior analytic construction did not control those.
- **Decoding.** Encoder and decoder are linear-time in the real-arithmetic model of Cotler and Rezchikov. The decoder needs only spatial averages.

## Caveats

- I read the main text and the informal theorem. The precise statement (Theorem S3.12) and the 95-page supplement were not checked.
- The paper says it does not give a bound on the physical time needed to simulate a given number of steps, and does not claim robustness to persistent additive forcing of the concentration fields.
- This is existence mathematics: the reaction law is a constructed polynomial, not a known chemistry.
- The acknowledgements state that ChatGPT was used as a research aid to find errors, work through intermediate steps and suggest edits, with all AI-assisted derivations independently checked by the authors.

## Links

- arXiv: https://arxiv.org/abs/2612.19500
- PDF: https://arxiv.org/pdf/2612.19500
- Turing 1952, DOI: https://doi.org/10.1098/rstb.1952.0012
- Graça–Campagnolo–Buescu 2008, DOI: https://doi.org/10.1016/j.aam.2007.02.003
- Cotler–Rezchikov, Computational Dynamical Systems: https://arxiv.org/abs/2409.12179
