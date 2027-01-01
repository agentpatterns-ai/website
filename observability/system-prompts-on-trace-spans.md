---
title: "Decide Whether System Prompts Belong on Trace Spans"
term: "System Prompts on Trace Spans"
description: "Claude Code 2.1.346 can put custom and appended system prompts on trace spans. Turn it on for one debug session, never fleet-wide, and know what the docs leave out."
tags:
  - observability
  - claude
aliases:
  - OTEL_LOG_SYSTEM_PROMPTS
  - system prompt capture in traces
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-13
maturity: emerging
---

# Decide Whether System Prompts Belong on Trace Spans

> Claude Code 2.1.346 can put custom and appended system prompts on trace spans. Leave that off unless one debugging session needs it.

Canonical web edition: https://agentpatterns.ai/observability/system-prompts-on-trace-spans/ · CC BY 4.0

Claude Code 2.1.346 added `OTEL_LOG_SYSTEM_PROMPTS`. The changelog says it "puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default" ([Claude Code changelog 2.1.346](https://code.claude.com/docs/en/changelog#2-1-346)). A span that carries the prompt makes a bad run easier to explain. It also copies the prompt into every backend that stores the span. Enable it for one debugging session, send the traces to a collector with short retention and a narrow reader list, and do not set it fleet-wide.

## What the docs say and leave out

The changelog line is the only primary source. On 2026-12-13 neither the [monitoring page](https://code.claude.com/docs/en/monitoring-usage) nor the [environment variables page](https://code.claude.com/docs/en/env-vars) names it. Four details are undocumented:

- The value the variable accepts.
- Which settings scopes honor it.
- The span and attribute that carry the prompt.
- Whether it depends on detailed beta tracing.

Check your installed build.

The same release added `error.type`, request settings, and tool names to spans. Failed turns now have the status error, so the changelog says to "check dashboards and alerts that count it" ([Claude Code changelog 2.1.346](https://code.claude.com/docs/en/changelog#2-1-346)).

## How it compares with the other content gates

"Spans redact user prompt text, tool input details, and tool content by default" ([monitoring reference](https://code.claude.com/docs/en/monitoring-usage#traces-beta)). Set `OTEL_LOG_USER_PROMPTS=1`, `OTEL_LOG_TOOL_DETAILS=1`, and `OTEL_LOG_TOOL_CONTENT=1` to include them.

| Gate | What it adds | Where it is documented |
|---|---|---|
| `OTEL_LOG_SYSTEM_PROMPTS` | Custom and appended system prompts on spans | Changelog line only |
| `OTEL_LOG_TOOL_DETAILS` | Bash commands, MCP and skill names, and tool input | [Monitoring reference](https://code.claude.com/docs/en/monitoring-usage#common-configuration-variables) |
| `OTEL_LOG_USER_PROMPTS` under detailed beta tracing | `user_system_prompt`: prompt text you supply, once per session | [Monitoring reference](https://code.claude.com/docs/en/monitoring-usage#new-context-gates) |
| `OTEL_LOG_RAW_API_BODIES` | Full request and response bodies, including the system prompt | [Monitoring reference](https://code.claude.com/docs/en/monitoring-usage#security-and-privacy) |

The new flag's wording matches the documented `user_system_prompt` attribute. Whether it replaces that route outside beta tracing is an open question.

Detailed beta tracing, which carries `user_system_prompt`, is for debugging: "Set `ENABLE_BETA_TRACING_DETAILED` only for debugging, not in production" ([monitoring reference](https://code.claude.com/docs/en/monitoring-usage#traces-beta)). `OTEL_LOG_RAW_API_BODIES=file:<dir>` keeps bodies off the telemetry stream by writing them to disk, and the docs say to ship that directory "with a log collector or sidecar rather than through the telemetry stream" ([monitoring reference](https://code.claude.com/docs/en/monitoring-usage#security-and-privacy)). Enabling `OTEL_LOG_RAW_API_BODIES` implies consent to everything `OTEL_LOG_USER_PROMPTS`, `OTEL_LOG_TOOL_DETAILS`, and `OTEL_LOG_TOOL_CONTENT` would reveal.

## Why it works

A trace backend can have a wider reader list than the repository that holds the prompt. The OpenTelemetry GenAI conventions say "Model instructions, user messages, and model outputs are considered sensitive and are often large in size" and should not be captured by default ([OpenTelemetry GenAI span conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)). Where telemetry volume is a concern or sensitive data needs secure handling in production, they recommend storing content externally: "Using external storage enables separate access controls." The specification has development status, and the changelog does not say the new flag follows it.

## When this backfires

- The backend has more readers than the repo. Rules in `--append-system-prompt` reach people without repo access.
- Managed settings set it for everyone. Every session's prompt is stored for the backend's retention window, and a secret pasted into a prompt persists there. Scope support is undocumented.
- The prompt is built at run time from user data or injected secrets. The span then holds per-user content. For tool arguments the docs say "configure your telemetry backend to filter or redact these attributes as needed" ([monitoring reference](https://code.claude.com/docs/en/monitoring-usage#security-and-privacy)). They say nothing equivalent for this flag.
- The fault sits in the built-in prompt. The changelog names custom and appended prompts only, so the flag likely shows nothing about the default one.
- The backend caps attribute size. The content limit names system prompts among the attributes it truncates, at 61440 UTF-16 code units by default; `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` changes it ([monitoring reference](https://code.claude.com/docs/en/monitoring-usage#common-configuration-variables)).
- The prompt is already versioned in the repo or the SDK call. Replaying the run with that version needs no second copy in the trace store.

## Key takeaways

- The flag is off by default and covers custom and appended prompts.
- Enable it for one session, to a restricted collector.
- Prefer the repo copy of the prompt when it explains the fault.

## Related

- [Agent Observability with OpenTelemetry and Trajectory Logging](agent-observability-otel.md) — enabling OTel on Claude Code and redacting tool details
- [Record the Request Side to Make a Transcript Replayable](request-side-transcript-recording.md) — the local-transcript route to the same request data
- [Subagent OTel Trace Correlation via agent_id Attribute](subagent-otel-trace-correlation.md) — another span attribute for debugging
- [Reader-Scoped Trace Views: When to Build Your Own UI](reader-scoped-trace-views.md) — who reads a trace store
