---
title: "How Sharply Should a Runner Turn? Optimal Control, a Speed Limit, and a Hanging Chain"
authors:
  - "Hassan Saoud"
  - "Wassim Daher"
year: 2026
venue: "arXiv preprint (math.OC), teaching article"
arxiv: "2612.14869"
doi: null
source: "https://arxiv.org/abs/2612.14869"
version_reviewed: "v1, 9 Dec 2026 (abstract, §1 introduction, §2 sweeping-process model, §§3–4 chain picture, 60° rule and dual certificate, acknowledgments, references)"
topics:
  - "optimal-control"
  - "state-constraints"
  - "sweeping-process"
  - "dubins-vehicle"
  - "catenary"
  - "sports-motion-models"
  - "unit-steering"
seed_rank: 2855
seed_batch: "curiosity-2026-12-11"
reviewed: "2026-12-10"
pool: "game-ai"
relevance_score: 7
lineage: crowd-steering
cites:
  - title: "How Sharply Should a Runner Turn? Optimal Control, a Speed Limit, and a Hanging Chain"
    url: "https://arxiv.org/abs/2612.14869"
    year: 2026
    arxiv: "2612.14869"
    doi: null
  - title: "The Reach of a Runner with a Speed Limit: Optimal Turning, Minimum Time, and Who Reaches the Ball First"
    url: "https://arxiv.org/abs/2612.09696"
    year: 2026
    arxiv: "2612.09696"
    doi: null
  - title: "A theory of competitive running"
    url: "https://doi.org/10.1063/1.3128231"
    year: 1973
    arxiv: null
    doi: "10.1063/1.3128231"
  - title: "On curves of minimal length with a constraint on average curvature, and with prescribed initial and terminal positions and tangents"
    url: "https://doi.org/10.2307/2372560"
    year: 1957
    arxiv: null
    doi: "10.2307/2372560"
see: []
---

# How Sharply Should a Runner Turn? Optimal Control, a Speed Limit, and a Hanging Chain

## One-sentence takeaway

A runner at top speed who wants to get as far as possible in a new direction should keep his speed and curve along the speed limit only if the turn is at most 60°. The reason is that the optimal *velocity path* is a heavy chain lying in a circular cup whose wall is the speed limit, and a wall can push but cannot pull. A naive straight-cut estimate would say 70.5°, and drag lowers both of the paper's thresholds (60° and 90°) to 23.1° and 31.8° for its example player.

## Why it's lovely

The model is minimal: bounded push |u| ≤ α, linear drag β, speed cap s. The key move is to forget position entirely, because progress along the target direction e is just the area under ⟨e, v(t)⟩. So the whole problem lives in the velocity disc, and there the state-constraint multiplier becomes the wall's push and the costate becomes the chain's tension. Lemma 4.1 is five short steps of statics, ending with N = q(2cos θ − 1) ≥ 0 iff θ ≤ 60°. A dual certificate (a price of velocity λ and a price of the speed limit η) turns the picture into a proof by integration by parts, and bending the chain off the wall proves the converse.

For GRID COMMAND this is unit steering with a speed cap, which is exactly what RTS units and crowd agents have. "Slide along max speed for turns up to a threshold, otherwise brake and cut inside" is a cheap, *provably right* heuristic in this model. It extends the Dubins-vehicle picture (constant speed, bounded curvature) to agents that can trade speed for curvature, and the "who reaches the ball first" sequel is a dominant-region / pitch-control question in the same vein. That game bridge is mine; the paper is about football players.

## Key ideas

- **Law of the runner.** v̇ + βv + N_K(v) ∋ u with |u| ≤ α, K = B(0, s), and N_K the normal cone of the speed disc: a controlled Moreau sweeping process. The operator βI + N_K is maximal monotone, which gives existence, uniqueness and contraction.
- **Progress = area.** ⟨e, p(t) − p₀⟩ = ∫₀ᵗ ⟨e, v⟩ dτ, so optimal turning is a problem about the velocity path inside K.
- **60° rule (Theorem 4.2, β = 0).** Starting at top speed with heading angle φ: if φ ≤ 60°, sliding along the speed limit until v ∥ e and then running straight is the unique optimum for every horizon t ≥ φ/ω (ω = α/s). If φ > 60°, it is not optimal, and the best runner first cuts inside, which means slowing down.
- **Horizon dependence (Theorem 7.1).** Without drag: slide at every horizon when φ ≤ 60°, slide only up to an explicit time when 60° < φ < 90°, and leave the speed limit at once when φ ≥ 90°. Example player: s = 8.5 m/s, α = 7 m/s², β = 0.7 s⁻¹. For a 90° turn, the best turn is 3.1 m further along the target after 6 s than curving at top speed.
- **Uncertain arrival.** With a constant hazard for the ball's arrival, a runner who doesn't know when it comes should keep his speed in sharper turns. With other arrival laws this can fail even at the same mean (Exercise 10.22).

## Caveats

This is a teaching article built on the authors' research paper (2612.09696, screened but not kept by an earlier radar pass). The drag case and several results are proved there or in the instructor's guide, not in this text. It is a point-mass model with no biomechanics, fatigue or footing, and has not been validated on tracking data here. The authors used Claude Opus 5.5 to help edit the text, check the numerics and build the Python code. I read §§1–4 closely and skimmed the rest.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.14869
- PDF: https://arxiv.org/pdf/2612.14869
- Companion research paper: https://arxiv.org/abs/2612.09696
