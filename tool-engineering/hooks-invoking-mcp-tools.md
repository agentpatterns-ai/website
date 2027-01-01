---
title: "Hooks Invoking MCP Tools: Closing the Loop Between Policy and Tool Execution"
term: "Hooks Invoking MCP Tools"
description: "Claude Code mcp_tool hooks call a tool on an MCP server. From v2.1.353, a lost connection or session blocks the action in some cases if onFailure is unset."
aliases:
  - mcp_tool hook action
  - MCP tool hook handler
tags:
  - tool-engineering
  - security
  - claude
  - mcp
  - hooks
last_reviewed: 2026-12-20
maturity: adopted
---

# Hooks Invoking MCP Tools: Closing the Loop Between Policy and Tool Execution

> Claude Code hooks can call MCP tools. With `onFailure` unset, a lost server connection or session blocks the action in some cases (v2.1.353 or later).

Canonical web edition: https://agentpatterns.ai/tool-engineering/hooks-invoking-mcp-tools/ · CC BY 4.0

## What the primitive is

Claude Code v2.1.118 (2026-04-23) added `mcp_tool` as a hook handler kind ([Claude Code changelog](https://code.claude.com/docs/en/changelog#2-1-118)). A hook record names a configured MCP server and a tool on it, and can pass an `input` map with `${path}` substitution ([hooks reference](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields)).

| Field | Required | Description |
|-------|----------|-------------|
| `server` | yes | Name of a configured MCP server. The hook never starts an OAuth flow, so authenticate the server first ([hooks reference](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields)) |
| `tool` | yes | Name of the tool to call on that server |
| `input` | no | Arguments passed to the tool. String values support `${path}` substitution from the hook's JSON input, such as `"${tool_input.file_path}"` |
| `onFailure` | no | `"continue"` or `"block"`. See [the failure mode](#failure-mode-set-onfailure). On `mcp_tool` hooks it requires Claude Code v2.1.328 or later |

To block an action or add context for Claude, have the tool return a single text content item that contains only a JSON output object ([hooks reference](https://code.claude.com/docs/en/hooks#how-the-tools-result-is-read)).

## Why it works

An `mcp_tool` hook calls a tool on a configured MCP server ([hooks reference](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields)), so the hook needs no script that runs its own MCP client. This is the [MCP Runtime Control Plane](../security/mcp-runtime-control-plane.md) pattern, run inside the harness rather than in front of it as a gateway.

## Two canonical uses

### `PreToolUse` policy consult

A `PreToolUse` hook on `Bash` calls a policy MCP server, which inspects the command and returns an allow/deny `hookSpecificOutput`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "policy",
            "tool": "evaluate_command",
            "input": {
              "command": "${tool_input.command}"
            }
          }
        ]
      }
    ]
  }
}
```

The policy server's response is a JSON document with `permissionDecision: "deny"` and a `permissionDecisionReason` — exactly the shape a command hook produces ([hooks reference](https://code.claude.com/docs/en/hooks)).

### `PostToolUse` audit

A `PostToolUse` hook calls an audit MCP server, recording the edited file path without spawning a shell:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "audit",
            "tool": "record_event",
            "input": {
              "file_path": "${tool_input.file_path}"
            }
          }
        ]
      }
    ]
  }
}
```

