---
title: "WASM Shaper Performance (font-embedded WebAssembly shaping in HarfBuzz and HarfRust, measured)"
authors:
  - "Simon Cozens"
year: 2026
venue: "Font and Text Technology blog (simoncozens.github.io), 8 Dec 2026"
arxiv: null
doi: null
source: "https://simoncozens.github.io/wasm-performance/"
version_reviewed: "web, as fetched 2026-12-11"
topics:
  - "text-shaping"
  - "harfbuzz"
  - "harfrust"
  - "webassembly"
  - "complex-scripts"
  - "nastaliq"
  - "font-technology"
seed_rank: 2859
seed_batch: "craft-2026-12-11"
reviewed: "2026-12-11"
pool: "graphics"
relevance_score: 6
lineage: unicode-text-shaping
cites:
  - title: "WASM Shaping (Simon Cozens, 2 Nov 2026)"
    url: "https://simoncozens.github.io/wasm-shaping/"
    year: 2026
    arxiv: null
    doi: null
  - title: "HarfRust: HarfBuzz port to Rust"
    url: "https://github.com/harfbuzz/harfrust"
    year: 2026
    arxiv: null
    doi: null
---

# WASM Shaper Performance (font-embedded WebAssembly shaping in HarfBuzz and HarfRust, measured)

## One-sentence takeaway

Cozens measures what it costs to let a font carry its own WebAssembly shaping program instead of OpenType Layout rules: a do-nothing WASM shaper costs about 1.5× (≈10 µs per shape in HarfBuzz) once the host caches the module and its memory — HarfRust was ~15× slower (≈170 µs) until he added that caching — a hand-written Nastaliq WASM shaper is still 5–10× slower than the OpenType Nastaliq font it improves on, but for Duployan shorthand a WASM layout program runs 8–12× *faster* than the OpenType font (≈1.5–1.8 µs vs ≈15–19 µs per run), because the OT rules are effectively a state machine encoded in "the machine code of the OpenType CPU".

## Why it matters here

Anoptic and any ano/Broadside UI that renders text will call a shaper (HarfBuzz or HarfRust) on every relayout, so the cost model here is directly useful: the fixed overhead of a WASM shaper is per call and dominated by copying the buffer in and out of the sandbox, so batching and caching shaping results per run matter more than raw shaper speed; and the cautionary HarfRust result (no module/memory caching → 15×) is a generic lesson for any plug-in/sandbox boundary we design, including ano scripting hooks. The bigger idea — a font as a small program that computes layout rather than a table that enumerates it — is the same rules-versus-program trade-off we face in production-rule/trigger systems for GRID COMMAND: past some complexity, an enumerated rule table is slower *and* less correct than a direct algorithm. That parallel is my framing, not the author's.

## Key ideas

- **Setup.** WASM shaping is an escape hatch from OpenType Layout: the font embeds a WASM program that receives the glyph buffer and can reason globally over the run (and over outline data) instead of enumerating every case as a rule. Behdad Esfahbod originated it in HarfBuzz; Cozens added WASM shaping to HarfRust in October 2026 ("last month", per his 2 Nov post), and because HarfRust's WASM host is self-hosting, the whole stack can run inside a browser.
- **Overhead.** A pass-through "do-nothing" WASM font measures pure boundary cost: ~10 µs per shape (1.5×) in HarfBuzz. HarfRust re-instantiated the module and memory on every call (≈170 µs, ~15×); after Cozens made it cache them, HarfRust WASM overhead matched HarfBuzz at ~1.5×.
- **Nastaliq (medium complexity, per run):** HarfBuzz 9.0.0 OT 15.95 µs, HarfBuzz 15.0.0 OT 1.12 µs, HarfRust OT 1.62 µs, HarfBuzz WASM 9.96 µs, HarfRust WASM 8.07 µs. The WASM layout is more correct (dot collision avoidance, word kerning) but 5–10× slower; kerning is ~50% of its runtime. It is still about twice as fast as the Gulzar OT font was before HarfBuzz's recent optimisation work.
- **Duployan (most complex, per run):** HarfBuzz 9.0.0 OT 203.53 µs, HarfBuzz 15.0.0 OT 15.24 µs, HarfRust OT 18.78 µs, versus HarfBuzz WASM 1.83 µs and HarfRust WASM 1.51 µs for a Rust port of the layout algorithm compiled to WASM.
- **Expressiveness.** Because layout is computed, it stays correct as variable-font outlines change; Cozens exposes kerning tightness and dot size as variation axes and the shaper adapts on the fly.

## Caveats

A single-author blog post with microbenchmarks (shaping buffers 1,000 times); no machine, compiler or WASM-runtime details, no variance, and the comparison fonts are "similar-to-similar, not exactly like-to-like" in the author's words. The Duployan comparison pits a freshly written program against an OT font that is known to stress shapers, so (my reading) the 8–12× figure says more about that font than about OpenType in general. WASM shaping is not in browsers' shaping paths today (the post on 2 Nov notes the browser shaper cannot talk to its own WASM host), so for Anoptic this is a cost model and a design argument, not a feature to depend on.

## Links

- Post: https://simoncozens.github.io/wasm-performance/
- Background post (WASM Shaping, 2 Nov 2026): https://simoncozens.github.io/wasm-shaping/
- HarfRust: https://github.com/harfbuzz/harfrust
- HarfBuzz WASM shaper examples: https://github.com/harfbuzz/harfbuzz-wasm-examples
