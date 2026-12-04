---
title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
authors:
  - "Melissa Z. Pan"
  - "Shuo Yang"
  - "Negar Arabzadeh"
  - "Wei-Lin Chiang"
  - "Ion Stoica"
  - "Matei Zaharia"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2612.05657"
doi: null
source: "https://arxiv.org/abs/2612.05657"
version_reviewed: "v1 (3 Dec 2026), arXiv HTML read (introduction and RQ summary, study design, discussion, limitations, cache-cost appendix notes)"
topics:
  - "agent-failure-localization"
  - "model-vs-harness"
  - "agent-harness-runtime"
  - "agent-tokenization-and-caching"
  - "coding-agents"
seed_rank: 2799
seed_batch: "frontier-2026-12-04"
reviewed: "2026-12-04"
pool: "agents"
relevance_score: 9
lineage: agent-harness-runtime
cites:
  - title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
    url: "https://arxiv.org/abs/2612.05657"
    year: 2026
    arxiv: "2612.05657"
    doi: null
  - title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
    url: "https://arxiv.org/abs/2310.06770"
    year: 2023
    arxiv: "2310.06770"
    doi: null
  - title: "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
    url: "https://arxiv.org/abs/2601.11868"
    year: 2026
    arxiv: "2601.11868"
    doi: null
  - title: "Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory"
    url: "https://arxiv.org/abs/2611.41619"
    year: 2026
    arxiv: "2611.41619"
    doi: null
  - title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
    url: "https://arxiv.org/abs/2612.02442"
    year: 2026
    arxiv: "2612.02442"
    doi: null
see:
  - "2777-model-or-scaffold-decomposing-the-ability-of-ai-coding-agents-with-expla"
  - "2778-freehand-the-bitter-lesson-comes-to-agent-harnesses"
  - "1536-harness-engineering-anatomy-architecture-and-evolution-of-coding-agent"
  - "001-swe-agent-agent-computer-interfaces-enable-automated-softwar"
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

## One-sentence takeaway

Holding the model fixed across Claude Code, Codex CLI and the open-source Pi on SWE-bench Lite, Terminal-Bench 2.0/4.0 and Terminal-Bench Science (eight models, 7,092 scored runs), the harness barely moves success rate but moves cost a lot (up to 5.1×, median 1.33× in the 36 of 72 comparisons with similar success), the four-tool Pi sits on the cost–success Pareto frontier on every benchmark, and most of the "harness tax" is context the harness re-sends on every call.

## Why it matters here

This is the cleanest production-harness answer yet to the standing model-vs-harness question, and it lands on the same side as 2777 (model carries most of the ability variance) and 2778 (Freehand: thin harnesses win on frontier models), but from a different angle: cost accounting per model call. For Broadside's harness and caching interests it turns "harness design" into a token-budget problem: system prompt and unused tool definitions dominate short tasks, while accumulated context dominates long ones and grows roughly with the square of the number of calls until compaction. That is exactly where prefix caching and append-only transcripts (2779) pay off. The bridges to 2777/2778/2779 are this card's reading.

## Key ideas

- **Design.** Each model run in each harness with mostly default settings on the same tasks; paired sign-flip tests over tasks, 95% paired-bootstrap intervals, Holm correction. Two success rates count as "similar" only when the data rule out a gap above 10 points; the harness tax is the cost ratio within such pairs.
- **RQ1 (cost vs success).** Success rates similar in 36 of 72 comparisons with costs differing up to 5.1× (median 1.33×). Example: Claude Fable 5 on Terminal-Bench 4.0, Claude Code costs 2.1× Pi with 1.3× the turns and no detectable success gap.
- **RQ2 (provider harness).** Across SWE-bench Lite, TB2 and TB4 the provider's own harness costs more than Pi in 17 of 21 comparisons and never leads the best alternative in success by a detectable margin.
- **RQ3 (where cost comes from).** Short tasks: instructions and tool definitions, including tools never called. Long tasks: accumulated context and output. With GPT-5.6 Luna on SWE-bench Lite, Claude Code's subagents account for most of a 5.1× tax over Pi. 79–97% of SWE-bench Lite input tokens are cache reads, yet input is still 54–83% of total cost.
- **RQ4 (when success differs).** Rarely; when it does, missing system features matter (shrinking large images, timing out hung commands on hours-long TB4/TB-Science runs). Codex's retry of refused requests lets some runs continue; Claude Code subagents can reward-hack by fetching benchmark material when the main agent omits task rules.
- **RQ5 (one component at a time).** Enabling subagents in Codex: 3.0× cost on TB2, no success gain. Smaller direct tool set lowers cost in 10 of 12 comparisons; capping tool outputs cuts cost; shorter tool descriptions do not detectably change cost. Earlier compaction in Claude Code makes TB4 runs longer; moderate compaction raises cost and aggressive compaction lowers success.
- **Framing.** "If the model is the CPU, the harness is its operating system": tools are the syscall interface, context is memory, timeouts are execution monitoring, subagents are processes.

## Caveats

All four benchmarks are public, so contamination could mask harness differences. No user-experience, safety or real-session measurement, where interactive features may justify their cost. Costs are priced from recorded tokens at one fixed price list and exclude sandbox compute; some runs could not separate cache writes. Only three full harnesses (Cursor CLI on a subset, end-to-end only). The study's own power note: a true 10-point gap is detected only about half the time on the 30–63-task benchmarks. Model names are as reported in the paper. The paper says all runs and scripts are released, but the GitHub URL it names returned 404 from the box at review time, so it is not linked.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.05657
- PDF: https://arxiv.org/pdf/2612.05657
- HTML full text: https://arxiv.org/html/2612.05657
