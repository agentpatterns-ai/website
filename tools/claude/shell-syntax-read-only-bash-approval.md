---
title: "Read-Only Bash Approval for Shell Syntax in the Agent SDK and GitHub Actions"
term: "Read-Only Bash Shell Syntax Approval"
description: "Claude Code 2.1.347 requires approval for read-only Bash commands with shell syntax in Agent SDK apps and GitHub Actions. Find denials and pick a fix."
tags:
  - claude
  - agent-design
  - automation
aliases:
  - read-only Bash commands with shell syntax
  - dontAsk denies read-only Bash command
  - canUseTool read-only Bash
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-19
maturity: emerging
status: current
---

# Read-Only Bash Approval for Shell Syntax in the Agent SDK and GitHub Actions

> In Agent SDK apps and Claude Code GitHub Actions on 2.1.347 or later, read-only Bash commands with shell syntax need permission or an allow rule.

Canonical web edition: https://agentpatterns.ai/tools/claude/shell-syntax-read-only-bash-approval/ · CC BY 4.0

The changelog for 2.1.347 (December 14, 2026) lists under Changed: "Changed (breaking) Agent SDK apps and Claude Code GitHub Actions: read-only Bash commands with shell syntax, such as `$` or brackets, now need the app's permission or a `Bash` allow rule" ([changelog 2.1.347](https://code.claude.com/docs/en/changelog#2-1-347)). The entry names neither `claude -p` nor the interactive terminal.

This page rests on Anthropic's changelogs and documentation, plus one user report. No run was tested.

## What counts as shell syntax

The TypeScript SDK changelog for 0.3.347 is more specific: "Changed (breaking) read-only or `acceptEdits` Bash commands with `$`, brackets, comments, assignments, newlines or non-ASCII letters to go to `canUseTool`; `dontAsk` or no callback denies them" ([SDK changelog](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)). Neither entry says which brackets count, whether a quoted character counts, or whether the list is complete.

The Python SDK changelog records a bundled CLI update to 2.1.347 and does not describe the behavior ([Python changelog](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md)).

The documentation had not caught up on 2026-12-19. The Agent SDK page still says calls that need no approval in `default` mode, including read-only Bash commands, "run whether or not you list them" ([SDK permissions](https://code.claude.com/docs/en/agent-sdk/permissions)). The [list of read-only cases that still prompt](https://code.claude.com/docs/en/permissions#read-only-commands) does not name `$`, brackets, comments, newlines or non-ASCII letters.

## What each setup does

The table covers a command with shell syntax that no allow rule or hook approves.

| Setup | Result |
|---|---|
| SDK app in `default` or `acceptEdits` mode with a `canUseTool` callback | Goes to the callback ([SDK changelog](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)) |
| SDK app in `dontAsk` mode, or with no callback | Denied ([SDK changelog](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)) |
| GitHub Action in its default auto mode | Not stated |
| GitHub Action with a `prompt`, on a model or organization without auto mode | Manual mode, which "denies what no rule covers" ([action usage](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#permission-mode)) |

Neither entry says what `plan`, `auto` or `bypassPermissions` mode does with these commands in an SDK app.

The action runs in auto mode by default, where "a safety review decides any other tool call that your allow rules don't cover" ([action usage](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#permission-mode)). These commands may go to that review instead of being denied (inference).

The same page lists cases where the action keeps its earlier, non-auto defaults. They include `allowed_non_write_users` or `allowed_bots` being set, and `ANTHROPIC_BASE_URL` being set. Check those workflows first (inference).

## Find the affected commands

Searching workflow files is not enough, because Claude writes most commands at run time (inference).

1. Run the job once on 2.1.347 or later.
2. In a TypeScript SDK app, read `permission_denials` on the result message. The SDK reference calls it "the authoritative record" of denials ([TypeScript reference](https://code.claude.com/docs/en/agent-sdk/typescript#sdkpermissiondeniedmessage)).
3. If the app has a `canUseTool` callback, log its `Bash` calls too, because in `default` and `acceptEdits` mode affected commands now arrive there.

The action usage page documents no way to list these denials for the GitHub Action.

## Choose a fix

Start with the options that add no `Bash` rule.

- Move searches off Bash. On macOS, Linux and WSL, Claude Code leaves Glob and Grep out of the default tool set, and naming either in `--allowedTools` or the SDK equivalent restores both ([tools reference](https://code.claude.com/docs/en/tools-reference#glob-tool-behavior)). A bare `Grep` entry also auto-approves that tool's calls, apart from network-path reads ([SDK permissions](https://code.claude.com/docs/en/agent-sdk/permissions#allow-and-deny-rules)).
- Ask for plain commands in `CLAUDE.md`. The docs say such guidance "shapes what Claude tries but doesn't enforce a boundary" ([permissions](https://code.claude.com/docs/en/permissions#read-only-commands)). It also cannot rename a non-ASCII file (inference).
- Decide in code with a `PreToolUse` hook, which can [inspect the full command text](https://code.claude.com/docs/en/permissions#bash-rule-limits). In `dontAsk` mode, most calls that a hook approves run ([permission modes](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)), while the `canUseTool` callback is skipped ([SDK permissions](https://code.claude.com/docs/en/agent-sdk/permissions#how-permissions-are-evaluated)).
- Add a narrow allow rule and test it. Every subcommand of a compound command must be allowed, and newlines separate subcommands ([compound commands](https://code.claude.com/docs/en/permissions#compound-commands)). An allow rule matches past only certain known-safe variable assignments ([wrappers](https://code.claude.com/docs/en/permissions#process-wrappers)).

Neither the changelogs nor the permissions page says that a prefix rule such as `Bash(ls *)` approves `ls "$DIR"` after 2.1.347. One user reported on 2.1.112 that `dontAsk` denied commands expanding non-standard environment variables "even when the command prefix is allowlisted in `settings.json`" ([claude-code #49874](https://github.com/anthropics/claude-code/issues/49874)). The issue was closed as not planned. Treat it as a reason to test your rule.

## Why it works

Neither changelog entry gives a reason. A Bash rule "matches the command text Claude writes" ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)). The shell expands some of that text before the program runs, so the checked text and the real arguments can differ (inference). The docs apply this reasoning to globs: in Manual mode, commands with write-capable flags prompt on an unquoted glob "because the glob could expand to a flag like `-delete`" ([permissions](https://code.claude.com/docs/en/permissions#read-only-commands)). Variables and substitutions raise the same problem (inference). That reasoning does not explain comments or non-ASCII letters.

## When this backfires

Adding allow rules to silence denials can be worse than leaving the job alone:

- The workflow reads outside text. If a broad rule such as `Bash(echo *)` approves an expansion, a command can print a secret variable (inference).
- The action runs in auto mode. A narrow rule skips the safety review, while broad ones such as `Bash(*)` are ignored ([action usage](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#permission-mode)). You give up a check on a command the review might have passed (inference).
- The rule does not match the command that carries the syntax. The job stays denied, while the rule still pre-approves whatever else it matches, such as a read outside the working directories (inference).
- The job is a plain `claude -p` run. The entry does not name it, so an audit there may find nothing.

If repeated runs record no `Bash` denials and no new callback calls, changing nothing is the cheaper choice (inference).

## Example

This untested TypeScript sketch prints the denied `Bash` calls for a job, using the job's own `prompt` and `options`:

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({ prompt, options })) {
  if (message.type === "result") {
    console.log(message.permission_denials.filter((d) => d.tool_name === "Bash"));
  }
}
```

Each entry carries the `tool_input` that was refused ([TypeScript reference](https://code.claude.com/docs/en/agent-sdk/typescript#sdkpermissiondenial)).

## Key Takeaways

- The entry names the Agent SDK and GitHub Actions. It says nothing either way about plain `claude -p` jobs.
- Measure before you edit rules. In a TypeScript SDK app, run the job on 2.1.347 or later and read what was denied.
- Prefer a built-in tool or a hook decision to a wider `Bash` rule, and test any rule against the exact command.
- The docs and the changelogs disagreed on 2026-12-19, so recheck before you rely on either.

## Related

- [Bash Allow Rules and xargs in Unattended Claude Code Runs](../../patterns/agent-design/xargs-bash-allow-rule.md) — a separate 2.1.347 change to what a `Bash` allow rule covers
- [Deny-Fallback Permissions for Unattended Agent Runs](../../patterns/agent-design/deny-fallback-unattended-permissions.md) — turning a prompt nobody can answer into a denial
- [Headless Claude in CI](../../workflows/headless-claude-ci.md) — permission modes for `claude -p` pipelines
- [Auto Mode](auto-mode.md) — the classifier that reviews calls in auto mode
- [Parser-Versus-Shell Evasion in Command Permission Checks](../../security/parser-versus-shell-permission-evasion.md) — why the text a check reads can differ from what the shell runs
