---
title: "Interrupt Hook: Cleanup and Who Stopped a Claude Code Turn"
term: "Interrupt Hook Event"
description: "Claude Code 2.1.335 fires an Interrupt hook when a turn is interrupted and says if a person, another session or the system stopped it. Its schema is undocumented."
tags:
  - tool-engineering
  - claude
  - hooks
aliases:
  - Interrupt hook
  - Interrupt event
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-03
maturity: emerging
---

# Interrupt Hook: Cleanup and Who Stopped a Claude Code Turn

> The `Interrupt` hook fires when a Claude Code turn is interrupted and says whether a person, another session or the system stopped it.

Canonical web edition: https://agentpatterns.ai/tool-engineering/interrupt-hook-event/ · CC BY 4.0

Claude Code 2.1.335 added the event, and one changelog line is its whole public contract: "Added an `Interrupt` hook event that fires when a turn is interrupted and says whether a person, another session or the system stopped it" ([Claude Code changelog, 2.1.335](https://code.claude.com/docs/en/changelog#2-1-335)). On 2026-12-03 the [hooks reference](https://code.claude.com/docs/en/hooks) had no `Interrupt` section. The input field names, the value for each source, the matcher, the timeout, and whether Claude Code reads the hook's output are all undocumented. Use the hook for fast cleanup on interrupted turns, and log its raw payload before you branch on a field.

## Where it sits among turn endings

Before 2.1.335, one user reported that no hook fired on an Esc interrupt: "There is no interrupt/abort event, and `Stop` does not fire on interrupt" ([anthropics/claude-code#70370](https://github.com/anthropics/claude-code/issues/70370)). The `Stop` entry agrees: "Does not run if the stoppage occurred due to a user interrupt" ([hooks reference, Stop](https://code.claude.com/docs/en/hooks#stop)). These events now cover the ends of a turn and of the session:

| Event | Ends | What the docs define |
|---|---|---|
| `Stop` | A turn the main agent finished | Full reference section |
| `StopFailure` | A turn that hit an API error | Claude Code "ignores the hook's output and exit code", apart from `terminalSequence` ([reference](https://code.claude.com/docs/en/hooks#stopfailure)) |
| `Interrupt` | A turn that was interrupted | The changelog line only |
| `SessionEnd` | The session, not the turn | A `reason` of `clear`, `resume`, `logout`, `prompt_input_exit` or `other` ([reference](https://code.claude.com/docs/en/hooks#sessionend)) |

The reference's cadence list still names only "`UserPromptSubmit`, `Stop`, and `StopFailure`" as per-turn events ([hooks reference, hook lifecycle](https://code.claude.com/docs/en/hooks#hook-lifecycle)).

## What the event fixes

In that report, the hook had no signal to clear its "blocked on a permission prompt" marker, which stayed set "until the next `UserPromptSubmit` — which may never come if the user interrupts and walks away" ([anthropics/claude-code#70370](https://github.com/anthropics/claude-code/issues/70370)). A mod can see the case, because `turn.complete` fires "including a turn the user interrupted" ([mods events](https://code.claude.com/docs/en/plugins/mods/events)). Settings-file hooks now get a signal too.

## What the source should change

Who stopped the turn decides whether resuming it is safe, and Claude Code has got this wrong before. The 2.1.321 entry reads: "Fixed background agents being reported as stopped by the user, and refused a resume, when a service interrupted a cloud session and nobody pressed Stop" ([changelog](https://code.claude.com/docs/en/changelog)). A policy keyed on the source inherits any such mistake, so keep it small:

- On any interrupt, do only what is safe to repeat: append a log line, clear a status marker, release a local lock, write a handoff note.
- After a person's stop, do not resume. The person chose to halt.
- For a system stop, check for a resumer already in place. `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` set to `1` resumes "if the previous session ended mid-turn" ([environment variables](https://code.claude.com/docs/en/env-vars)).
- When another session sent the stop, record which session it was. Peer sessions reach each other through [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging), and the docs do not say which peer action counts as an interrupt.

No source says the hook can block, continue or re-prompt the turn. Do not build on it.

## Example

The first hook to write records the payload without parsing it. This `.claude/settings.json` entry appends each event to a log as one JSON line. It omits the matcher, and without one "the group activates on every occurrence of the event" ([hooks reference](https://code.claude.com/docs/en/hooks)):

```json
{
  "hooks": {
    "Interrupt": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq -c . >> ~/.claude/interrupt-events.jsonl"
          }
        ]
      }
    ]
  }
}
```

Command hooks get the event's JSON on stdin ([hooks reference](https://code.claude.com/docs/en/hooks#hook-input-and-output)). Interrupt a turn with `Esc`, then read the log to find the field that names the source. Branch on that field only after you have seen it, and check again when the reference publishes the schema.

## Why it works

Cleanup wired to `Stop` does not run after a user interrupt, so state a hook set during that turn can stay set. `Interrupt` lets the same cleanup run on the interrupted path. The source adds a second signal. A person's stop is a choice to halt, while a system stop cuts off work nobody chose to end. The 2.1.321 fix shows that confusing the two can refuse a resume. The changelog gives no design reason beyond its one line.

## When this backfires

- A lock that only this hook releases can leak. The changelog documents the event for an interrupted turn, and nothing documents it firing when the Claude Code process crashes or is killed. A lease with a timeout, or a [durable turn log](../patterns/agent-design/durable-turn-log-crash-recovery.md), covers those endings too.
- Slow hook work can be cut off. For `PostToolUse` after a message interrupt, "When the 10 seconds are up, Claude Code kills a command hook that is still running" ([hooks reference](https://code.claude.com/docs/en/hooks#posttooluse-after-an-interrupt)). No bound is documented for `Interrupt`, so test one before you put a network call in the hook.
- A hook that matches a guessed field value can stop matching, with no error, once the published schema uses other values.
- Two resumers on one turn can run it twice. The built-in resume has misfired before: 2.1.323 fixed it "re-running a turn that a hook's `continue: false` had stopped" ([changelog](https://code.claude.com/docs/en/changelog)).
- Under `claude -p`, Claude Code "kills any async hook still running at teardown and finalizes it with outcome `cancelled`" ([hooks reference](https://code.claude.com/docs/en/hooks#run-hooks-in-the-background)). An async `Interrupt` hook in CI may not finish.

## Key Takeaways

- Until the reference documents the schema, the changelog line is all you can rely on. Log the payload first.
- Put only repeatable, fast work in the hook. Lock safety still needs a lease, since no source says the hook fires after a crash.
- Treat only a system stop as a resume candidate, and first check that `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` is not already resuming it.

## Related

- [StopFailure Hook: Observability for API Error Termination](stopfailure-hook.md)
- [Hooks and Lifecycle Events: Intercepting Agent Behavior](hooks-lifecycle-events.md)
- [PostToolUse Hooks After an Interrupted Turn in Claude Code](../patterns/agent-design/posttooluse-hooks-after-interrupt.md)
- [Durable Turn Log for Agent Crash Recovery](../patterns/agent-design/durable-turn-log-crash-recovery.md)
- [Claude Code Hooks: Deterministic Lifecycle Automation](../tools/claude/hooks-lifecycle.md)
