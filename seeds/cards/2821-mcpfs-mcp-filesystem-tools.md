---
title: "mcpfs: MCP Filesystem Tools"
authors:
  - "OpenAI"
year: 2026
venue: "GitHub repository (open-source developer demo, Apache-2.0), created 1 Dec 2026"
arxiv: null
doi: null
source: "https://github.com/openai/mcpfs"
version_reviewed: "main at its single initial commit (pushed 2026-12-01 UTC); README read in full 2026-12-06"
topics:
  - "agent-harness-runtime"
  - "model-vs-harness"
  - "agent-tokenization-and-caching"
  - "mcp"
  - "continual-agent-skills"
seed_rank: 2821
seed_batch: "frontier-2026-12-06"
reviewed: "2026-12-06"
pool: "agents"
relevance_score: 7
lineage: agent-harness-runtime
cites:
  - title: "mcpfs: MCP Filesystem Tools"
    url: "https://github.com/openai/mcpfs"
    year: 2026
    arxiv: null
    doi: null
  - title: "MCP Skills extension"
    url: "https://skills.extensions.modelcontextprotocol.io/"
    year: 2026
    arxiv: null
    doi: null
---

# mcpfs: MCP Filesystem Tools

## One-sentence takeaway

OpenAI's mcpfs mounts one or more MCP servers as a read-only Linux filesystem (FUSE locally, or vhost-user virtio-fs into a VM guest): resources and skills become files, every tool becomes an executable Bash script whose schema and help sit in comments, and a local `search` command greps the catalog without making an MCP request, so an agent that only has a shell can discover and call MCP tools with ordinary Unix commands.

## Why it matters here

It is a concrete, buildable answer to the harness-cost problem in 2799 (HarnessTax): tool definitions the model never calls are a large share of short-task cost, and here tool schemas live on disk instead of in the prompt, read with `--help` or `cat` only when needed. That is the same progressive-disclosure move as skills, and it fits the shell-only harness direction of 2778 (Freehand). It also helps prefix caching: the tool catalog no longer has to sit at the start of the prompt, where adding or removing a tool invalidates the cache. The virtio-fs path puts the MCP credentials in the host daemon instead of the guest, but any guest process that can run a mounted tool can act with them. None of these comparisons are made in the README; they are this card's reading.

## Key ideas

- **Namespace.** `tools/`, `resources/`, `skills/` and a root `search`, per server and as merged views; name collisions become `server:tool`. URIs map to paths with percent-encoding, `~value` for a resource that is also a parent, `~opaque`/`~empty`/`~suffix` escapes, and SHA-256 names for overlong paths. The original URI, schemas, skill frontmatter and digest are exposed as `user.mcp.*` xattrs.
- **Tools as executables.** Each tool script embeds name, description and JSON schemas as comments (`--help` prints them). Arguments go in as `--name VALUE`, as one JSON object, or as JSON on stdin. Output is `structuredContent` if present, otherwise the content array, or verbatim text for a single text block. Nonzero exit on tool, protocol or input errors.
- **Invocation ABI.** The local helper encodes arguments and drives three ioctls on the opened script (APPEND 4 KiB frames, RUN, NEXT); the daemon selects the tool by inode. Reading a script never runs it. Arguments are capped at 8 MiB, and calls start cancelling after 5 s without a response (the README warns a timed-out tool may already have changed remote state).
- **Skills with integrity.** Follows the MCP Skills extension's paginated manifests and verifies advertised SHA-256 digests and sizes on open. Skill files are plain non-executable data, hard-linked between `resources/` and `skills/`.
- **Caching and budgets.** Per server: up to 256 entries / 16 MiB of resource and skill content, 30 s TTL (a shorter server `ttlMs` wins). Any tool call clears that server's cache, and resource subscriptions watch up to 8 recent URIs. Discovery runs once per mount (remount to refresh names and schemas) and is capped at 262,144 projected nodes and a 64 MiB catalog budget. Each virtio-fs connection allows up to 8 deferred opens, 8 tool calls and 1,024 open files.

## Caveats

The README calls it "a developer demo" that is "not production ready", to be used only with trusted MCP servers: mounting processes the catalog immediately, and one slow server delays startup for the whole mount. There is no evaluation, so no token-cost or success-rate numbers exist. Tool schemas are frozen at mount time. Prompts, sampling, elicitation and interactive OAuth have no filesystem mapping, and only Linux hosts and guests are supported. It is a single-commit release, and the surface may change.

## Links

- Repository and README: https://github.com/openai/mcpfs
- MCP Skills extension: https://skills.extensions.modelcontextprotocol.io/
