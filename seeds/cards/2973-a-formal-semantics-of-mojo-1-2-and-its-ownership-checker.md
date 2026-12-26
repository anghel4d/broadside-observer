---
title: "A Formal Semantics of Mojo 1.2 and Its Ownership Checker"
authors:
  - "Mark Utting"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.39998"
doi: null
source: "https://arxiv.org/abs/2612.39998"
version_reviewed: "arXiv v1 HTML. Abstract, introduction, contributions, differential-testing differences, conclusion and acknowledgements"
topics:
  - "region-memory-capabilities"
  - "ownership"
  - "formal-semantics"
  - "isabelle-hol"
  - "asap-destruction"
seed_rank: 2973
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "languages"
relevance_score: 8
---

# A Formal Semantics of Mojo 1.2 and Its Ownership Checker

## One-sentence takeaway

An Isabelle/HOL formalization of Mojo 1.2's ownership system on a subset called micro-Mojo gives an executable semantics, a flow-sensitive ownership and type checker and an ASAP destructor-insertion pass, proves that checked programs never fail with an ownership or type error, and checks the model against the real compiler on 76 programs.

## Why it matters here

Ownership, origins and destroy-after-last-use are close to the region and capability questions for engine memory and for ano. The method is also a template: formalize the checker, prove it sound, then use the compiler as an oracle through differential testing to find where the model and the implementation diverge.

## Key ideas

- Mojo has no garbage collector: every value has a single owner; functions declare argument conventions (read, mut, var, ref, out, deinit), references carry a static origin, and values are destroyed right after their last use rather than at scope end.
- micro-Mojo has a clocked definitional big-step interpreter with explicit errors, a flow-sensitive ownership and type checker, and an ASAP destructor-insertion pass.
- A translator from Mojo source to Isabelle/HOL rejects programs outside the subset with an explanation, and generated theories evaluate 76 programs together with the behaviour Mojo 1.2.0 showed.
- The model agreed with the compiler on all but two programs, which expose a documented gap (fields inside `__deinit__` are each destroyed ASAP, unused ones before the body).
- Differential testing exposed two further differences that were closed, one by fixing the model (an unused `var` parameter is destroyed on callee entry) and one by narrowing the subset.
- The acknowledgements say the development itself was carried out by Claude, with the human author setting goals and design decisions.

## Caveats

- Only a subset of Mojo is modeled; pointers with origins, traits, generics, `raises`, short-circuit operators and block scoping with shadowing are future work or excluded.
- The Isabelle/HOL test asserts only that the checker rejects a bad program, not that it does so for the same reason as Mojo.
- The field-wise `__deinit__` divergence is documented, not fixed.

## Links

- Abstract: https://arxiv.org/abs/2612.39998
- HTML: https://arxiv.org/html/2612.39998
- PDF: https://arxiv.org/pdf/2612.39998
