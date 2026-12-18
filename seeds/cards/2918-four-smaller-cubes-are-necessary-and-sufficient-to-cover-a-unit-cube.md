---
title: "Four Smaller Cubes Are Necessary and Sufficient to Cover a Unit Cube"
authors:
  - "Wentao Long"
year: 2026
venue: "arXiv preprint (math.MG), 16 Dec 2026"
arxiv: "2612.26604"
doi: null
source: "https://arxiv.org/abs/2612.26604"
version_reviewed: "v1 (16 Dec 2026), 53 pp.: abstract; Section 1 (Theorem 1, history, proof strategy); the construction sketch; the outline of the lower-bound argument; the final proof of Theorem 1; references. Appendices (finite case enumeration, Bernstein certificates, ancillary checkers) skimmed only"
topics:
  - "covering-problems"
  - "cube-covering-conjecture"
  - "discrete-geometry"
  - "bernstein-certificates"
  - "computer-assisted-proof"
seed_rank: 2918
seed_batch: "curiosity-2026-12-19"
reviewed: "2026-12-18"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Selected open problems in discrete geometry and optimization"
    url: "https://doi.org/10.1007/978-3-319-00200-2_18"
    year: 2013
    arxiv: null
    doi: "10.1007/978-3-319-00200-2_18"
  - title: "Covering a square by congruent squares"
    url: "https://arxiv.org/abs/2601.16535"
    year: 2026
    arxiv: "2601.16535"
    doi: null
see: []
---

# Four Smaller Cubes Are Necessary and Sufficient to Cover a Unit Cube

## One-sentence takeaway

Three cubes of side strictly less than one cannot cover the unit cube in ℝ³ even if each is rotated independently, while four can, so the covering number is q(3) = 4, the d = 3 case of the conjecture that q(d) = d + 1.

## Why it's lovely

It is a child's question: can you wrap a cube using fewer, smaller cubes? Axis-parallel, eight are needed. Let them tilt and things get strange: one smaller cube can swallow an entire unit face, and three smaller cubes can cover all twelve edges of the unit cube at once, but, the paper proves, never the solid. Kuperberg and Fejes Tóth posed it at Oberwolfach in 1997 with the easy bound q(d) ≤ d + 1, and the conjectured answer is d + 1, so for three dimensions the guess is now a theorem.

The proof has a satisfying shape. A parity argument forces a point on each face where all three kinds of transition between the cubes meet; geometric inequalities then collapse the continuum of rotations to thirteen cases, in each of which the cubes' common "width" is exactly one in the coordinate frame; and to rule out a strict improvement the author factors the width inequalities near coordinate frames and certifies them with integer Bernstein-coefficient certificates anyone can re-run. The bridge (mine): rotated-box coverage is the bounding-volume problem in disguise, how few oriented boxes can enclose a shape.

## Key ideas

- **Theorem 1.** q(3) = 4, where q(d) is the least number of cubes a + R[0, ℓ]^d, with R orthogonal and 0 < ℓ < 1 (each cube with its own rotation and translation), whose union contains [0, 1]^d.
- **Upper bound made explicit.** A rational four-cube cover is given in the paper (the construction uses explicit rational coordinates, e.g. L = 15999999/16000001 appears in its tables).
- **Edges are easier than the solid.** Proposition B.3: the minimum number of small cubes covering all twelve edges is three, so the obstruction is genuinely about the interior.
- **Parity forces common points.** If three small cubes cover C then A ∩ B ∩ D ∩ int(C) is nonempty (Proposition B.4), and each face has a point whose neighbourhood sees all three transitions.
- **Finite case analysis.** The problem reduces to an exact finite list of systems of strict inequalities (thirteen cases), then to Bernstein-coefficient sign tests (Proposition 4), with integer certificates and programs in the ancillary files to reproduce the search.
- **Equivalent forms.** Covering the unit cube by small cubes is the same as asking how many unit cubes cover some larger cube (Kuperberg's formulation); the paper cites Dósa–Lángi–Tuza (arXiv:2601.16535) for the d + 1 conjecture.

## Caveats

- A single-author, 53-page preprint, not refereed, and a computer-assisted proof: correctness depends on the finite enumeration and on the integer certificates, which I did not run. I read the introduction, the outline and the end of the proof, and skimmed the appendices.
- Only d = 3 is proved. The general conjecture q(d) = d + 1 remains open for d ≥ 4. The paper's own statement is that it settles "the three-dimensional case of the cube covering conjecture".
- I found no AI-use statement in the text I searched (no mention of language models), so I make no claim about the proof's provenance either way.
- The oriented-bounding-box remark in "Why it's lovely" is my analogy, not a claim of the paper.

## Links

- arXiv: https://arxiv.org/abs/2612.26604
- PDF: https://arxiv.org/pdf/2612.26604
- Bezdek–Deza–Ye, Selected open problems (Question 7), DOI: https://doi.org/10.1007/978-3-319-00200-2_18
- Dósa–Lángi–Tuza, Covering a square by congruent squares: https://arxiv.org/abs/2601.16535
