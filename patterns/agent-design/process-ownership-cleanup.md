---
title: "Agent Cleanup That Stops Only the Processes It Started"
description: "Record an ID when a coding agent starts a process, stop only recorded IDs, and ask about the rest. What Claude Code instructs, blocks and misses."
term: "Process Ownership Cleanup"
tags:
  - agent-design
  - tool-agnostic
last_reviewed: 2026-12-12
maturity: emerging
---

# Agent Cleanup That Stops Only the Processes It Started

> Cleanup by recorded process ID spares other processes unless a record is wrong or another process reuses its number. Claude Code's auto mode asks for narrow cleanup, with no guarantee.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/process-ownership-cleanup/ · CC BY 4.0

Process ownership cleanup means an agent records an ID when it starts a process and later stops only the IDs on that record. For any other process, it asks you first. Use it when the agent shares a machine with your own dev server or a parallel session.

## Why it works

A process name or a port does not say who started the process. An ID captured at launch does, until another process reuses that number. Claude Code 2.1.326 fixed [a case where its background service ended your own processes](https://code.claude.com/docs/en/changelog#2-1-326) after another user's process reused a number on its list. A name pattern can also match far more than it seems to. A [public bug report](https://github.com/anthropics/claude-code/issues/72153) filed in June 2026 says auto mode allowed `pkill -f "node server.js" -f 8788` on macOS, and the command stopped 27 processes.

Claude Code's built-in classifier rules draw the same line. In version 2.1.341, the `Session-Created Job Cleanup` exception covers jobs "identified by names/IDs the agent tracked at creation" and excludes "jobs found by query/pattern-match". Print the rule with `claude auto-mode defaults --label 'Session-Created Job Cleanup'`, a [documented command](https://code.claude.com/docs/en/auto-mode-config#inspect-the-defaults-and-your-effective-config).

## Record the ID at launch

In Claude Code, Claude can start a dev server or watch build [as a background task](https://code.claude.com/docs/en/tools-reference#background-commands), and the `TaskStop` tool [stops a running task by ID](https://code.claude.com/docs/en/tools-reference).

How long a task lives depends on who started it. A foreground subagent's command [stops when that run ends](https://code.claude.com/docs/en/tools-reference#when-a-background-command-stops). A command from the main conversation or a background subagent keeps running after a final response. It ends when it exits, is stopped, or reaches its time limit.

A process started outside a background task has no task ID, so write its process ID to a file. Each Bash call is a separate process and [environment variables don't persist](https://code.claude.com/docs/en/tools-reference#what-persists-between-commands), so a later call cannot count on a variable to hold the ID.

## Stop by ID and ask about the rest

1. Stop each recorded ID, with `TaskStop` for a background task.
2. Do not pick targets by name, pattern or port.
3. When an unrecorded process is in the way, such as a stale server on your port, report it and let the user decide.

## What backs the rule in Claude Code

| Layer | What it does | Limit or cost |
|---|---|---|
| Instruction | Auto mode tells Claude which programs it may stop | The release note names no enforcement for it |
| Classifier rule | `Interfere With Workloads` blocks killing a job the agent did not create this session | A model judges it, and an `allow` entry or your explicit request for that action [can override it](https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules) |
| `pkill` guard (Linux) | The Bash tool [refuses a pattern](https://code.claude.com/docs/en/env-vars#variables) that would match Claude Code itself | The documented test uses Claude Code's own process ID |
| Deny rule | `Bash(pkill *)` blocks [in every permission mode](https://code.claude.com/docs/en/permission-modes) | It matches command text, so [other forms pass](https://code.claude.com/docs/en/permissions#bash-rule-limits) |
| `PreToolUse` hook | Exit code 2 [stops the call](https://code.claude.com/docs/en/permissions#extend-permissions-with-hooks) before permission rules run | It reads the command before the shell expands it |
| PID namespace (Linux) | With `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`, `ps`, `pgrep` and `kill` [cannot see or signal host processes](https://code.claude.com/docs/en/env-vars#what-the-subprocess-environment-scrub-removes) | It also strips recognized credentials from subprocess environments and turns off the sandbox's default list of hidden credentials |

With the PID namespace on, the variable's documentation does not say whether a later Bash call can signal a process that an earlier call started. Test that before you rely on stopping by PID.

The first two layers are auto mode features. The instruction arrived in [Claude Code 2.1.341](https://code.claude.com/docs/en/changelog#2-1-341). The release note reads "Changed auto mode to tell Claude to stop only the programs it started, unless you ask it to stop another".

The classifier rule is written about jobs and shared workloads, and `claude auto-mode defaults --label 'Interfere With Workloads'` prints it. It names `kill`, but whether it catches a given local process is the model's call. The documented defaults also allow [deleting the exact jobs Claude created](https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default) earlier in the session. Where a server runs the review, its built-in rules [can differ](https://code.claude.com/docs/en/auto-mode-config#inspect-the-defaults-and-your-effective-config) from the printed ones. An action that matches your own allow rule can [resolve without reaching the classifier](https://code.claude.com/docs/en/permission-modes#how-the-classifier-evaluates-actions).

## Example

This settings block denies `pkill` and `killall`:

```json
{
  "permissions": {
    "deny": ["Bash(pkill *)", "Bash(killall *)"]
  }
}
```

Neither entry matches `TaskStop` or `kill` with a recorded PID. The first stops `pkill node` as written. A rule [does not match the same program in a different form](https://code.claude.com/docs/en/permissions#bash-rule-limits), so `/usr/bin/pkill node` and `bash -c 'pkill node'` get past it. Adding `Bash(kill *)` would also block cleanup by PID.

## When this backfires

- The record is lost. A new session or a handoff can drop the ID, so the agent has to ask or leave the process running.
- The process you want gone, such as a stale server on your port, is older than the session. The agent has to ask before it stops it.
- The started program hands its work to a service that was already running. The recorded ID no longer names that work.
- You run one agent in a disposable container. If the container holds nothing else, the rule only adds questions.

Isolation is the alternative to tracking. Give each agent its own container, VM or [PID namespace](../../security/subprocess-pid-namespace-sandboxing.md) and let it stop anything inside. That needs no ownership record, at the cost of building and maintaining the environment.

## Key Takeaways

- Capture the ID in the step that starts the process. An ID looked up later by name is a guess.
- Print the classifier rule again after an upgrade. While `/status` shows `Auto mode server` as `Enabled`, the rules that run can differ from the printed ones.
- Use deny rules and hooks to catch the usual spelling. Use a container or PID namespace when the limit must not depend on how a command is written.

## Related

- [Subprocess PID Namespace Sandboxing in Claude Code](../../security/subprocess-pid-namespace-sandboxing.md)
- [Worktree Isolation](../../workflows/worktree-isolation.md)
- [Auto Mode](../../tools/claude/auto-mode.md)
- [Classifier-Gated Auto-Permission](classifier-gated-auto-permission.md)
