---
title: "PostToolUse continueOnBlock: Refusal With a Load-Bearing Reason"
term: "PostToolUse continueOnBlock"
description: "A PostToolUse hook can flag a tool result and feed the reason back to the agent while the turn continues. Command hooks do this with decision: block. Prompt hooks need continueOnBlock: true."
tags:
  - tool-engineering
  - claude
  - hooks
aliases:
  - continueOnBlock hook
  - refusal-with-reason hook
  - guided refusal pattern
last_reviewed: 2026-06-13
maturity: adopted
---

# PostToolUse continueOnBlock: Refusal With a Load-Bearing Reason

> A `PostToolUse` rejection reason can reach Claude while the turn continues. Prompt hooks need `continueOnBlock: true`; command hooks do not.

Canonical web edition: https://agentpatterns.ai/tool-engineering/posttooluse-continue-on-block/ · CC BY 4.0

## Which hooks need the setting

Claude Code v2.1.139 (2026-05-11) added the `continueOnBlock` config option for `PostToolUse` hooks ([Claude Code changelog](https://code.claude.com/docs/en/changelog)). It is a field on a `type: "prompt"` hook, not a key in a command hook's JSON output. A prompt hook that answers `ok: false` ends the turn by default. With `continueOnBlock: true`, Claude receives the reason and the turn continues ([hooks reference](https://code.claude.com/docs/en/hooks#response-schema)).

A command hook does not need the setting. Its `decision: "block"` adds the `reason` next to the tool result, and Claude still sees the original output ([PostToolUse decision control](https://code.claude.com/docs/en/hooks#posttooluse-decision-control)).

## Decision modes

A `PostToolUse` hook can signal in these ways ([hooks reference](https://code.claude.com/docs/en/hooks#posttooluse-decision-control)):

| Mode | Returned | Effect |
|------|----------|--------|
| Observe | (no JSON) | Claude sees the original result |
| Augment | `additionalContext` | Original result plus appended context |
| Replace | `updatedToolOutput` | Claude sees the hook's value |
| Refuse (command hook) | `decision: "block"` + `reason` | Reason appears next to the result; turn continues |
| Refuse (prompt hook) | `ok: false`, with `continueOnBlock: true` configured | Reason goes back to Claude; turn continues |
| Halt (command hook) | `continue: false` + `stopReason` | Turn ends; `stopReason` shown to the user |
| Halt (prompt hook) | `ok: false` | Turn ends; reason appears as a warning line |

The replace mode is covered in [PostToolUse Output Replacement](posttooluse-output-replacement.md). This page is the refuse mode.

## When to use it

Use it when the agent could plausibly succeed by understanding the rule:

- Path scope — writes outside an allowed prefix; the refusal names the prefix and the agent reroutes
- Size or volume — generated artifact exceeds a cap; agent splits or trims
- Command shape — Bash matches a discouraged pattern (`rm -rf`, `git push --force`); refusal names a safer alternative
- Schema violations — malformed JSON or YAML; refusal cites the validator error
- Style/lint blocks — `PostToolUse` ruff/eslint runner returns failures; reason lists fixes

The rejection text is the corrective payload: a command hook's `reason` reaches Claude next to the tool result.

## When not to use it

Two categories call for something other than a descriptive refusal:

- Hard security boundaries. Egress to unverified hosts, credential reads, destructive ops on shared state. Use a `PreToolUse` hook that denies with a generic reason. Every detailed reason gives a prompt-injection turn something to iterate against, and forcing blind iteration is the point.
- High-volume matchers. A refusing hook on every Bash call spams refusal text into the turn budget. Tighten the matcher or move to `PreToolUse`.

## Hook shape

`PostToolUse` uses the top-level `decision`/`reason` pattern (not `hookSpecificOutput`) for blocks ([hooks reference](https://code.claude.com/docs/en/hooks)):

```json
{
  "decision": "block",
  "reason": "Write outside allowed scope. Permitted prefixes: src/, tests/. Path attempted: /etc/hosts. Reroute under src/<feature>/ or tests/ and retry."
}
```

`decision` flags the result and `reason` carries the corrective text. A prompt hook returns `{"ok": false, "reason": "..."}` instead, and takes `continueOnBlock` in its settings entry:

```json
{
  "type": "prompt",
  "prompt": "Return ok: false with a reason if this write leaves src/ or tests/: $ARGUMENTS",
  "continueOnBlock": true
}
```

## Refusal-text discipline

The reason is load-bearing — it is the only signal the agent uses to choose the next action. Three properties separate refusals that train good behavior from refusals that train cosmetic retries:

- Specific. Name the rule, the violated value, and the corrective path. "Policy violation" teaches nothing. "Path `/etc/hosts` outside allowed prefix `src/`; reroute to `src/`" teaches one fact.
- Non-negotiable in tone. Drop apologies ("I'm sorry, but…"). State the rule and the fix.
- One rule per refusal. A reason bundling five checks lets the agent fix one and retry. Each hook handles one rule; multiple [PostToolUse hooks](hooks-lifecycle-events.md) compose. Same principle as [Confirmation Gates §What to Surface at Confirmation](../security/human-in-the-loop-confirmation-gates.md) — exact action data, no summaries.

A noisy refusal trains retry-with-cosmetic-edit. The retry then counts as a fix in the transcript while the violation pattern persists across sessions.

## Example

A `PostToolUse` hook on `Write|Edit` rejects writes outside the `src/` and `tests/` prefixes with a corrective refusal:

`.claude/hooks/path-scope.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

case "$FILE" in
  */../*) ;;
  "$CLAUDE_PROJECT_DIR"/src/*|"$CLAUDE_PROJECT_DIR"/tests/*)
    exit 0  # Allowed, no output
    ;;
esac

jq -n --arg path "$FILE" '{
  decision: "block",
  reason: ("Write outside allowed scope. Permitted prefixes: src/, tests/. Path attempted: " + $path + ". Reroute under src/<feature>/ or tests/ and retry.")
}'
```

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/path-scope.sh" }
        ]
      }
    ]
  }
}
```

`PostToolUse` fires after execution, so the artifact already wrote — the refusal corrects the next call. For true prevention, use a `PreToolUse` hook on the same matcher; pair the two when both the action and the learning signal matter.

## Decision loop

```mermaid
sequenceDiagram
    participant Agent
    participant Harness
    participant Hook as PostToolUse Hook
    Agent->>Harness: Write(/etc/hosts)
    Harness->>Hook: tool_input + tool_response
    Hook-->>Harness: decision: block, reason
    Harness-->>Agent: reason next to the tool result
    Agent->>Harness: Write(project/src/feature/...) (corrected)
```

## When this backfires

- Reason text leaks rule shape. A prompt-injection turn iterates payloads against the reason. For adversary-facing policy, prefer a `PreToolUse` deny with a generic reason.
- Vague reasons train evasion. "Command rejected" teaches "vary the command and retry." Specific reasons teach the rule.
- Latency on hot paths. Each refusal costs a retry round-trip. A `PreToolUse` deny costs one too, but it stops the call before it runs ([PreToolUse decision control](https://code.claude.com/docs/en/hooks#pretooluse-decision-control)).
- Block-with-feedback is not undo. The tool already ran. The refusal corrects the next call, not the current artifact.
- Matching hooks run in parallel ([hooks reference](https://code.claude.com/docs/en/hooks#hook-handler-fields)), so a refusing hook cannot depend on another hook having run first.

## Key Takeaways

- `continueOnBlock: true` (Claude Code v2.1.139, 2026-05-11) keeps the turn going after a prompt hook answers `ok: false` on `PostToolUse`
- A command hook's `decision: "block"` needs no setting; use `continue: false` to end the turn
- Use it for policy the agent can plausibly route around — path scope, file size, command shape, schema and lint blocks
- Do not use it for hard security boundaries — every rejection reason is leverage for prompt-injection iteration
- Refusal text is load-bearing: specific, non-negotiable, one rule per refusal
- `PostToolUse` is a *next-call* corrective, not an undo — pair with `PreToolUse` when prevention matters

## Related

- [PostToolUse Output Replacement: Hooks That Rewrite Tool Results](posttooluse-output-replacement.md)
- [Hooks and Lifecycle Events: Intercepting Agent Behavior](hooks-lifecycle-events.md)
- [Hooks Invoking MCP Tools: Closing the Loop Between Policy and Tool Execution](hooks-invoking-mcp-tools.md)
- [PreCompact Hook: Vetoing Compaction at Lifecycle Boundaries](precompact-hook-compaction-veto.md)
- [Claude Code Hooks: Deterministic Lifecycle Automation](../tools/claude/hooks-lifecycle.md)
- [Hook Catalog: Guardrails, Sandboxing, and CLI Enforcement](hook-catalog.md)
