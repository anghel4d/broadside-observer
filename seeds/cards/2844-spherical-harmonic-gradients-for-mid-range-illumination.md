---
title: "Spherical Harmonic Gradients for Mid-Range Illumination"
authors:
  - "Thomas Annen"
  - "Jan Kautz"
  - "Frédo Durand"
  - "Hans-Peter Seidel"
year: 2004
venue: "Eurographics Symposium on Rendering 2004 (Rendering Techniques), 331–336"
arxiv: null
doi: "10.2312/EGWR/EGSR04/331-336"
source: "https://diglib.eg.org/bitstreams/b4a9c8ec-f3ac-4814-9306-3eb6f12fa046/download"
version_reviewed: "Eurographics Digital Library PDF (6 pages), read in full: the SH shading review (3), the surface-integral gradient derivation (4, Eqs. 5–12), extrapolation (5), gradient-weighted interpolation (6), results and discussion (7, Table 1, Figures 4–8) and the conclusions"
topics:
  - "spherical-harmonics"
  - "precomputed-radiance-transfer"
  - "irradiance-gradients"
  - "taylor-expansion"
  - "light-probes"
  - "near-field-lighting"
  - "probe-interpolation"
seed_rank: 2844
seed_batch: "archive-2026-12-10"
reviewed: "2026-12-10"
pool: "graphics"
relevance_score: 8
lineage: radiance-cascades
cites:
  - title: "Precomputed Radiance Transfer for Real-Time Rendering in Dynamic, Low-Frequency Lighting Environments"
    url: "https://doi.org/10.1145/566570.566612"
    year: 2002
    arxiv: null
    doi: "10.1145/566570.566612"
  - title: "The Irradiance Volume"
    url: "https://doi.org/10.1109/38.656788"
    year: 1998
    arxiv: null
    doi: "10.1109/38.656788"
  - title: "An Efficient Representation for Irradiance Environment Maps"
    url: "https://doi.org/10.1145/383259.383317"
    year: 2001
    arxiv: null
    doi: "10.1145/383259.383317"
  - title: "The Irradiance Jacobian for Partially Occluded Polyhedral Sources"
    url: "https://doi.org/10.1145/192161.192250"
    year: 1994
    arxiv: null
    doi: "10.1145/192161.192250"
  - title: "Irradiance Gradients"
    url: null
    year: 1992
    arxiv: null
    doi: null
see:
  - "366-precomputed-radiance-transfer"
  - "451-the-irradiance-volume"
  - "367-an-efficient-representation-for-irradiance-environment-maps"
---

# Spherical Harmonic Gradients for Mid-Range Illumination

## One-sentence takeaway

Store, next to each spherical-harmonic (SH) incident-radiance probe, the spatial gradient of every SH coefficient, then move the probe to any nearby point with a first-order Taylor step `c'_i = c_i + ∇c_i · d`. The gradient comes from the same cube-map render as the coefficients (radiance, depth and normals per texel) through a semi-analytic surface-integral formula, so one probe plus its gradient often replaces many probes for nearby area lights.

## Why it matters here

This is the smallest working example of a *translation operator* for a directional radiance probe, which is exactly the kind of operator the Anoptic M2L+RC sketch needs. In FMM terms, a probe's SH vector is a local expansion and this paper gives a first-order local-to-local shift (no visibility change, diffuse environment). Radiance-cascade probes are interpolated between grid points today. The paper's gradient-weighted interpolation (Eq. 15: a distance-weighted sum of *extrapolated* samples instead of raw samples) is a drop-in idea for merging cascade probes, and the stated failure mode is a precise test for when it stops working: emitters closer than the probe-to-object distance, where 1/r² falloff is not first-order. The FMM/RC reading is mine; the paper frames it as an improvement to PRT sample interpolation in the spirit of Ward and Heckbert's irradiance gradients.

## Key ideas

- **Problem.** PRT (Sloan et al. 2002) shades with a dot product between a lighting SH vector and a per-vertex transfer vector, but assumes the lighting is distant, i.e. the same at every vertex. For nearby emitters that is wrong, and the earlier fix was to sample incident radiance at many points over the object and interpolate.
- **Gradient over surfaces, not directions.** They rewrite the SH projection `c_i = ∫ y_i(ω) I(ω) dω` as an integral over visible scene surfaces, with `ds = dA · n(x)·(s/‖s‖) / ‖s‖²` and `s = x − p`. Then the radiance `I(x)` leaving each surface point is fixed as `p` moves, and only the geometric term and the SH basis argument change. Product rule gives `∇c_i = −∫ [∇y_i(s/‖s‖) g(s) + y_i(s/‖s‖) ∇g(s)] I(x) dA` with `g(s) = n(x)·(s/‖s‖)/‖s‖²` and a closed-form `∇g`. SH basis gradients are taken in Cartesian form (C code was provided online).
- **Practical evaluation.** Render one cube map at the sample point (64×64 faces in their tests), read back depth for `r` and a second pass with colour-coded normals for `n(x)`, and get `dA = dω_t r² / (n(x)·ω)` per texel. Numerically integrating the analytic integrand over texels gives all gradients. The translational SH gradient can be tabulated per texel direction with `1/‖s‖²` factored out.
- **Runtime.** Gradients are computed on the CPU. A vertex shader does the extrapolation per vertex and the PRT dot product. For several samples, each vertex blends extrapolated samples with weights `w_j ∝ 1/‖v − p_j‖^b`. Only a translational gradient is needed, because the whole sphere of incident radiance is stored, in contrast to Ward and Heckbert, who need rotational gradients too.
- **Results (3 GHz PC, Quadro FX 3000).** Frame rates with and without the gradient are close: Planck (25K vertices) 23.8 vs 19.7 fps, Bird (32K) 8.4 vs 7.9, Tooth (2.5K) 40.3 vs 34.5. In their tests a single sample with gradient was "often sufficient" and up to 8 samples covered every case they tried. On the tooth scene one gradient sample does about as well as eight plain samples, and eight samples with gradients look "virtually the same" as the per-vertex reference.

## Caveats

First order only. The authors say that very near emitters (closer than the distance from the sample to the object's bounding box, found empirically), overlapping emitters and occlusion changes still need multiple samples. Visibility is assumed constant under translation, and the environment is assumed diffuse. Their tooth plot shows higher RMS error when occlusion changes, though "not significantly". Evaluation is visual plus one RMS curve. There are no timings for gradient computation itself, and no automatic sample placement (listed as future work, together with higher-order Taylor terms). It is a short paper with static objects, small models and 2004 hardware.

## Links

- DOI: https://doi.org/10.2312/EGWR/EGSR04/331-336
- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/bitstreams/b4a9c8ec-f3ac-4814-9306-3eb6f12fa046/download
- MIT CSAIL research abstract: https://publications.csail.mit.edu/abstracts/abstracts05/kautz/kautz.html
