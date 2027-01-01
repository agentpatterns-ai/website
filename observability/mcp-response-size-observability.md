---
title: "MCP Response-Size Observability: Find Context-Heavy Tools"
term: "MCP Response-Size Observability"
description: "Measure the size of each MCP tool response on the server or the client, rank tools by P95 and total, and know where a byte count misstates context cost."
tags:
  - observability
  - mcp
  - tool-engineering
  - tool-agnostic
last_reviewed: 2026-12-27
maturity: emerging
---

# MCP Response-Size Observability: Find Context-Heavy Tools

> MCP response-size observability records the size of tool responses to show which tools are likely to use the most agent context.

Canonical web edition: https://agentpatterns.ai/observability/mcp-response-size-observability/ · CC BY 4.0

The size ranks tools usefully for text results. It is a proxy for tokens, and the client can shorten, save to a file, or defer what the server sent. It pays off when your server has enough tools and traffic that calling each one by hand no longer answers the question.

## Where to measure

You can measure at two points, and each sees something different.

| Point | Field | What it sees |
|-------|-------|--------------|
| Server span | `vercel.rpc.response.size` | One JSON-RPC response in bytes, compact UTF-8 JSON with envelope and `_meta` ([Vercel docs](https://vercel.com/docs/observability/mcp)) |
| Claude Code `tool_result` event | `tool_result_size_bytes` | The size of the tool result in bytes ([monitoring docs](https://code.claude.com/docs/en/monitoring-usage#tool-result-event)) |

The `vercel.rpc.response.size` attribute is vendor-specific. The [OpenTelemetry MCP server span](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/mcp/registry/spans/mcp.server.md) lists no size attribute. Its opt-in `gen_ai.tool.call.result` records the result content. The `mcp-handler` library, version 2.6.0 and later sets the attribute for you, and a server that emits its own spans can set it too ([Vercel docs](https://vercel.com/docs/observability/mcp)).

In `tool_result` events, Claude Code by default replaces the tool name of a user-configured MCP server with `mcp_tool`. Setting `OTEL_LOG_TOOL_DETAILS=1` puts the server and tool names in `tool_parameters`, and also logs tool arguments, which can be sensitive ([monitoring docs](https://code.claude.com/docs/en/monitoring-usage#audit-mcp-activity)). The docs do not say whether the size is taken before or after the client truncates or offloads a result.

## Which numbers to read

Read P95 and total together:

- P95 per tool shows which tools return large single responses.
- Total per tool shows which small responses add up through call volume.

Vercel added response sizes to its MCP Observability tab on 23 December 2026, in public beta ([changelog](https://vercel.com/changelog/mcp-observability-now-shows-response-sizes)). The tables show estimated tokens at 4 bytes per token by default, with a Bytes option. Vercel says to use the estimate "to compare tools and find large responses, not to calculate cost" ([Vercel docs](https://vercel.com/docs/observability/mcp)).

A Methods table lists each MCP method, including `tools/list` and `initialize`, which clients call before any tool runs ([changelog](https://vercel.com/changelog/mcp-observability-now-shows-response-sizes)). A large `tools/list` does not always reach the model. Claude Code defers tool definitions through tool search by default, though not on every model or deployment ([Claude Code MCP docs](https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search)).

Totals cover sampled spans only. For exact counts, set the sampling rate to 100% on the MCP route ([Vercel docs](https://vercel.com/docs/observability/mcp)).

## What to change

| Signal | Change |
|--------|--------|
| High P95 on a list or search tool | Add pagination, range selection, filtering, or truncation with sensible defaults ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)). See [token-efficient tool design](../token-engineering/token-efficient-tool-design.md). |
| Results that exceed your budget | Return a [PARTIAL result with a continuation handle](../tool-engineering/graceful-tool-output-truncation.md) |
| Large output the agent needs whole (Claude Code) | Raise that tool's [save-to-file threshold](../tool-engineering/mcp-result-persistence-annotation.md) |
| High total from many calls to one tool | Check for redundant calls, which can point to pagination or token limits that need resizing ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)) |

## Why it works

Large responses that an agent reads use up its context window ([Vercel changelog](https://vercel.com/changelog/mcp-observability-now-shows-response-sizes)). Before this release, Vercel's MCP tab showed call volume, failures, and latency, with no way to tell which tools or methods send the most data. A size recorded per tool answers that, so you know which tool to paginate or filter first.

## When this backfires

- Image and other base64 results rank high although they usually use far fewer tokens than their size suggests ([Vercel docs](https://vercel.com/docs/observability/mcp)).
- A result that repeats its data in `content` and `structuredContent` counts both copies, but a client might send only one ([Vercel docs](https://vercel.com/docs/observability/mcp)). The [MCP spec](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-11-25/server/tools.mdx) says a tool returning structured content should also return the serialized JSON as text.
- The client may never load what you measured. Claude Code caps MCP results at 25,000 tokens by default. It also saves a successful result with no image content to a file once it passes 50,000 characters, when the call completes in the foreground. A tool that declares its own size annotation changes both limits for text ([Claude Code MCP docs](https://code.claude.com/docs/en/mcp#mcp-output-limits-and-warnings)).
- A small server can be checked once by calling each tool and reading the output. A standing dashboard adds instrumentation for a number that only approximates tokens.
- A hard response cap with pagination on every tool may be enough without telemetry. Add measurement when you cannot tell which tools need work.

## Example

Vercel's CLI reports P95 response size per tool over the last hour ([Vercel docs](https://vercel.com/docs/observability/mcp)):

```bash
vercel metrics vercel.rpc.response_size_bytes \
  --project your_project_name \
  --aggregation p95 \
  --query 'protocol:"mcp" AND method:"tools/call"' \
  --group-by target \
  --since 1h
```

Total bytes per method over 24 hours shows how much `tools/list` and `initialize` send next to `tools/call`:

```bash
vercel metrics vercel.rpc.response_size_bytes \
  --project your_project_name \
  --aggregation sum \
  --query 'protocol:"mcp"' \
  --group-by method \
  --since 24h
```

## Key Takeaways

- Before you compare tools, check that your spans carry the size and that the MCP route is sampled the way you expect.
- Treat a server-side ranking as a list of suspects, then check what your main client does with each large result.
- The size attribute is vendor-specific, so check what your backend reads before you rely on it.

## Related

- [Context-Usage Attribution: Per-Source Breakdown of Agent Context](context-usage-attribution.md) — the client-side view that shows MCP returns as one slice
- [Context-Window Diagnostic Tooling](../context-engineering/context-window-diagnostic-tooling.md) — per-tool attribution in a developer's session
- [Token-Efficient Tool Design](../token-engineering/token-efficient-tool-design.md) — how to shrink a heavy tool's output
- [MCP Client Design](../tool-engineering/mcp-client-design.md) — host-side handling of MCP servers
