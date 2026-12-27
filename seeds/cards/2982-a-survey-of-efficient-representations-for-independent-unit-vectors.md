---
title: "A Survey of Efficient Representations for Independent Unit Vectors"
authors:
  - "Zina H. Cigolle"
  - "Sam Donow"
  - "Daniel Evangelakos"
  - "Michael Mara"
  - "Morgan McGuire"
  - "Quirin Meyer"
year: 2014
venue: "Journal of Computer Graphics Techniques 3(2), pp. 1–30"
arxiv: null
doi: null
source: "https://jcgt.org/published/0003/02/01/paper.pdf"
version_reviewed: "Published JCGT 3(2) PDF (30 pages), read in full: problem statement, representation survey, precise encoding, GLSL oct implementations, quantitative and qualitative evaluation, and conclusions"
topics:
  - "unit-vectors"
  - "normal-compression"
  - "octahedral-encoding"
  - "g-buffer"
  - "gpu-bandwidth"
  - "vertex-attributes"
seed_rank: 2982
seed_batch: "archive-2026-12-28"
reviewed: "2026-12-28"
pool: "graphics"
relevance_score: 8
lineage: real-time-rendering
cites:
  - title: "On Floating-Point Normal Vectors"
    url: "https://doi.org/10.1111/j.1467-8659.2010.01737.x"
    year: 2010
    arxiv: null
    doi: "10.1111/j.1467-8659.2010.01737.x"
  - title: "Encoding Normal Vectors Using Optimized Spherical Coordinates"
    url: "https://doi.org/10.1016/j.cag.2012.03.017"
    year: 2012
    arxiv: null
    doi: "10.1016/j.cag.2012.03.017"
  - title: "Geometry Compression"
    url: "https://doi.org/10.1145/218380.218391"
    year: 1995
    arxiv: null
    doi: "10.1145/218380.218391"
see:
  - "1359-geometry-compression"
---

# A Survey of Efficient Representations for Independent Unit Vectors

## One-sentence takeaway

For independently stored unit vectors in GPU memory, octahedral (`oct`) encoding into two snorm values gives near-minimal angular error with cheap, table-free encoding and decoding.

## Why it matters here

Normals, tangents, and light directions fill Anoptic's vertex streams, G-buffers, and probe data. This survey is the practical reference for packing them: it compares the candidate encodings at 16, 24, and 32 bits and ships production-oriented shader code. Octahedral layouts also show up in probe-based GI such as DDGI (318). The Anoptic bridge is mine.

## Key ideas

- **Use the sphere.** A `float32×3` wastes nearly all of its 96-bit patterns on points off the unit sphere. A good encoding maps almost every bit pattern to a distinct direction and spreads those directions uniformly.
- **Octahedral mapping.** `oct` projects onto an octahedron using the L1 norm, drops into the plane, and folds the lower hemisphere over the diagonals to fill a square stored as two snorms. The authors fix a boundary bug in the original reference code by using a sign function that never returns zero.
- **Precise encoding.** The `P` variants of `oct` try the four floor/ceil combinations of the two components and keep the one with the lowest round-trip error. This noticeably improves quality at low bit sizes and leaves decoding unchanged.
- **Alternatives.** `snorm×3` is the fastest to decode but wastes most bit patterns. Spherical coordinates decode faster than `oct` on the tested GPU but clump at the poles. Cube maps are awkward and inaccurate. The `latlong` patch indexing has the lowest error but needs a lookup table and is expensive.
- **Hemisphere variant.** `hemi-oct` rotates and scales the +Z hemisphere to fill the square and beats storing only x and y.

## Caveats

- **Independent vectors only.** The survey excludes out-of-core and register storage and does not exploit spatial correlation; low-frequency normal maps are better served by block formats such as DXN.
- **Storage, not computation.** The authors advise against compressing interpolators, and dropping vector length breaks Toksvig-style variance estimates from mipmapped normals.
- **Architecture-specific timings.** GPU timings come from a GeForce GTX 680, and the GLSL favors floating-point packing that may not be ideal on newer hardware.

## Links

- PDF (JCGT, as read): https://jcgt.org/published/0003/02/01/paper.pdf
- JCGT landing page: https://jcgt.org/published/0003/02/01/
