---
title: "The Willmore conjecture for 2-tori in the n-sphere"
authors:
  - "Ruijie Ni"
  - "Peng Wang"
year: 2026
venue: "arXiv preprint (math.DG)"
arxiv: "2612.14351"
doi: null
source: "https://arxiv.org/abs/2612.14351"
version_reviewed: "v1, 9 Dec 2026 (abstract, introduction and proof outline, Section 2 set-up and Proposition 2.3 criterion, Section 5 tangent-indicatrix argument, proof of Theorem 1.1, Appendix A, AI use declaration, references)"
topics:
  - "willmore-energy"
  - "clifford-torus"
  - "conformal-geometry"
  - "bending-energy"
  - "fourier-analysis"
  - "total-curvature"
  - "ai-assisted-proof"
seed_rank: 2869
seed_batch: "curiosity-2026-12-13"
reviewed: "2026-12-12"
pool: "maths-foundations"
relevance_score: 7
lineage: willmore
cites:
  - title: "The Willmore conjecture for 2-tori in the n-sphere"
    url: "https://arxiv.org/abs/2612.14351"
    year: 2026
    arxiv: "2612.14351"
    doi: null
  - title: "Min-max theory and the Willmore conjecture"
    url: "https://arxiv.org/abs/1202.6036"
    year: 2014
    arxiv: "1202.6036"
    doi: "10.4007/annals.2014.179.2.6"
  - title: "A new conformal invariant and its applications to the Willmore conjecture and the first eigenvalue of compact surfaces"
    url: "https://doi.org/10.1007/BF01399507"
    year: 1982
    arxiv: null
    doi: "10.1007/BF01399507"
see: ["1149-min-max-theory-and-the-willmore-conjecture"]
---

# The Willmore conjecture for 2-tori in the n-sphere

## One-sentence takeaway

Every smoothly immersed torus in Sⁿ, for any 3 ≤ n < ∞, has Willmore energy W = ∫(1 + |H|²) dA ≥ 2π², with equality only for the Clifford torus in a great S³. That extends Marques–Neves (embedded surfaces in S³, card 1149) to immersions in every codimension, the "generalized" Willmore conjecture.

## Why it's lovely

Willmore energy is bending energy: Germain and Poisson's elastic plates, Helfrich's lipid membranes, the shape a closed elastic sheet prefers. Marques and Neves needed Almgren–Pitts min-max theory over a five-parameter family of surfaces to settle the S³ case. This paper takes a disarmingly concrete route. Foliate the flat torus by parallel closed geodesics. Average the (balanced, conformal) immersion along each circle to get a **centre curve** U and an RMS **radius** r with |U|² + r² = 1. Then show that U cannot move fast enough. For moderate conformal moduli that is plain Fourier analysis (Parseval plus a second Fourier coefficient). For long thin tori (b ≥ 10/3) the centre curve is pushed through a spherical exponential map until it becomes the unit tangent of a closed Euclidean curve. Then Fenchel–Borsuk (a closed curve turns through at least 2π) finishes the job. A 1929 curve inequality closes a 1965 surface problem.

For Anoptic, Willmore flow is the standard fairing/smoothing energy in geometry processing and a common cloth/shell bending term. Knowing that the Clifford torus is the unique minimiser in every codimension is a nice sanity anchor for discrete-Willmore test meshes. That framing is mine.

## Key ideas

- **Reduction.** Li–Yau's conformal-area argument already covers reduced modulus b ≤ 1. For b > 1, Proposition 2.3 reduces W > 2π² to a lower bound D > D*(s) on the radius-weighted mean squared speed of the centre curve, against an upper bound from the tangent Gauss map.
- **Three ranges.** 1 < b ≤ 3/2: Parseval plus the second Fourier coefficient of |U₁|², whose modulus measures the difference of squared semiaxes of the first-harmonic ellipse. 3/2 ≤ b ≤ 10/3: a family of quadratic forms. b ≥ 10/3: tangent indicatrix plus Fenchel–Borsuk total curvature and a scalar comparison (Appendix A, closed with AM–GM).
- **Equality.** Rigidity in the b ≤ 1 range comes from the known equality case. For b > 1 the inequality is strict.
- **Spin-off.** The same circle-averaging idea, applied to glide-reflection circles, gives W > 6π for all immersed Klein bottles in Sⁿ (forthcoming), answering a question of Kusner.

## Caveats

This is a 19-page v1 preprint, not yet refereed, and it settles a famous conjecture, so expect scrutiny. The constants (3/2, 10/3, 1139/625) are tight-looking hand estimates, and I did not recheck the Fourier and quadratic-form sections line by line. The authors declare that ChatGPT (GPT-6, 6.1, 6.2) was "used as a part of the authors' regular work flow over the period of several months to develop gradually all the results", and that they checked all AI-assisted content and take responsibility. There is no formalisation. A same-window paper (2612.15986) proves Clifford-torus rigidity among *isometric* immersions in S³, a different statement. The geometry-processing bridge is mine.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.14351
- PDF: https://arxiv.org/pdf/2612.14351
- Marques–Neves 2014 (Ann. of Math.), DOI: https://doi.org/10.4007/annals.2014.179.2.6 (arXiv: https://arxiv.org/abs/1202.6036)
- Li–Yau 1982 (Invent. Math.), DOI: https://doi.org/10.1007/BF01399507