This matches Claude Code's own security-scan example ([hooks reference](https://code.claude.com/docs/en/hooks)). `PostToolUse` input also carries `duration_ms` (added in v2.1.119), the tool's execution time ([Claude Code changelog](https://code.claude.com/docs/en/changelog)). Pass it in `input` as `"${duration_ms}"` if the audit server needs it.

## Decision loop

```mermaid
sequenceDiagram
    participant Agent
    participant Harness
    participant Policy as Policy MCP Server
    participant Tool as Bash
    Agent->>Harness: tool call (Bash, command)
    Harness->>Policy: evaluate_command(command)
    Policy-->>Harness: hookSpecificOutput { allow | deny }
    alt allow
        Harness->>Tool: execute
        Tool-->>Harness: result
        Harness-->>Agent: result
    else deny
        Harness-->>Agent: deny + reason (no execution)
    end
```

## Failure mode: set `onFailure`

With `onFailure` unset, a failed hook does not stop the action on most events. The hooks reference says "On most events, when a hook fails or times out, Claude Code still carries out the action" ([hooks reference](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)), and a tool that returns `isError: true` "produces a non-blocking error and execution continues" ([hooks reference](https://code.claude.com/docs/en/hooks#how-the-tools-result-is-read)).

Claude Code v2.1.353 added an exception. It changed `mcp_tool` hooks "to block the action they guard in some cases when their server's connection or session is lost" ([changelog](https://code.claude.com/docs/en/changelog#2-1-353)). The entry does not say which cases. As of 20 December 2026, the hooks reference does not describe the exception.

So set the field on every `mcp_tool` hook. On these hooks it needs v2.1.328 or later ([hooks reference](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)):

- `"block"` on a gate that must deny. The v2.1.353 exception covers only some lost-connection or lost-session cases.
- `"continue"` on an audit or advisory hook that should not stop work when its server is lost. The v2.1.353 entry gives it as the way "to let the action go ahead".

A blocking policy hook looks like this:

```json
{
  "type": "mcp_tool",
  "server": "policy",
  "tool": "evaluate_command",
  "input": { "command": "${tool_input.command}" },
  "onFailure": "block"
}
```

With `"block"` set, a failure does what exit code 2 does on that event, except on `PermissionRequest`, where it denies the request. So a `PreToolUse` failure blocks the tool call ([hooks reference](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)). For an `mcp_tool` hook these count as failures:

- The server isn't connected, or its tool returns an error.
- The hook reaches its `timeout`.
- The JSON output can't be parsed or fails schema validation.
- On an event such as `PreToolUse` or `UserPromptSubmit`, a non-empty answer, unless it's `{}` or JSON that sets a hook output field other than `reason`.

The last rule bites a policy server that answers in plain text: with `"block"` set on those events, every such answer counts as a failure and blocks the call.

The field does not cover everything:

- It has no effect on `Stop`, `SubagentStop`, `TaskCompleted`, and `TeammateIdle` hooks.
- In Code Mode, `PreToolUse` timeouts work differently ([hooks reference](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)). Since 2.1.329 a `PreToolUse` hook that errors "no longer refuses a script's tool call, as outside Code Mode", so a hook that must refuse sets `"onFailure": "block"` ([changelog](https://code.claude.com/docs/en/changelog#2-1-329)). The Code Mode page names only `command` and `http` hooks for this ([Code Mode](https://code.claude.com/docs/en/code-mode)), so test an `mcp_tool` gate on your version. See [Code Mode scripts](../security/per-hook-failure-mode.md#code-mode-scripts).
- When Claude Code can't read the tool's answer because it is too large, the hooks reference says that on `PreToolUse` Claude Code "refuses the tool call the hook was checking" ([hooks reference](https://code.claude.com/docs/en/hooks#how-the-tools-result-is-read)).

Where you cannot require v2.1.328, an out-of-process gateway in front of your MCP servers can still gate MCP tool calls. It sees MCP traffic only, so it cannot replace the `Bash` gate above ([MCP Runtime Control Plane](../security/mcp-runtime-control-plane.md#when-this-backfires)).

## When this backfires

- Critical-deny use cases: with `onFailure` unset, a tool error does not block, and outside Code Mode neither does a timeout on `PreToolUse` ([hooks reference](https://code.claude.com/docs/en/hooks#timeouts)). Set `"onFailure": "block"` on any hook that must deny, and run v2.1.328 or later.
- Advisory hooks left unset: from v2.1.353, a lost server can stop the guarded action in some cases. On a fleet with mixed versions, one config can behave two ways. Set `"onFailure": "continue"` where work should go on.
- Blocking on failure stops calls: with `"block"` set on a `PreToolUse` hook, a timeout or a non-empty answer that is neither `{}` nor JSON setting a hook output field other than `reason` also blocks the call. A slow or plain-text policy server then stops matched calls.
- Latency on every matched call: each call waits on a synchronous MCP round-trip plus the server's own work. A slow `PreToolUse` `mcp_tool` hook delays every matched call, the same way a slow shell hook would ([hook lifecycle events](hooks-lifecycle-events.md)).
- Setup events: `SessionStart` at launch, including with `--continue` or `--resume`, and every `Setup` event fire before the session's MCP servers are available to hooks. Claude Code skips their `mcp_tool` hooks without calling the tool, so use a `type: "command"` hook on `SessionStart` for anything the session needs at launch ([hooks reference](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields)).
- Invalid output: if the tool's answer is JSON that can't be parsed or fails schema validation, its fields are not applied. The run is a non-blocking error and the action goes ahead, unless the hook is one whose failure blocks the action ([hooks reference](https://code.claude.com/docs/en/hooks#exit-code-0)).

## Key Takeaways

- `type: "mcp_tool"` lets a hook call an MCP server's tool directly with `server`, `tool`, and `${path}`-substituted `input`.
- Return a single text content item that holds only a JSON output object to drive a permission decision.
- With `onFailure` unset, a failed hook does not stop the action on most events. From v2.1.353, a lost server connection or session blocks it in some cases.
- Set the field on every `mcp_tool` hook (v2.1.328 or later): `"block"` on a policy gate, `"continue"` on an audit or advisory hook.
- With `"block"` set on an event such as `PreToolUse` or `UserPromptSubmit`, a timeout or a non-empty answer that is neither `{}` nor JSON setting a hook output field other than `reason` also blocks. The field has no effect on `Stop`, `SubagentStop`, `TaskCompleted`, and `TeammateIdle` hooks.
- `SessionStart` at launch and `Setup` events fire before MCP servers are available, so their `mcp_tool` hooks are skipped.
- An `mcp_tool` policy hook is the in-harness form of the runtime control plane pattern. Where you cannot require v2.1.328, an out-of-process gateway can still gate MCP tool calls, but it sees MCP traffic only.

## Related

- [Hooks and Lifecycle Events: Intercepting Agent Behavior](hooks-lifecycle-events.md)
- [Hook Catalog: Guardrails, Sandboxing, and CLI Enforcement](hook-catalog.md)
- [Conditional Hook Execution](conditional-hook-execution.md)
- [MCP Client Design: Building Robust Host-Side Logic](mcp-client-design.md)
- [MCP Client/Server Architecture](mcp-client-server-architecture.md)
- [MCP Runtime Control Plane: Policy Evaluation Between Agent and Tool](../security/mcp-runtime-control-plane.md)
- [Hooks for Enforcement vs Prompts for Guidance](../instructions/hooks-vs-prompts.md)
