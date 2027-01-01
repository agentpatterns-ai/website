---
title: "PostToolUse Hooks and Backgrounded Bash Commands"
description: "A Claude Code PostToolUse hook can run before a Bash command finishes. Do not record a pass from that event; read a status the command writes."
tags:
  - claude
  - hooks
  - testing-verification
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-19
status: current
---

# PostToolUse Hooks and Backgrounded Bash Commands

> A `PostToolUse` return from `Bash` does not prove the command finished, so a hook must not record a pass from it alone.

Canonical web edition: https://agentpatterns.ai/tools/claude/posttooluse-backgrounded-commands/ · CC BY 4.0

`PostToolUse` "Runs immediately after a tool completes successfully" ([hooks reference](https://code.claude.com/docs/en/hooks#posttooluse)). A call can complete while its command still runs. For a background command, Claude Code "runs the command asynchronously and immediately returns a background task ID" ([interactive mode](https://code.claude.com/docs/en/interactive-mode#how-backgrounding-works)).

A foreground command can also move there later. The [2.1.352 changelog](https://code.claude.com/docs/en/changelog#2-1-352) describes a move that gives a hook no output:

> "Changed commands over a minute old to move to the background when a subagent has a message, on Bedrock, Vertex and Foundry, or with telemetry off (not in `claude -p` or on self-hosted runners)"

> "Changed `PostToolUse` hooks to see an empty success, with no output, for a command moved this way; `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` avoids this but turns off all background tasks"

The platform list can be read as where the move is new, or as the only places it happens. Test your setup before you treat it as unaffected.

## Ways a command reaches the background

| Route | What the docs say a `PostToolUse` hook gets |
|---|---|
| A command over a minute old, moved "when a subagent has a message" ([2.1.352](https://code.claude.com/docs/en/changelog#2-1-352)) | "an empty success, with no output" |
| A command with a long `sleep`, moved at its timeout or when you send a message ([2.1.349](https://code.claude.com/docs/en/changelog#2-1-349)) | "little or no output" |
| A foreground command that reaches its timeout ([tools reference](https://code.claude.com/docs/en/tools-reference#foreground-commands-that-move-to-the-background)) | Not stated for hooks |
| A background subagent's command after 3 minutes, in an interactive session ([tools reference](https://code.claude.com/docs/en/tools-reference#foreground-commands-that-move-to-the-background)) | Not stated for hooks |
| You press [`Ctrl+B`](https://code.claude.com/docs/en/interactive-mode#how-backgrounding-works) or [`Ctrl+Enter`](https://code.claude.com/docs/en/interactive-mode#when-claude-code-sends-what-you-queued) while it runs | Not stated for hooks |
| Claude starts it with `run_in_background: true` ([tools reference](https://code.claude.com/docs/en/tools-reference#background-commands)) | Not stated for hooks |

The hooks reference does not document a second `PostToolUse` run when a background command later finishes.

## What a hook can read

`PostToolUse` passes the tool's structured `Output` object ([hooks reference](https://code.claude.com/docs/en/hooks#posttoolbatch-input)), and your hook reads it as `tool_response`. For `Bash`, the [Agent SDK TypeScript reference](https://code.claude.com/docs/en/agent-sdk/typescript#bash-2) lists two relevant fields:

- `backgroundTaskId` is "Present for background commands".
- `timedOutAfterMs` is "set when the command reached its timeout and moved to the background rather than starting there explicitly". It needs v2.1.210 or later.

Use the ID in one direction only. When it is present, record the command as running. When it is absent, draw no conclusion about completion. Neither the reference nor the changelog says the ID is set for a message-moved or a `sleep` command.

Empty output proves nothing, because a command can succeed and print nothing. A `Bash` matcher also misses one route: a `PostToolUse` hook with that matcher "doesn't run for Monitor" ([hooks reference](https://code.claude.com/docs/en/hooks#match-monitor-commands)).

## Read the result from the command

Have the command delete its old status file, run, then write its exit status. That status does not depend on which tool result a hook saw.

A `Stop` hook can read the file. When the task registry is reachable, its input carries a `background_tasks` array, which is "empty when nothing is in flight or scheduled" ([hooks reference](https://code.claude.com/docs/en/hooks#stop-input)). Each shell entry includes its `command`, so the hook can tell a run that is still going from a missing result.

You can instead turn backgrounding off with `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`. The changelog says it "turns off all background tasks". The [environment variables reference](https://code.claude.com/docs/en/env-vars#variables) is narrower: "MCP tasks and the Monitor tool still run in the background". It costs you:

- Timed-out commands, which stop instead of moving ([tools reference](https://code.claude.com/docs/en/tools-reference#foreground-commands-that-move-to-the-background)).
- `Ctrl+B`, and Claude's `run_in_background` ([environment variables](https://code.claude.com/docs/en/env-vars#variables)).
- Running `PostToolUse` hooks on `Ctrl+Enter`, which then acts as `Esc` and cancels them ([hooks reference](https://code.claude.com/docs/en/hooks#posttooluse-after-an-interrupt)).

## When this backfires

- A hook that only logs `tool_input`, what Claude asked to run, needs no change.
- The status file goes stale. A `0` from an earlier run still reads as a pass after later code edits.
- With no passing status, the gate also blocks turns that edited no code. After stop hooks continue a turn eight times in a row, Claude Code overrides the next block, but the count resets each time Claude calls a tool ([hooks reference](https://code.claude.com/docs/en/hooks#stop-input)).
- The gate lets a turn end while the run is in flight. Claude's last message can still claim a pass, and the hook's `systemMessage` goes to you, not to Claude.
- A foreground subagent starts the run. Its background command "stops when that subagent's run ends" ([tools reference](https://code.claude.com/docs/en/tools-reference#when-a-background-command-stops)), so it can end with no status file.

## Example

Three scripts for a Node project, sketched from the documented fields. They were run against hand-written hook input, not inside a Claude Code session.

`run-tests.sh` at the project root records the real exit status:

```bash
#!/usr/bin/env bash
cd "$(dirname "$0")" || exit 1
rm -f .test-exit
npm test
status=$?
echo "$status" > .test-exit
exit "$status"
```

`.claude/hooks/record.sh` logs each successful `Bash` call and never writes a pass:

```bash
#!/usr/bin/env bash
jq -c '{
  id: .tool_use_id,
  command: .tool_input.command,
  task: .tool_response.backgroundTaskId,
  state: (if .tool_response.backgroundTaskId then "running" else "unverified" end)
}' >> "$CLAUDE_PROJECT_DIR/.claude/commands.jsonl"
```

`.claude/hooks/gate.sh` decides from the status file, not from a tool result:

```bash
#!/usr/bin/env bash
input=$(cat)
if [ "$(cat "$CLAUDE_PROJECT_DIR/.test-exit" 2>/dev/null)" = 0 ]; then
  exit 0
fi
if jq -e 'any(.background_tasks[]?;
    .type == "shell" and ((.command // "") | contains("run-tests.sh")))' \
    <<<"$input" >/dev/null; then
  echo '{"systemMessage": "run-tests.sh is still running. There is no test result yet."}'
  exit 0
fi
echo "No passing result in .test-exit. Run ./run-tests.sh." >&2
exit 2
```

Register the two hooks in `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [{ "matcher": "Bash", "hooks": [{ "type": "command",
      "command": "bash \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/record.sh" }] }],
    "Stop": [{ "hooks": [{ "type": "command",
      "command": "bash \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/gate.sh" }] }]
  }
}
```

## Key Takeaways

- A `Bash` result in `PostToolUse` shows that the call returned. It does not show that the command finished.
- Let `backgroundTaskId` mark a command as running. Never let its absence mark one as passed.
- Take pass or fail from a status the command writes, and delete the old status first.
- Before you disable background tasks, check that you can accept commands that stop at their timeout.

## Related

- [PostToolUse Hooks After an Interrupted Turn](../../patterns/agent-design/posttooluse-hooks-after-interrupt.md) — Interrupts rather than background moves
- [Managed PostToolUse Hooks Skip Refused Tool Calls](managed-posttooluse-skips-refused-calls.md) — Another gap in a log built on `PostToolUse`
- [Monitor Tool](monitor-tool.md) — The background route a `PostToolUse` `Bash` matcher does not see
- [PostToolUse Output Replacement](../../tool-engineering/posttooluse-output-replacement.md) — Rewriting the result a hook receives
- [Hooks and Lifecycle Events](../../tool-engineering/hooks-lifecycle-events.md) — Where `PostToolUse` and `Stop` sit among the events
