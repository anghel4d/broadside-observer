---
title: "Floating-Point Printing and Parsing Can Be Simple And Fast (with its Zig std.fmt.float adoption)"
authors:
  - "Russ Cox"
year: 2026
venue: "research!rsc, 19 Jan 2026 (Floating Point Formatting, Part 3); adopted in Zig std by PR #37793 (Codeberg user tiehuis), merged 2 Dec 2026"
arxiv: null
doi: null
source: "https://research.swtch.com/fp"
version_reviewed: "web post as of 2026-12-03; Zig PR #37793 as merged 2026-12-02"
topics:
  - "floating-point"
  - "number-formatting"
  - "number-parsing"
  - "shortest-round-trip"
  - "unrounded-scaling"
  - "text-processing"
seed_rank: 2795
seed_batch: "craft-2026-12-03"
reviewed: "2026-12-03"
pool: "languages"
relevance_score: 7
lineage: programming-language-foundations
cites:
  - title: "Floating-Point Printing and Parsing Can Be Simple And Fast"
    url: "https://research.swtch.com/fp"
    year: 2026
    arxiv: null
    doi: null
  - title: "rsc.io/fpfmt (reference Go implementation and benchmarks)"
    url: "https://pkg.go.dev/rsc.io/fpfmt"
    year: 2026
    arxiv: null
    doi: null
  - title: "std.fmt.float: new floating-point formatting/parsing algorithm (ziglang/zig PR #37793)"
    url: "https://codeberg.org/ziglang/zig/pulls/37793"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2772-a-better-utf-8-automaton"
---

# Floating-Point Printing and Parsing Can Be Simple And Fast (with its Zig std.fmt.float adoption)

## One-sentence takeaway

Cox builds float↔decimal conversion on a single primitive, *fast unrounded scaling*. It approximates x·2^e·10^p, often with one 64-bit multiply, and returns an "unrounded" integer: the truncated value plus a ½ bit and a sticky bit. Callers can then floor, ceil or round-half-even with an add and a shift. On that base, fixed-width printing, shortest round-trip printing and ≤19-digit parsing become nearly trivial. Cox reports the printers beat Dragon4, Grisu3, Errol3, Ryū, Schubfach and Dragonbox, and the parser beats Eisel–Lemire. On 2 Dec 2026 Zig merged it as its standard float formatter and parser.

## Why it matters here

ano is a q/APL-flavoured language with a REPL and columnar output. Printing and parsing millions of floats (CSV ingest, table display, ano⇄BQN round-trips) is a hot path, and shortest round-trip output is what users expect to see. Anoptic's text stack will need the same thing for debug overlays and config parsing in C23. This is the simplest state-of-the-art option: one primitive shared by both directions, a short implementation, and a proof sketch, with the full proof in a companion post ("Proof by Ivy"). That makes it a better fit for a small C codebase than Ryū's tables or Dragonbox's case analysis. Zig's adoption is independent confirmation. The PR author (tiehuis) extended it to arbitrary float widths, with a 128-bit engine above f64, and chose it over the comparably fast zmij because "the same primitives" serve both formatting and parsing. The ano/Anoptic use is my reading.

## Key ideas

- **Unrounded numbers.** ⟨x⟩ = ⌊4x⌋ | (4x ≠ ⌊4x⌋). Adding 0, 1, 2 or 3 and shifting right 2 gives floor, round-half-down, round-half-up or ceiling, and round-half-even adds 1 + the low bit of the integer part.
- **Fast unrounded scaling.** Table-driven scaling at 128-bit precision with a carry-bit analysis. The post traces those pieces to Slishman 1990, Hack 2004, Loitsch, Giulietti (Schubfach), Adams (Ryū) and Eisel–Lemire/Mushtak–Lemire. An idea from the proof lets many cases drop to a single 64-bit multiplication ("Omit Needless Multiplications").
- **Algorithms on top.** Fixed-width printing (up to 18 digits), parsing (up to 19 digits), and shortest-width printing that picks the shortest decimal that parses back exactly.
- **Digit emission matters.** A naive `%10` loop dominates once conversion is fast. The post uses a 200-byte two-digit lookup string with 8/4/2-digit unrolled chunks.
- **Zig numbers (author of the PR, Ryzen 5 5600X, f64).** Shortest format took 14.49 ns against 28.64 ns for the previous std, and parse 16.50 against 19.09 ns. zmij formats in 16.51 ns. Fixed precision 10 formats in 14.34 against 31.76 ns. The PR is +2,777/−4,465 lines and also gives larger-than-f64 floats a fast parse path instead of a big-integer fallback.

## Caveats

Cox calls his contribution "primarily a synthesis" of earlier table-based work. The post dates from January 2026, so this is evergreen practice surfaced by the Zig merge rather than new research. Cox wrote that he expected it to ship in Go 1.27; I did not verify that it did. The speed claims are the authors' own benchmarks (Apple M4 and Ryzen 7950X for Cox, Ryzen 5600X for Zig). The fast parser handles ≤19 significant digits, and longer inputs still need a slow path. I read the introduction, the unrounded-number and digit-formatting sections, and the Zig PR description. I did not read the proof or run the code.

## Links

- Post (with PDF link): https://research.swtch.com/fp
- Reference implementation: https://pkg.go.dev/rsc.io/fpfmt
- Zig PR #37793 (merged 2026-12-02): https://codeberg.org/ziglang/zig/pulls/37793
- Tiehuis's zig-fp measurements: https://codeberg.org/tiehuis/zig-fp
