---
title: "Layered Context Architecture for AI Agent Development"
term: "Layered Context Architecture"
description: "Ground agents in multiple distinct context sources — schema, code, institutional knowledge, and persistent memory — rather than relying on any single signal."
aliases:
  - Agent Memory Patterns
  - Multi-Layer Context Grounding
tags:
  - context-engineering
  - agent-design
  - tool-agnostic
last_reviewed: 2026-06-13
maturity: established
---

# Layered Context Architecture

> Ground agents in multiple distinct context sources — schema, code, institutional knowledge, and persistent memory — rather than relying on any single signal.

Canonical web edition: https://agentpatterns.ai/context-engineering/layered-context-architecture/ · CC BY 4.0

Related lesson: [Every Token Has a Cost](https://learn.agentpatterns.ai/context-engineering/every-token-has-a-cost/) — this concept features in a hands-on lesson with quizzes.

!!! info "Also known as"
    Agent Memory Patterns, Multi-Layer Context Grounding

## Why schema alone is insufficient

Schema is necessary but not sufficient. Tables that look similar may differ in critical ways that only the pipeline code producing them clarifies, for example, whether a table includes first-party-only traffic or all traffic.

[OpenAI's data agent](https://openai.com/index/inside-our-in-house-data-agent/) demonstrates this. For a corpus of 70,000 datasets, schema metadata alone could not distinguish tables with similar names but different inclusion criteria. The difference lived in the transformation code.

## The six-layer model

OpenAI's data agent uses six context layers, aggregated offline and retrieved at runtime:

| Layer | What it provides |
|-------|-----------------|
| Table usage and lineage | Which queries use this table, what it feeds downstream |
| Human annotations | Notes, warnings, and clarifications added by data owners |
| Code-derived enrichment | Column meanings inferred from the pipeline code that produces them |
| Institutional knowledge | Launches, incidents, canonical metric definitions from wikis and Slack |
| Persistent memory | Corrections and constraints accumulated from prior agent interactions |
| Live runtime queries | Fresh values queried at request time for volatile data |

Each layer addresses blind spots in the others. Code enrichment fills the gap schema leaves. Institutional knowledge explains anomalies neither schema nor code captures. Memory surfaces corrections documented nowhere else.

## The coding agent analog

For a coding agent, the layers map to:

| Layer | Coding agent equivalent |
|-------|------------------------|
| File structure | Directory tree, module boundaries |
| Language server symbols | Types, interfaces, function signatures, references |
| Repository history | `git log`, commit messages, PR descriptions |
| ADRs and RFCs | Architecture decision records, design documents |
| Memory | Per-repo conventions the agent has learned from corrections |
| Live queries | Current build status, open issues, recent test results |

No single layer is complete. Types express intent but not rationale; git history records what changed but not why; ADRs record decisions but not the implementing code.

## Offline pipeline, runtime RAG

Loading all six layers per request is impractical. Volume exceeds any context window. The architecture separates concerns:

- Offline: aggregate all layers into normalized embeddings, refreshed on a schedule
- Runtime: retrieve the most relevant subset for the query via retrieval-augmented generation (RAG)

Latency stays predictable regardless of corpus size. The agent receives the context relevant to its task, not everything that might be.

A [survey of Agentic RAG architectures](https://arxiv.org/abs/2501.09136) confirms production systems combine heterogeneous sources — structured queries, semantic search, graph knowledge bases, and tool APIs — with specialized agents handling each source in parallel.

## Priority of layers

Layers are not equal. When a human annotation contradicts what the pipeline code suggests, the resolution order must be explicit. Human annotations typically take priority over code-derived enrichment, which takes priority over [schema inference](schema-guided-graph-retrieval.md). Persistent memory corrections outrank general institutional knowledge.

Document the resolution order. An agent that silently favors code over an annotation is wrong in exactly the cases the annotation exists to correct.

## Retrieval noise is real

More layers do not monotonically improve accuracy. An [arxiv analysis of RAG as noisy in-context learning](https://arxiv.org/abs/2506.03100) derives bounds showing retrieval gains shrink with more examples and can flip to hurt performance past a threshold. Practitioner reports on [RAG at scale](https://www.goml.io/blog/stanford-ai-research-rag-systems) describe precision drops beyond ~10,000 documents and collapse past ~50,000. Before adding a layer, confirm the blind spot it closes causes real production errors, not a theoretical gap.

## Example

The following TypeScript snippet shows a coding agent that retrieves context from multiple layers at runtime before answering a question about a function. Each layer fills a blind spot the previous one leaves.

```typescript
// runtime RAG: assemble context from multiple layers before calling the model
async function buildContext(symbolName: string): Promise<string[]> {
  const chunks: string[] = [];

  // Layer 1 — file structure and module boundaries (always available)
  const fileTree = await getDirectoryTree("src/");
  chunks.push(`File structure:\n${fileTree}`);

  // Layer 2 — language server: type signature and references
  const signature = await lspHover("src/", symbolName);
  const refs = await lspReferences("src/", symbolName);
  chunks.push(`Type signature:\n${signature}`);
  chunks.push(`Referenced in: ${refs.join(", ")}`);

  // Layer 3 — git history: what changed and why
  const log = await execGit(`log --oneline -10 -- src/ | grep ${symbolName}`);
  chunks.push(`Recent commits:\n${log}`);

  // Layer 4 — ADR / design docs: rationale
  const adr = await searchDocs(`docs/decisions/`, symbolName);
  if (adr) chunks.push(`Architecture note:\n${adr}`);

  // Layer 5 — persistent memory: corrections from prior sessions
  const memory = await readMemory(`corrections/${symbolName}.md`);
  if (memory) chunks.push(`Prior correction:\n${memory}`);

  return chunks;
}
```

Each `chunks.push` call adds a layer:

- The type signature tells the agent what the function accepts.
- The git log tells it what recently changed and why.
- The ADR captures the design rationale.
- The memory entry surfaces a correction that isn't recorded anywhere else.

No single layer would be sufficient. The type signature says nothing about the rationale, and the ADR says nothing about the current signature.

## When this backfires

The six-layer model is optimized for large, complex corpora. It carries real engineering overhead.

- Small corpora — a codebase that fits in a context window gains nothing from RAG latency. Loading directly is simpler and faster.
- Infrastructure cost — aggregation pipelines, embedding refresh, and vector stores add operational surface. For teams without existing data infrastructure, maintenance can outweigh accuracy gain.
- Layer staleness — when offline pipelines and live queries diverge (for example, an un-propagated schema change), the agent acts on [contradictory context](discoverable-vs-nondiscoverable-context.md).
- Priority rule complexity — as layers multiply, explicit priority rules get harder to maintain. An undocumented exception silently produces wrong answers that are difficult to trace.

A two-layer approach (schema + [live queries](retrieval-augmented-agent-workflows.md)) suffices for many agents. Add layers only when each source closes a production error, not a theoretical gap.

## FAQ

**Do more layers always improve accuracy?**

No. An [analysis of RAG as noisy in-context learning](https://arxiv.org/abs/2506.03100) derives bounds showing retrieval gains shrink as examples accumulate and can flip to hurt performance past a threshold, and practitioner reports on [RAG at scale](https://www.goml.io/blog/stanford-ai-research-rag-systems) describe precision dropping beyond roughly 10,000 documents and collapsing past 50,000. Confirm a layer closes a real production error first.

**When is the six-layer model overkill?**

When the corpus is small or the data infrastructure is not already in place. A codebase that fits in a context window gains nothing from RAG latency. Loading it directly is simpler and faster. Aggregation pipelines, embedding refresh, and vector stores add operational surface, and a two-layer approach of schema plus [live queries](retrieval-augmented-agent-workflows.md) suffices for many agents.

**What degrades as the number of layers grows?**

Two things. Layers go stale: when offline pipelines and live queries diverge — an un-propagated schema change, for instance — the agent acts on [contradictory context](discoverable-vs-nondiscoverable-context.md). And explicit priority rules get harder to maintain, so an undocumented exception silently produces wrong answers that are difficult to trace.

## Key Takeaways

- When tables or files with similar names or shapes behave differently, check the code that produces them; schema or file structure alone will not reveal the difference.
- Six context layers — usage/lineage, annotations, code enrichment, institutional knowledge, persistent memory, live queries — cover different blind spots; add one only after it closes a real production error, not a hypothetical gap.
- Use an offline aggregation pipeline and runtime RAG to keep latency predictable across large corpora.
- Define explicit priority when layers conflict; human annotations typically override inferred context.

## Related

- [Context Engineering: The Practice of Shaping Agent Context](context-engineering.md)
- [Retrieval-Augmented Agent Workflows](retrieval-augmented-agent-workflows.md)
- [Agent Memory Patterns: Learning Across Conversations](../patterns/agent-design/agent-memory-patterns.md)
- [Seeding Agent Context: Breadcrumbs in Code](seeding-agent-context.md)
- [Context Budget Allocation: Every Token Has a Cost](context-budget-allocation.md)
- [Discoverable vs Non-Discoverable Context](discoverable-vs-nondiscoverable-context.md)
- [Repository-Level Retrieval for Code Generation](repository-level-retrieval-code-generation.md)
- [Schema-Guided Graph Retrieval](schema-guided-graph-retrieval.md)
- [Organizational Context Layer for Agents](organizational-context-layer.md)
