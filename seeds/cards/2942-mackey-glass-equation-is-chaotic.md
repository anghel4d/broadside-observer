---
title: "The Mackey-Glass equation is chaotic"
authors:
  - "Olivier Hénot"
  - "Jean-Philippe Lessard"
  - "Jason D. Mireles James"
year: 2026
venue: "arXiv preprint (math.DS), 18 Dec 2026"
arxiv: "2612.30419"
doi: null
source: "https://arxiv.org/abs/2612.30419"
version_reviewed: "v1: abstract, introduction and main theorems; analytic estimates and interval-arithmetic code not checked"
topics:
  - "delay-differential-equations"
  - "chaos"
  - "computer-assisted-proof"
  - "interval-arithmetic"
  - "mathematical-biology"
seed_rank: 2942
seed_batch: "curiosity-2026-12-23"
reviewed: "2026-12-23"
pool: "maths-foundations"
relevance_score: 8
cites: []
see: []
---

# The Mackey-Glass equation is chaotic

## One-sentence takeaway

The 1977 Mackey-Glass model of blood cell production, a textbook picture of chaos in a delay equation supported until now by numerics, is proved chaotic at specific parameters.

## Why it's lovely

One scalar equation with one delay waited half a century for this proof, and the unstable manifold of the periodic orbit used turns out to be a Möbius band. The bridge (mine): a contraction mapping checked in interval arithmetic turns a floating-point simulation into a certificate.

## Key ideas

- Parameters: a = 1, rho = 9.65, tau = 1.827334865141, with b within 2.27e-12 of 2.
- There is a hyperbolic periodic orbit of period 6 tau with one unstable Floquet multiplier below -1.
- A transverse homoclinic orbit to it is obtained as a non-degenerate fixed point of a contraction, verified with interval arithmetic.
- Hale-Lin and Steinlein-Walther then give symbolic dynamics on two symbols.

## Caveats

Proves chaos at one parameter choice, and the conclusion is a semiconjugacy to a shift on a compact invariant set, not that the whole numerical attractor is chaotic. Unrefereed.

## Links

- arXiv: https://arxiv.org/abs/2612.30419
- PDF: https://arxiv.org/pdf/2612.30419
