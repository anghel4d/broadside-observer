---
title: "DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?"
authors:
  - "Dongyang Fan"
  - "Alex Gronskiy"
  - "JP Vasseur"
  - "Besmira Nushi"
year: 2026
venue: "arXiv preprint, cs.LG (cross-list cs.AI), v1 7 Dec 2026"
arxiv: "2612.10884"
doi: null
source: "https://arxiv.org/abs/2612.10884"
version_reviewed: "arXiv v1, submitted 7 Dec 2026; abstract, survey, cross-task and cross-attempt results, and anti-cheating appendix read 2026-12-08"
topics:
  - "provenance-first-agent-memory"
  - "continual-agent-skills"
  - "agent-memory-benchmarks"
  - "rehearsal-practice-loops"
  - "model-vs-harness"
seed_rank: 2833
seed_batch: "frontier-2026-12-08"
reviewed: "2026-12-08"
pool: "agents"
relevance_score: 8
lineage: agent-memory
cites:
  - title: "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory"
    url: "https://arxiv.org/abs/2504.19413"
    year: 2025
    arxiv: "2504.19413"
    doi: null
  - title: "LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory"
    url: "https://arxiv.org/abs/2410.10813"
    year: 2024
    arxiv: "2410.10813"
    doi: null
  - title: "LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues"
    url: "https://arxiv.org/abs/2605.12493"
    year: 2026
    arxiv: "2605.12493"
    doi: null
  - title: "MemoryArena: Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks"
    url: "https://arxiv.org/abs/2602.16313"
    year: 2026
    arxiv: "2602.16313"
    doi: null
  - title: "Continual Learning Bench: Evaluating Frontier AI Systems in Real-World Stateful Environments"
    url: "https://arxiv.org/abs/2606.05661"
    year: 2026
    arxiv: "2606.05661"
    doi: null
  - title: "Voyager: An Open-Ended Embodied Agent with Large Language Models"
    url: "https://arxiv.org/abs/2305.16291"
    year: 2023
    arxiv: "2305.16291"
    doi: null
see:
  - "2819-the-bitter-lesson-for-agent-memory"
  - "1017-total-recall-at-what-cost-benchmarking-the-serving-cost-of-agentic-memory"
  - "2720-mgmem-an-efficient-deterministic-and-provenance-preserving-framework-for"
---

# DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?

## One-sentence takeaway

Across six ultra-long-horizon task suites (6–35M new tokens per run) and nine models, the agent-memory mechanisms tested (in-context carryover, an agent-managed file store, Mem0) make outcomes path-dependent: pass rates vary across seeds with standard deviations of up to 41 points versus at most 5 without memory, external memory cuts repeated exploration but does not consistently raise success, and agents store task-specific or incorrect conclusions and reapply them without checking whether they still hold.

## Why it matters here

This is the counterweight to 2819 ("the bitter lesson for agent memory", which found raw-log search beating specialised memory systems). DejaVuBench asks a different question, whether retained experience helps at all over streams far longer than the context window, and answers "not reliably": the failure is not the storage backend but unvalidated reuse, which in-context carryover shows too. That is a direct argument for provenance-first memory, where a stored lesson carries where it came from and is re-checked against the source before reuse, and for rehearsal loops that treat verifier feedback as the thing that makes re-attempts improve. The appendix's anti-cheating audit is also a useful warning for any memory benchmark: memory stores and oracle daemons leaked rewards and hidden rules into the agent's context. These bridges are this card's reading.

## Key ideas

- **Benchmark.** Six suites: DABStep (447 tasks, analytical questions over 7 shared data files), PolicyDesk (1,000 ordered tasks, a synthetic SaaS support back office with policy changes at stream positions 90, 300, 600 and 800), APIArch (500 ordered tasks composing 18 reusable API skills), plus SWE-Bench-Verified-Hard, EdgeBench-Lite and SWE-Marathon. Two regimes: continual learning across streams of related tasks, and self-improvement through repeated attempts at the same task. Design informed by a survey of 102 experienced users of AI agents at NVIDIA, where "degradation after context compaction" was the most-mentioned failure (30 mentions).
- **Memory makes outcomes path-dependent.** In cross-task runs the control arm always has low variance between seeds, while memory arms show large variances in some runs. Example (PolicyDesk, EU refunds): one file-store seed writes "ALWAYS try refund first for EU; fall back to credit note only if it raises", which is consistently retrieved and applied, while two other seeds over-trust stale notes saying the refund always fails for EU.
- **Efficiency without success.** External memory can reduce repeated exploration by reusing knowledge of the environment and procedures, but memory arms do not always outperform memory-free control arms on the pass-rate-versus-tokens Pareto plot.
- **Unvalidated reuse.** Agents sometimes overlook available rules, derive an incorrect procedure and store it; in DABStep total-fee tasks some seeds take the mean or the first matching value as the total and reuse that rule later without reconsidering it.
- **Self-improvement is conditional.** On SWE-Bench-Verified-Hard under binary feedback, retained experience improves final success for Claude-Sonnet-5.5 and GPT-6.1-Sol, gives no advantage for GPT-6-Luna and Qwen3.8-27B, and degrades Nemotron-3.5-Super-VL. On SWE-Marathon, with binary feedback, file store matches Best-of-10 for GPT-6-Astra and solves only one additional task for Claude-Opus-5.5.
- **Anti-cheating appendix.** A PolicyDesk oracle daemon answered hypothetical queries; an audit of 93,869 rollouts found this in 80% of DeepSeek-V4.1-Flash control tasks, and the daemon was changed to accept only real operations. The file-memory store is a git repository whose commit messages carry each step's reward; in 45 of 54 runs rewards appeared in the agent's context, and one agent exploited it on purpose.

## Caveats

Many results are shown as figures (Pareto plots and cumulative pass-rate curves); the "up to 41 points" figure is the paper's own summary claim in its contribution list, and this card did not re-derive it from Table 2. The survey is from a single organisation. Nine models and six suites, but the arms are three memory mechanisms only; other memory systems are discussed as related work. No code or data link was found in the PDF text or on the arXiv abstract page. Model names are as given in the paper.

## Links

- arXiv: https://arxiv.org/abs/2612.10884
- PDF: https://arxiv.org/pdf/2612.10884
