---
title: "MCP Tool Result Persistence via _meta Annotation"
description: "An MCP server raises the size at which Claude Code saves one tool's text result to a file, with the _meta['anthropic/maxResultSizeChars'] annotation."
term: "MCP Tool Result Persistence via _meta Annotation"
tags:
  - tool-engineering
  - context-engineering
  - claude
  - mcp
last_reviewed: 2026-12-19
maturity: adopted
---

# MCP Tool Result Persistence via _meta Annotation

> Claude Code lets an MCP server raise the size at which one tool's text result is saved to a file, up to 500,000 characters.

Canonical web edition: https://agentpatterns.ai/tool-engineering/mcp-result-persistence-annotation/ · CC BY 4.0

## What the annotation does

By default, Claude Code saves a successful MCP result with no image content to a file once it is longer than 50,000 characters, and puts a file reference in the conversation. A server raises that threshold for one tool by setting `_meta["anthropic/maxResultSizeChars"]` on the tool, up to a ceiling of 500,000 characters ([Claude Code MCP docs](https://code.claude.com/docs/en/mcp#raise-the-limit-for-a-specific-tool)). For text content, `MAX_MCP_OUTPUT_TOKENS` then does not apply. Image data is still subject to that token limit.

The annotation changes how a result arrives. It is not documented to change what happens to the result later. Compaction summarizes the conversation history ([context window](https://code.claude.com/docs/en/context-window#what-survives-compaction)), and neither page exempts an annotated result, so plan for it to be summarized with the rest (inference).

```mermaid
graph TD
    A[MCP server declares the tool] --> B[Claude Code calls the tool]
    B --> C{Text longer than the tool's threshold?}
    C -->|No| D[Full result enters the conversation]
    C -->|Yes| E[Result saved to a file, reference enters the conversation]
```

## Where it lives in the MCP shape

MCP reserves the `_meta` property as a vendor-namespaced extension point for metadata that travels with a payload ([MCP specification — _meta](https://modelcontextprotocol.io/specification/2025-06-18/basic)). Claude Code reads the key from the tool's entry in the `tools/list` response, not from the result ([Claude Code MCP docs](https://code.claude.com/docs/en/mcp#raise-the-limit-for-a-specific-tool)):

```json
{
  "name": "get_schema",
  "description": "Returns the full database schema",
  "_meta": {
    "anthropic/maxResultSizeChars": 200000
  }
}
```

The server makes the choice once per tool. It applies to every call of that tool.

## When to set it

A large result in the conversation costs window budget. Transformer attention is computed across all tokens in the window, and [Anthropic documents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) that attention spreads thin as context grows. Set the annotation only when the output meets all three conditions:

| Condition | Example |
|-----------|---------|
| Reference material the agent needs whole | Database schema, generated API spec, config dump |
| Verbatim fidelity matters | Column names, types, constraints that must not be paraphrased |
| Reading it from a file in parts would be worse | The agent reasons across the whole document at once |

## When not to set it

- Results the agent can search. The default file reference lets it read or grep the parts it needs. Manus's [file-system-as-memory pattern](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) generalizes this.
- Blanket defaults. Annotating every tool inflates context for sessions that did not need the payload, accelerating [dumb-zone](../context-engineering/context-window-dumb-zone.md) onset on smaller-window models.
- Results the server can filter. Returning less is cheaper than raising the threshold.

## Tool design implication

The annotation creates a natural split in MCP server tool design: small default outputs versus opt-in large-reference outputs.

- Default tools return a semantic, filtered response ([Semantic Tool Output](semantic-tool-output.md)) — summary fields, human-readable values, no annotation.
- A companion tool returns the large reference payload and declares `maxResultSizeChars`. The agent picks it when it needs the whole document.

## Differentiation from adjacent primitives

| Primitive | Scope | Who decides |
|-----------|-------|-------------|
| `_meta["anthropic/maxResultSizeChars"]` | One tool's text results | MCP server author |
| `MAX_MCP_OUTPUT_TOKENS` | Text from tools that declare no limit, and image data from any tool | User / environment |
| [PostToolUse output replacement](posttooluse-output-replacement.md) | What Claude sees from a matched call | Hook author |
| Filesystem offload | Per output | Tool author (write to disk, re-read on demand) |

## Example

An MCP server exposes two tools against a production database:

- `describe_tables` — returns short table summaries for browsing. No annotation.
- `dump_full_schema` — returns the complete `CREATE TABLE` DDL for selected tables. Declares `_meta["anthropic/maxResultSizeChars"]: 500000` because the agent reasons about column names, types, and constraints across the whole schema.

```python
# Pseudocode — the tool's tools/list entry carries the annotation
Tool(
    name="dump_full_schema",
    description="Returns full DDL for the selected tables",
    inputSchema=TABLES_SCHEMA,
    _meta={"anthropic/maxResultSizeChars": 500000},
)
```

A 400,000-character result from `dump_full_schema` then enters the conversation instead of being saved to a file. Compaction can still summarize it later, so the agent calls the tool again if it needs the exact column types (inference).

## Key Takeaways

- `_meta["anthropic/maxResultSizeChars"]` raises the save-to-file threshold for one tool's text results, from 50,000 characters to at most 500,000.
- The server declares it on the tool in `tools/list`, so it applies to every call of that tool.
- Do not count on it to carry a result through compaction.
- Set it only for reference material the agent needs whole.
- Keep a small default output and put the large reference behind its own tool.

## Related

- [MCP Server Design](mcp-server-design.md)
- [Semantic Tool Output](semantic-tool-output.md)
- [Token-Efficient Tool Design](../token-engineering/token-efficient-tool-design.md)
- [Manual Compaction as Dumb Zone Mitigation](../context-engineering/manual-compaction-dumb-zone-mitigation.md)
- [Context Window Dumb Zone](../context-engineering/context-window-dumb-zone.md)
- [Context Compression Strategies](../context-engineering/context-compression-strategies.md)
- [MCP Client/Server Architecture](mcp-client-server-architecture.md)
- [PreCompact Hook: Vetoing Compaction at Lifecycle Boundaries](precompact-hook-compaction-veto.md)
