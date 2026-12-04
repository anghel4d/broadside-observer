---
title: "Which Read Supplied That Reply? Auditing Shared and Cached MCP Work"
authors:
  - "Jie Pan"
  - "Weicheng Wang"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2612.04590"
doi: null
source: "https://arxiv.org/abs/2612.04590"
version_reviewed: "v1 (2 Dec 2026), arXiv HTML read (introduction, audit model, evidence boundaries, limitations, conclusion)"
topics:
  - "provenance-first-agent-memory"
  - "tool-result-caching"
  - "mcp"
  - "agent-observability"
  - "audit-provenance"
seed_rank: 2804
seed_batch: "frontier-2026-12-04"
reviewed: "2026-12-04"
pool: "agents"
relevance_score: 7
cites:
  - title: "Which Read Supplied That Reply? Auditing Shared and Cached MCP Work"
    url: "https://arxiv.org/abs/2612.04590"
    year: 2026
    arxiv: "2612.04590"
    doi: null
  - title: "Model Context Protocol specification"
    url: "https://modelcontextprotocol.io/"
    year: 2025
    arxiv: null
    doi: null
  - title: "OpenTelemetry"
    url: "https://opentelemetry.io/"
    year: 2025
    arxiv: null
    doi: null
see:
  - "1018-correct-is-not-governed-provenance-integrity-in-agentic-workflows"
  - "2782-when-nothing-announces-the-change-derivation-certificate-memory-under-si"
  - "2779-everything-is-a-commit-git-harness-a-git-native-coding-agent-harness"
---

# Which Read Supplied That Reply? Auditing Shared and Cached MCP Work

## One-sentence takeaway

A correct MCP tool reply does not say whether the tool read the file, joined another caller's in-flight read, or returned an older cached fill, so the paper separates initiator, executor, recipient and fill, checks what released MCP stacks actually record against independent OS, cache and delivery records, and finds that native tracing recovers ordinary delegation when spans are retained, a stock cache flag separates later hits but lumps a pending joiner with the caller that started the work, and a complete write history (or an application-supplied producer reference that survives the cache path) identifies the fill.

## Why it matters here

Provenance-first agent memory needs the same distinction at the tool layer: "the agent saw X" is not "X was freshly read from source S at version V". As agents share tool caches and deduplicate concurrent calls, provenance must record which execution produced a result and who received it, or invalidation and audit become guesswork. This card pairs with 2782 (premise certificates under silent drift) and 1018 (correct is not governed): those ask whether a remembered fact is still valid; this one asks which physical work a reply came from. The bridges are this card's reading.

## Key ideas

- **Four identities.** Initiator (request that caused the work), executor (downstream call that performed it), recipient (caller verified to have received the result; pending joiners and later readers are distinct roles), and fill (the stored result instance; two fills can share bytes and a cache key). Source version is recorded only when independent evidence shows what was opened.
- **Three evidence boundaries.** Reply records (IDs, success, documented metadata), OS operation events (a Tracee-observed file open counts work but names no MCP caller), and request traces (ancestry if the spans were retained). Correct inference from complete history earns credit; missing data is "unknown", not a failure or a policy violation.
- **Systems tested.** Native OpenTelemetry in the MCP SDK and FastMCP, the released Academic Tools MCP server, and non-MCP positive controls Flowcept and Cromwell.
- **Findings.** Delegation is recoverable from standard tracing; Academic Tools' "cached" flag correctly means "read the completed artifact from disk" but cannot tell the pending follower from the initiator; across ten FastMCP runs a complete successful write history identified every verified fill and an application-supplied producer reference survived the native cache path; keeping only the ancestors of selected spans preserved all tested delegation paths with a smaller record.
- **Operational point.** If a cached result must be invalidated, its producer identifies the fill to inspect; a list of successful replies does not.

## Caveats

Read-only workloads, not a sample of production agents; the ten repeated runs are one FastMCP configuration on one workload; the Academic Tools upstream is a synthetic fixture with controlled overlap; the Flowcept and Cromwell controls are not MCP runs. Honest implementations are assumed (no forged traces or lying tools), and eviction and runtime overhead are not evaluated. The paper claims an evidence boundary, not a new protocol primitive. Relevance is moderate: an audit study rather than a memory system.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.04590
- PDF: https://arxiv.org/pdf/2612.04590
- HTML full text: https://arxiv.org/html/2612.04590
