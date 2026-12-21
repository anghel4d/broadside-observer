---
title: "A Simple and Robust Mutation Strategy for the Metropolis Light Transport Algorithm"
authors:
  - "Csaba Kelemen"
  - "László Szirmay-Kalos"
  - "György Antal"
  - "Ferenc Csonka"
year: 2002
venue: "Computer Graphics Forum 21(3) (Eurographics 2002), pp. 531–540"
arxiv: null
doi: "10.1111/1467-8659.t01-1-00703"
source: "https://cg.iit.bme.hu/~szirmay/paper50_electronic.pdf"
version_reviewed: "BME IIT author PDF (11 pages), read in full: introduction (local and multiple importance sampling, Metropolis light transport), finding a good space for mutations (primary sample space), large steps, lazy evaluation in the infinite-dimensional cube, utilization of rejected and large-step samples, implementation details (PrimarySample/Mutate pseudocode), evaluation on complex scenes and conclusions"
topics:
  - "metropolis-light-transport"
  - "primary-sample-space"
  - "global-illumination"
  - "monte-carlo"
  - "multiple-importance-sampling"
  - "path-tracing"
seed_rank: 2926
seed_batch: "archive-2026-12-22"
reviewed: "2026-12-22"
pool: "graphics"
relevance_score: 9
lineage: light-transport
cites:
  - title: "Metropolis Light Transport"
    url: "https://doi.org/10.1145/258734.258775"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258775"
  - title: "The Rendering Equation"
    url: "https://doi.org/10.1145/15886.15902"
    year: 1986
    arxiv: null
    doi: "10.1145/15886.15902"
  - title: "Metropolis Light Transport for Participating Media"
    url: "https://doi.org/10.1007/978-3-7091-6303-0_2"
    year: 2000
    arxiv: null
    doi: "10.1007/978-3-7091-6303-0_2"
see:
  - "372-metropolis-light-transport"
  - "376-bidirectional-estimators-for-light-transport"
  - "1376-generalized-resampled-importance-sampling-foundations-of-restir"
---

# A Simple and Robust Mutation Strategy for the Metropolis Light Transport Algorithm

## One-sentence takeaway

Primary Sample Space MLT (PSSMLT) runs the Metropolis sampler not on light paths but on the unit hypercube of random numbers that an existing random-walk renderer consumes, mixing small exponential perturbations with independent "large steps" weighted by multiple importance sampling, so any path tracer becomes a Metropolis renderer by swapping its random number generator and its contribution weighting.

## Why it matters here

Veach and Guibas' MLT (372) is powerful but famously hard to implement because its mutations live in path space. This paper is the practical counterweight that made Metropolis sampling a drop-in: in my reading it is the cleanest pattern for adding a Markov-chain "explore bright, hard-to-find paths" layer on top of Anoptic's reference path tracer without rewriting its sampling code, which is exactly the separation-of-concerns style (sampler vs. path construction) the engine wants. It also sits upstream of the resampling family that ReSTIR formalizes (1376). These engine bridges are mine, not the paper's.

## Key ideas

- **Mutate in the primary sample space.** A light path is `z = S(u)` for a point `u` in the unit cube of pseudo-random numbers. Perturbing `u` instead of `z` makes the integrand flatter when the underlying random walk already importance-samples, raising acceptance probability and lowering sample correlation.
- **Large steps.** With some probability a tentative sample is drawn independently and uniformly. The paper credits these steps with three benefits: they guarantee ergodicity (light-carrying "islands" stay reachable), they reduce start-up bias (an accepted large step restarts the chain), and their known density enables MIS reuse. The evaluation reports an optimal large-step probability of about 0.5.
- **MIS combination with a classic random walk.** Rejected and large-step samples are both contributed, weighted with multiple importance sampling, so the combined estimator behaves like Metropolis in bright regions and like the plain random walk in dark ones.
- **Lazy evaluation in an infinite-dimensional cube.** Each coordinate carries a `modify` time stamp; coordinates first needed by a longer path are initialized at the last accepted large step and then replay the pending accepted mutations. A stack of index–coordinate pairs restores state on rejection.
- **Concrete mutation kernel.** `Mutate` perturbs a coordinate by `dv = s2·exp(-log(s2/s1)·U)` with `s1 = 1/1024`, `s2 = 1/64`, wrapping around in [0,1]. For bidirectional path tracing, odd and even coordinates feed the eye and light subpaths separately so Russian roulette length changes do not cause big jumps in path space, and the scalar contribution is the maximum luminance over the elementary paths.
- **Evaluation.** Error-vs-time curves (RMS and perceptual) against original path-space MLT, and comparisons with plain bidirectional path tracing on a ~300K-triangle Buddha/mirror scene (0.2 ms per mutation on a Pentium III 1 GHz, 25 mutations per pixel) and an 80-triangle "disco lights" scene (256 mutations per pixel).

## Caveats

Primary-space mutations only perturb locally if the underlying sampler maps nearby `u` to nearby paths; caustic-heavy or strongly specular transport may still need path-space mutations, which this method gives up. The evaluation is small (a handful of scenes, 2002 hardware, figures rather than broad tables) and the large-step probability is a tuned constant. MLT-style chains also give correlated, temporally unstable noise, a poor fit for real-time frames.

## Links

- Author PDF (BME IIT, as read): https://cg.iit.bme.hu/~szirmay/paper50_electronic.pdf
- DOI: https://doi.org/10.1111/1467-8659.t01-1-00703
