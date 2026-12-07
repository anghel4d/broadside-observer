---
title: "A Parallel Algorithm for the Efficient Solution of a General Class of Recurrence Equations"
authors:
  - "Peter M. Kogge"
  - "Harold S. Stone"
year: 1973
venue: "IEEE Transactions on Computers C-22(8), 786–793, August 1973"
arxiv: null
doi: "10.1109/TC.1973.5009159"
source: "https://gwern.net/doc/cs/algorithm/1973-kogge.pdf"
version_reviewed: "Scanned journal PDF (8 pages, mirrored on gwern.net), read through pdftotext; the problem statement, the restrictions on f/g/h, Algorithm A, the applications table, the mth-order reformulation, the conclusion and the acknowledgment were read, and the appendix proofs were skimmed (the scan's OCR mangles some formulas)"
topics:
  - "parallel-prefix"
  - "scan"
  - "recursive-doubling"
  - "linear-recurrences"
  - "simd"
  - "masking"
  - "array-languages"
seed_rank: 2827
seed_batch: "archive-2026-12-08"
reviewed: "2026-12-08"
pool: "systems"
relevance_score: 8
lineage: array-languages
cites:
  - title: "An Efficient Parallel Algorithm for the Solution of a Tridiagonal Linear System of Equations"
    url: "https://doi.org/10.1145/321738.321741"
    year: 1973
    arxiv: null
    doi: "10.1145/321738.321741"
  - title: "Parallel Prefix Computation"
    url: "https://doi.org/10.1145/322217.322232"
    year: 1980
    arxiv: null
    doi: "10.1145/322217.322232"
  - title: "Prefix Sums and Their Applications"
    url: "https://www.cs.cmu.edu/~guyb/papers/Ble93.pdf"
    year: 1990
    arxiv: null
    doi: null
---

# A Parallel Algorithm for the Efficient Solution of a General Class of Recurrence Equations

## One-sentence takeaway

Any first-order recurrence `x_i = f(b_i, g(a_i, x_{i-1}))` can be computed for all i in ⌈log₂ N⌉ parallel steps if f is associative, g distributes over f, and g is "semiassociative" (some h satisfies `g(x, g(y, z)) = g(h(x, y), z)`). Each step combines every element with the one 2^(k−1) positions back, a pattern the paper calls *recursive doubling*. The same algorithm covers linear recurrences, polynomial evaluation, running min/max, matrix state-variable systems and tridiagonal solves, and every linear mth-order recurrence once it is rewritten as a first-order matrix recurrence.

## Why it matters here

This is where "a scan is more than plus-scan" starts. In ano terms, the recurrence `x_i = a_i·x_{i−1} + b_i` is a scan over pairs `(a_i, b_i)` with the operator `(a, b) ∘ (a′, b′) = (a·a′, a′·b + b′)`. The paper's h is exactly that pair-combining rule, and its three restrictions are the checklist a compiler would need before turning a sequential fold over a column (exponential smoothing, damped physics state, carry chains, running extrema) into a parallel scan. The machine model is also familiar: SIMD lanes that all run one instruction stream, plus a per-lane mask. That matches ano's masked array effects and GPU wavefronts. The library already has the successors: Blelloch's scans (307, 1571), decoupled look-back (1154) and semiring recurrences (2500). This card fills in their 1973 root. The ano and Anoptic mappings are my reading, not claims made by the paper.

## Key ideas

- **Restrictions.** The paper needs only three conditions: (1) f is associative; (2) g distributes over f; (3) g is semiassociative, meaning that for some h, `g(x, g(y, z)) = g(h(x, y), z)`. The referees pointed out that h itself need not be associative.
- **Algorithm A.** Each lane i holds `A(i)` and `B(i)`. At step k = 1 … ⌈log₂ N⌉, lanes with i > 2^(k−1) compute `B(i) ← f(B(i), g(A(i), B(i − 2^(k−1))))` and `A(i) ← h(A(i), A(i − 2^(k−1)))`. After the last step, `B(i) = x_i`. Every lane must read its neighbour's *old* values, so each step is a shift by 2^(k−1) followed by a masked update. How that shift is routed depends on the interconnect. When there are fewer processors than elements (p < N), the algorithm runs ⌈N/p⌉ times.
- **Applications table.** Linear recurrences (f = +, g = h = ×), matrix "state-variable" systems (f = vector add, g = matrix–vector product, h = matrix product), running min and running max, and polynomial evaluation. Setting every a_i to the same z turns the recurrence into Horner's rule, which recovers Munro and Paterson's parallel polynomial evaluation.
- **mth-order recurrences.** Stack the last m values into a state vector so the recurrence becomes first-order, with m×m companion matrices. Most of that matrix work is redundant, so the authors first advance the recurrence m steps per block. That leaves N/m elements and needs only N/m processors after setup. The setup costs about as many steps as it saves, so the gain is in processors, not time.
- **Lineage.** The acknowledgment credits independent discovery of first-order recursive doubling to H. R. Downs and H. Lomax, and notes that J. J. Sylvester knew doubling solutions for second-order linear recurrences as early as 1853. Knuth pointed out the Sylvester connection. Trout's independent report is also acknowledged.

## Caveats

The goal is depth (⌈log₂ N⌉ steps with N processors), not total work. Every step updates nearly every lane, so total work is about N·log₂ N operations. That is my count from Algorithm A, not a figure in the paper, and it is why work-efficient scans (Ladner–Fischer; Blelloch) replaced it on hardware where work is the bottleneck. The model assumes every processor can talk to every other and that elementary operations take unit time. The step cost varies widely with f, g and h, from a comparison to a matrix multiply, as the authors note. The "Kogge–Stone adder" in hardware is a later application of this scheme to carry computation; this paper is about general recurrences. The scan is OCR'd, so some formulas here were reconstructed from the surrounding text.

## Links

- DOI: https://doi.org/10.1109/TC.1973.5009159
- PDF (journal scan, as read): https://gwern.net/doc/cs/algorithm/1973-kogge.pdf
