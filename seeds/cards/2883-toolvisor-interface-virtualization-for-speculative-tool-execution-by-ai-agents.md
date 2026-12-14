---
title: "ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents"
authors:
  - "Suman Nath"
  - "Shilpa Prabandham"
  - "Leonardo de Oliveira Nunes"
  - "Ranveer Chandra"
  - "Gabriel Batista de Almeida"
  - "Anita Rajan"
  - "Prakul Gupta"
  - "Aditi Jain"
  - "Loc Huynh"
  - "Angels de Luis Balaguer"
  - "Khushboo Aggarwal"
  - "Alina Zaieva"
  - "Tusher Chakraborty"
year: 2026
venue: "arXiv preprint, cs.AI, v1 (PDF stamp 10 Dec 2026; first announced in the Mon 14 Dec 2026 listing); Microsoft"
arxiv: "2612.17637"
doi: null
source: "https://arxiv.org/abs/2612.17637"
version_reviewed: "arXiv v1 PDF read 2026-12-14: abstract, 1 (introduction: the draft-email example, why mocks, live-read/mock-write and sandboxes fail, the copy-on-write overlay framing, the four systems questions, deployment and evaluation summary, contributions), 2.1 (Copilot Tuning background) and the 8 conclusion, including the lessons paragraph. The handler API (4), the exactness theorems (5), the evaluation tables and the related-work table were read only as summarised in the introduction and conclusion"
topics:
  - "agent-harness-runtime"
  - "speculative-tool-execution"
  - "agent-evaluation"
  - "inference-time-search"
  - "mcp-tools"
  - "copy-on-write"
seed_rank: 2883
seed_batch: "frontier-2026-12-14"
reviewed: "2026-12-14"
pool: "agents"
relevance_score: 8
lineage: agent-harness-runtime
cites:
  - title: "A Survey of Monte Carlo Tree Search Methods"
    url: "https://doi.org/10.1109/TCIAIG.2012.2186810"
    year: 2012
    arxiv: null
    doi: "10.1109/TCIAIG.2012.2186810"
  - title: "GoEx: Perspectives and Designs Towards a Runtime for Autonomous LLM Applications"
    url: "https://arxiv.org/abs/2404.06921"
    year: 2024
    arxiv: "2404.06921"
    doi: null
  - title: "AutomationBench"
    url: "https://arxiv.org/abs/2604.18934"
    year: 2026
    arxiv: "2604.18934"
    doi: null
  - title: "Model Context Protocol specification (version dated 2026-07-28)"
    url: null
    year: 2026
    arxiv: null
    doi: null
see:
  - "1581-speculative-macro-commit-for-faster-tool-using-agents"
  - "2404-information-set-monte-carlo-tree-search"
---

# ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents

## One-sentence takeaway

To let RL rollouts, evaluation harnesses and tree search call live write tools (email, calendars, documents) without side effects, virtualize the tool interface rather than the service: writes go into a session-private log and never reach the service, reads still hit the live service and get the session's effects merged in, speculative objects get stable stand-in identifiers, and a session is either discarded or committed by replaying its writes; in Microsoft Copilot Tuning this lifted tree search on 600 AutomationBench tasks from 48.6% to 77.0% pass@1.

## Why it matters here

Any Broadside agent that is tuned, evaluated or allowed to look ahead has the same problem: the interesting tools write, and mocks drift from the real service. The paper cites a 27-day window in which 45.1% of 10,929 public MCP servers changed their tool definitions. ToolVisor is a concrete, production-tested pattern: a per-trajectory copy-on-write overlay on a base you cannot snapshot or fork. Handlers model only how a write changes later reads, and commit is an explicit, ordered replay with identifier substitution that stops on uncertain outcomes. In my reading the same overlay shape fits "preview this command before it executes" for GRID COMMAND orders and for any search over agent action sequences. It complements 1581 (speculative macro commit, a latency play) on the correctness side. These bridges are this card's reading, not the paper's.

## Key ideas

- **Why the obvious options fail.** Buffering writes or returning synthetic successes breaks dependent calls: a created draft must have an id, be updatable, and show up in later `get`/`list`. Live reads with mocked writes never show the draft. Sandboxes and test tenants need control of the service, drift from production data and permissions, and parallel rollouts still collide in them.
- **Overlay semantics.** A proxy keeps one session per speculative trajectory. On a write, the handler returns a tool-format result (for example a speculative id) and records the modeled effect. On a read, the live response is merged with the session's effects, or built from the session alone when the object exists only there. Because the live service stays authoritative for everything untouched, handlers do not change as data evolves.
- **Identity and release.** Speculative ids are replaced by real ones only in declared reference fields, not wherever the string happens to appear (for example in an email body). Commit records each outcome before dispatching the next write and stops on an uncertain outcome (such as a timed-out create) unless retry is safe. Already-applied writes are not rolled back.
- **When exactness is possible.** The paper gives a necessary and sufficient condition for interface observations to determine the correct speculative read, plus sufficient conditions for effect-based reconciliation. Otherwise, handlers return a declared approximation or reject the call. Paging after a delete and ranked search are the hard cases. Inspection found exact reconstruction possible for 96.5% of tools; the rest, mostly search tools, depend on hidden service semantics.
- **Production numbers.** Running since February 2026: 713 tools (44% write) across 26 tool servers. One tenant issued 12.28M virtualized calls from 2.06M sessions in November 2026, and 25.8% of sessions contained a write. Model tuning gained 25.0 points of task pass rate with virtualization vs 8.3 with mocks, and skill tuning 12.2 vs 2.4. Per-trajectory Office-tool latency fell 11% over 548 trajectories, because session-served calls are fast even though merged reads are slower. Handlers need a median of 598 lines per tool server.

## Caveats

Handlers are service-specific code. The paper's own lesson is that exactness was limited by knowledge of service semantics, which is why the planned SDK targets service owners. Commit is replay without rollback, so a mid-sequence failure can leave partial effects. The evaluation is one company's deployment, mostly Microsoft 365 tools inside Copilot Tuning, and the big search gain is measured against a baseline that must commit at each write. The SDK is announced ("will open-source"), with no URL in the paper. This card read the introduction, background and conclusion closely; the theorems and evaluation tables are summarised from those sections.

## Links

- arXiv: https://arxiv.org/abs/2612.17637
- PDF: https://arxiv.org/pdf/2612.17637
