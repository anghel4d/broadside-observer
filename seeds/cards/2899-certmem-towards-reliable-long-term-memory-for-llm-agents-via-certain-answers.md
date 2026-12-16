---
title: "CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers"
authors:
  - "Enhao Huang"
  - "Kaichun Hu"
  - "Yiming Li"
  - "Mengze Hong"
  - "Di Jiang"
  - "Wangze Ni"
  - "Zhan Qin"
  - "Kui Ren"
year: 2026
venue: "arXiv preprint, cs.AI, v1 (PDF stamp 15 Dec 2026; first announced in the Wed 16 Dec 2026 listing); Zhejiang University, Nanyang Technological University and Hong Kong Polytechnic University"
arxiv: "2612.24625"
doi: null
source: "https://arxiv.org/abs/2612.24625"
version_reviewed: "arXiv v1 PDF read 2026-12-16: abstract and Figure 1, 1 (introduction, the single-winner assumption, the three stages, headline results), 2 (background and related work, including consistent query answering), the soundness and order-independence statements, the ablation and mechanism analysis (5.5: order independence, error sources, priority, dependency rules, query layer) and the conclusion. The formal semantics, proofs and full result tables were skimmed"
topics:
  - "provenance-first-agent-memory"
  - "agent-memory"
  - "consistent-query-answering"
  - "database-semantics"
  - "abstention"
  - "truth-maintenance"
seed_rank: 2899
seed_batch: "frontier-2026-12-16"
reviewed: "2026-12-16"
pool: "agents"
relevance_score: 8
lineage: agent-memory
cites:
  - title: "Consistent Query Answers in Inconsistent Databases"
    url: "https://doi.org/10.1145/303976.303983"
    year: 1999
    arxiv: null
    doi: "10.1145/303976.303983"
  - title: "A Truth Maintenance System"
    url: "https://doi.org/10.1016/0004-3702(79)90008-0"
    year: 1979
    arxiv: null
    doi: "10.1016/0004-3702(79)90008-0"
  - title: "Integrating Conflicting Data: The Role of Source Dependence"
    url: "https://doi.org/10.14778/1687627.1687690"
    year: 2009
    arxiv: null
    doi: "10.14778/1687627.1687690"
  - title: "MemGPT: Towards LLMs as Operating Systems"
    url: "https://arxiv.org/abs/2310.08560"
    year: 2023
    arxiv: "2310.08560"
    doi: null
  - title: "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory"
    url: "https://arxiv.org/abs/2504.19413"
    year: 2025
    arxiv: "2504.19413"
    doi: null
  - title: "Zep: A Temporal Knowledge Graph Architecture for Agent Memory"
    url: "https://arxiv.org/abs/2501.13956"
    year: 2025
    arxiv: "2501.13956"
    doi: null
  - title: "A-Mem: Agentic Memory for LLM Agents"
    url: "https://arxiv.org/abs/2502.12110"
    year: 2025
    arxiv: "2502.12110"
    doi: null
see:
  - "004-memgpt-towards-llms-as-operating-systems"
  - "069-a-mem-agentic-memory-for-llm-agents"
  - "2235-a-truth-maintenance-system"
  - "2865-merge-without-measure-entity-resolution-and-deduplication-in-six-agent-memory-systems"
  - "2631-ledger-auditable-agent-memory-under-change"
---

# CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

## One-sentence takeaway

Agent memories quietly assume every conflict between remembered versions has one winner, and return a confident but unsupported value when the evidence only partially orders the versions or a supporting fact has changed; CertMem instead borrows consistent query answering from inconsistent databases, keeping every version under a partial priority from source and valid time and returning a value only if it holds in every preferred repair, otherwise reporting that the answer is not determined and why. It is the only method under 15% wrong answers in all 18 evaluated settings.

## Why it matters here

This sits on the provenance-first agent-memory line next to 2865 (write-side identity decisions made without error rates), 2866 and 2631 (auditable memory under change), and gives that line a database-semantics answer: decide what the memory knows by repairs, not by the LLM's judgment. It also reconnects agent memory to Doyle's truth maintenance (2235), which the paper cites as the idea that a belief should be withdrawn when its support is gone, while noting that TMS does not report when the evidence leaves a value open. For Broadside agents that keep long-lived project memory, the useful property is the explicit "not determined" answer with a reason, plus order independence, so agents sharing one memory reach the same answers. The Broadside reading is this card's.

## Key ideas

- **The single-winner assumption.** Existing memories resolve conflicts by reading raw text, consolidating at write time (Mem0, MemGPT, A-Mem, Zep) or resolving at read time (newest version, CoMMA). All of them implicitly assume a total order, and even those that can abstain leave that to the model.
- **Three stages.** An LLM reads each session and extracts facts, dependency rules and deletion requests, with valid time and source taken from the session. Versions are stored under key constraints and ordered by a partial priority: a more trusted source wins, at equal trust a later valid time wins, and undated versions stay incomparable. A dependency rule derives a new version of a dependent fact when its source changes. A question is answered by evaluating it in every preferred repair.
- **Guarantees.** Certain answers are sound, independent of the order in which facts were written, and computable in polynomial time for rooted path queries. The memory is exposed as a tool to any harness.
- **Results.** On MEME, CertMem answers 84.3–94.7% correctly with 4.1–6.8% wrong answers, while baselines give wrong answers on 19.0–51.3% of questions. On the authors' partially ordered FC-PO with GPT-6 Luna, its wrong-answer rate stays below 3% from 32K to 262K tokens, while full-context reading climbs from 32% to 63%. It reads 2–46× fewer tokens per question than full context.
- **Ablations.** Replaying extracted FC-PO facts in three random write orders leaves every CertMem answer unchanged, while newest-by-arrival changes 47.1% of its answers. Forcing a total priority raises the wrong-answer rate from 0.5% to 14.6%. Removing dependency rules raises MEME wrong answers from 6.8% to 25.0%.

## Caveats

The guarantees hold for the stored facts, not the extraction: on FactConsolidation and FC-PO with GPT-6 Luna, 44.0% of CertMem's errors are questions whose label the context does not support, and the rest come from extraction (32.4%), query translation (17.4%) and the agent departing from the tool's answer (6.1%), none from the engine. FC-PO is constructed by the authors. The tractability result covers rooted path queries only. The memory answers questions; it does not decide what an agent should do with an undetermined answer.

## Links

- arXiv: https://arxiv.org/abs/2612.24625
- PDF: https://arxiv.org/pdf/2612.24625
- Code and data: https://github.com/EonHao/CertMem
