---
title: "PostToolUse Output Replacement: Hooks That Rewrite Tool Results"
term: "PostToolUse Output Replacement"
description: "A PostToolUse hook can replace what the model sees from any successful tool call via updatedToolOutput — redacting secrets, compressing output, normalizing platforms, or injecting structured annotations before the model reasons over the result."
tags:
  - tool-engineering
  - claude
  - security
  - hooks
last_reviewed: 2026-06-13
maturity: adopted
---

# PostToolUse Output Replacement: Hooks That Rewrite Tool Results

> `PostToolUse` hooks replace the result the model sees from any successful tool call via `updatedToolOutput` — enabling secret redaction, output compression, and platform normalization.

Canonical web edition: https://agentpatterns.ai/tool-engineering/posttooluse-output-replacement/ · CC BY 4.0

## The capability

Claude Code v2.1.121 (April 28, 2026) extended `PostToolUse` hooks to replace tool output for all tools, generalizing what was previously MCP-only ([changelog](https://code.claude.com/docs/en/changelog)). The hook returns `hookSpecificOutput.updatedToolOutput`, and Claude receives that value instead of the tool's result. The value must match the tool's output shape. The change covers only what Claude sees: the tool has already run, and OpenTelemetry tool spans and analytics events capture the original output before the hook runs ([PostToolUse decision control](https://code.claude.com/docs/en/hooks#posttooluse-decision-control)).

This is distinct from the two pre-existing modes:

| Mode | Field returned | What the model sees |
|------|----------------|---------------------|
| Observe | (no JSON output) | Original result |
| Augment | `additionalContext` | Original result + appended context |
| Replace | `updatedToolOutput` | Hook's value only |

`additionalContext` and `updatedToolOutput` can be returned together. `decision: "block"` can also be combined with either to add a `reason` next to the tool result. To end the turn, return `continue: false` ([PostToolUse decision control](https://code.claude.com/docs/en/hooks#posttooluse-decision-control), [JSON output](https://code.claude.com/docs/en/hooks#json-output)).

## When to replace

Replacement is the right mode when the original output is unsafe or unhelpful for the model to reason over directly:

- Secret redaction. Output contains tokens, keys, or PII the model should not see or echo. Asking the model to redact post-hoc fails — the secret has already entered context.
- Output compression. Long shell output (test runners, build logs) consumes context budget. A hook-side summary keeps budget for downstream reasoning, as in [Terminal Output Compression](terminal-output-compression.md).
- Platform normalization. A hook rewrites BSD versus GNU output divergence to a canonical form, so the model's parsing logic works on both.
- Structured annotation injection. Wrap an MCP tool's output in a small envelope (`{"summary": "...", "raw": "..."}`) the model can parse, returned as a string.

For formatting or logging, observe-only `PostToolUse` is the right tool. For advisories, return `additionalContext`. See [Auto-Formatting](../tools/claude/posttooluse-auto-formatting.md) and [BSD/GNU Detection](posttooluse-bsd-gnu-detection.md).

## Hook shape

The input includes `tool_name`, `tool_input`, and `tool_response`, the result the tool returned ([PostToolUse input](https://code.claude.com/docs/en/hooks#posttooluse-input)). Its schema depends on the tool; for `Bash` it is an object. The optional `duration_ms` field arrived in v2.1.119 ([Claude Code changelog](https://code.claude.com/docs/en/changelog)):

```json
{
  "session_id": "abc123",
  "hook_event_name": "PostToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "kubectl get secrets -o yaml" },
  "tool_response": {
    "stdout": "apiVersion: v1\nkind: Secret\ndata:\n  token: c2VjcmV0...",
    "stderr": "",
    "interrupted": false,
    "isImage": false
  },
  "duration_ms": 420
}
```

The hook returns:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "updatedToolOutput": {
      "stdout": "apiVersion: v1\nkind: Secret\ndata:\n  token: <REDACTED>",
      "stderr": "",
      "interrupted": false,
      "isImage": false
    }
  }
}
```

A replacement that does not match a built-in tool's shape can be ignored, and Claude then gets what the tool returned. In a Cowork cloud session, Claude Code ignores the field for some tools, such as `AskUserQuestion` and `ExitPlanMode`. An MCP tool takes a string or an array of content blocks ([PostToolUse decision control](https://code.claude.com/docs/en/hooks#posttooluse-decision-control)).

## Relationship to adjacent primitives

PostToolUse replacement is the harness-side counterpart to the [MCP `_meta` persistence annotation](mcp-result-persistence-annotation.md). The server-side annotation raises the size a text result can reach before Claude Code saves it to a file ([Claude Code MCP](https://code.claude.com/docs/en/mcp#raise-the-limit-for-a-specific-tool)). The local hook decides what the result looks like to the model.

| Control point | Owner | Decides |
|---------------|-------|---------|
| `_meta["anthropic/maxResultSizeChars"]` | MCP server | How large a text result can be before it is saved to a file |
| `updatedToolOutput` | Local hook | What the model sees in place of the actual result |
| `additionalContext` | Local hook | Extra text appended alongside the result |
| `decision: "block"` + `reason` | Local hook | A `reason` shown to Claude next to the result |

The two controls act on different things: an MCP server raises its tool's persist-to-disk threshold, and a local hook changes what Claude sees.

## Example

A `PostToolUse` hook on `Bash` redacts AWS access keys and bearer tokens from a successful command's output before the model sees it. It does not cover a failed command: `PostToolUse` does not run, and `PostToolUseFailure` has no field that replaces the error ([hooks reference](https://code.claude.com/docs/en/hooks#posttoolusefailure-decision-control)). By default, output past about 30,000 characters is also saved to a file that this hook does not rewrite ([Bash output limits](https://code.claude.com/docs/en/tools-reference#output-limits)).

`.claude/hooks/redact-secrets.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

INPUT=$(cat)
OUTPUT=$(echo "$INPUT" | jq -c '.tool_response')

REDACTED=$(echo "$OUTPUT" | jq -c 'walk(if type == "string" then
    gsub("AKIA[0-9A-Z]{16}"; "<AWS_ACCESS_KEY_REDACTED>")
    | gsub("(?<s>[Bb]earer) [A-Za-z0-9._~+/=-]+"; "\(.s) <TOKEN_REDACTED>")
  else . end)')

# Only emit updatedToolOutput if redaction actually changed something
if [ "$OUTPUT" != "$REDACTED" ]; then
  printf '%s' "$REDACTED" | jq \
    '{hookSpecificOutput: {hookEventName: "PostToolUse", updatedToolOutput: .}}'
fi
```

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/redact-secrets.sh" }
        ]
      }
    ]
  }
}
```

## When this backfires

Replacement is the sharpest mode of `PostToolUse` and the easiest to misuse. Four conditions make it worse than the alternative:

- Lossy summarization drops the field the model needs next. Compressing 50KB of test output to "200 lines, 3 errors" works until the model needs the exact line number from line 47 — which is no longer in context. Prefer `additionalContext` for hints layered onto the full output unless context budget is the actual bottleneck.
- Concurrent hooks race on the same tool. Multiple `PostToolUse` hooks registered on the same matcher each return their own `updatedToolOutput`. The docs do not guarantee deterministic merge order. The same race is documented for `PreToolUse` `updatedInput` ([Hooks and Lifecycle Events](hooks-lifecycle-events.md)). Register at most one rewriting hook per matcher.
- Silent error masking. A redactor that strips stderr-style fragments to make output cleaner can hide real failures from the model — the tool succeeded by exit code, the hook sanitized the output, and the model never sees the warning that would have triggered a fix. Test rewrite rules against actual failure transcripts before deploying.
- The model never sees the original. If the hook strips a warning that would have identified a bug, the model cannot act on it. Keep rewrites minimal and reversible (regex substitution, not summarization) and test rewrite rules against actual failure transcripts before deploying.

## Key Takeaways

- `hookSpecificOutput.updatedToolOutput` overwrites the model's view of a successful call's output, for any tool, as of Claude Code v2.1.121; previously MCP-only.
- The hook reads `tool_response`; its replacement must match the tool's output shape.
- Telemetry still captures the original output.
- Replace is the right mode for secret redaction, compression, normalization, and structured envelopes; observe-only or `additionalContext` covers everything else.
- `updatedToolOutput`, `additionalContext`, and `decision: "block"` can be combined in a single hook response.
- Concurrent hooks on the same matcher race — register at most one rewriting hook per tool.

## Related

- [Hooks and Lifecycle Events: Intercepting Agent Behavior](hooks-lifecycle-events.md)
- [Hook Catalog: Guardrails, Sandboxing, and CLI Enforcement](hook-catalog.md)
- [PostToolUse Hooks: Auto-Formatting on Every File Edit](../tools/claude/posttooluse-auto-formatting.md)
- [PostToolUse Hook for BSD/GNU CLI Incompatibilities](posttooluse-bsd-gnu-detection.md)
- [MCP Tool Result Persistence via _meta Annotation](mcp-result-persistence-annotation.md)
- [Conditional Hook Execution: Filter Hooks by Tool Pattern](conditional-hook-execution.md)
- [Hooks for Enforcement vs Prompts for Guidance](../instructions/hooks-vs-prompts.md)
- [Managed PostToolUse Hooks Skip Refused Tool Calls](../tools/claude/managed-posttooluse-skips-refused-calls.md)
