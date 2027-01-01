---
title: "Bash Allow Rules and xargs in Unattended Claude Code Runs"
term: "xargs Bash Allow Rule"
description: "Claude Code 2.1.347 changed Bash allow rules such as Bash(rm *) to stop covering those commands when xargs runs them. Audit unattended jobs that pipe into xargs."
tags:
  - agent-design
  - automation
  - claude
aliases:
  - xargs allow rule change
  - Bash(rm *) xargs
  - xargs permission prompt
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-16
maturity: emerging
status: current
---

# Bash Allow Rules and xargs in Unattended Claude Code Runs

> Claude Code 2.1.347 stopped Bash allow rules such as `Bash(rm *)` from covering those commands when `xargs` runs them.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/xargs-bash-allow-rule/ · CC BY 4.0

The changelog for 2.1.347 (December 14, 2026) lists under Changed: "Changed (breaking) Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`" ([changelog 2.1.347](https://code.claude.com/docs/en/changelog#2-1-347)). The entry gives no reason. It names two commands with "such as", so they are examples, not a full list. It says nothing about deny rules, ask rules, or any permission mode.

This page rests on that entry and on the Claude Code documentation. No run was tested.

## Conditions that apply

The entry touches a job only when all of these hold:

- Claude Code is 2.1.347 or later.
- An allow rule such as `Bash(rm *)` or `Bash(sed *)` is what approves the command. A hook or a sandbox that already approves it makes the rule text irrelevant (inference).
- `xargs` runs the command.

The entry states no condition on `xargs` flags. The permissions page describes the rule match for "`xargs` with no flags" only, and says it does not match `xargs -n1 grep pattern` ([permissions](https://code.claude.com/docs/en/permissions#process-wrappers)). On that description a prompt or denial in a flagged `xargs` job may not be new in 2.1.347 (inference).

## What the changelog and the docs say

The two sources are not reconciled. As fetched on 2026-12-15, the permissions page lists `xargs` among the prefixes Claude Code strips before it matches a Bash rule: "an allow rule such as `Bash(grep *)` matches `xargs grep pattern`" ([permissions](https://code.claude.com/docs/en/permissions#process-wrappers)). The same section says of the stripped wrappers that "Each runs its argument as the actual command." The newest version marker on that page is v2.1.345, so it may predate the release.

The changelog names `rm` and `sed`, and the docs example uses `grep`. Both could hold if the change covers only commands that write or delete. That reading is an inference, and neither source states it. This page does not say which commands still pass through `xargs`. Test a job on 2.1.347 before you rely on either source.

Two other 2.1.347 entries sit next to this one and are separate changes. One adds a check on macOS, Linux and WSL that refuses `rm` on your home folder, the whole disk or a top-level system folder, and does not apply on self-hosted runners or with a temporary config folder. The other covers [read-only Bash commands with shell syntax](../../tools/claude/shell-syntax-read-only-bash-approval.md) in Agent SDK apps and Claude Code GitHub Actions ([changelog 2.1.347](https://code.claude.com/docs/en/changelog#2-1-347)). Neither is part of the `xargs` change.

## What happens with nobody to answer

The entry gives two outcomes by run type: the command asks, or is refused in `claude -p`. It names no permission mode.

In a Manual mode `claude -p` run, "Calls needing approval are denied unless you approve them with an allow rule, hook, `canUseTool` callback, or `--permission-prompt-tool`" ([permission modes](https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in)). The changelog says "refused" and the docs say "denied". They most likely describe the same outcome (inference).

The entry does not say what a run in `auto`, `acceptEdits` or `dontAsk` mode does with `xargs rm`, and this page does not either.

A run with a permission host waits. Without `--permission-prompts none` or `permissions.denyInsteadOfPrompting`, "your run waits for that host to answer each permission request" ([headless guide](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs)). The same guide gives the flag for a job with nobody to answer: "Pass `--permission-prompts none` when nobody is available to answer permission prompts, for example in a scheduled job." [Deny-Fallback Permissions for Unattended Agent Runs](deny-fallback-unattended-permissions.md) covers it.

## Find the affected jobs

A Bash rule "matches the command text Claude writes", after Claude Code splits compound commands and strips wrappers ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)). So the audit compares text:

1. Search scheduled scripts, `claude -p` wrappers and CI definitions for `xargs`.
2. For each hit, list the command it runs and look for an allow rule of the form `Bash(<command> *)`.
3. Drop the hits that use `xargs` with flags, and the hits whose command a hook or sandbox already approves.
4. Run each remaining job once on 2.1.347 or later and watch for a prompt or a denial.

This is a method, not a documented tool. Only step 4 shows what the job does.

## Rewrite options the docs support

The entry offers no replacement rule, so these come from the permissions page. None was tested against `xargs`.

- Call the command without the wrapper, with the paths written out. A Bash rule matches command text, so `Bash(rm *)` probably approves `rm a.txt b.txt` where it no longer approves the same command behind `xargs` (inference).
- Write an exact-match rule for the full command string. The docs give the form for `find`: "write an exact-match rule for the full command string, such as `Bash(find build -type f -delete)`". When such a `find` command contains a `*`, Claude Code reads the rule as a wildcard pattern, not an exact match, "so the command still prompts" ([permissions](https://code.claude.com/docs/en/permissions#exec-wrappers-and-find-actions)). Whether an exact rule for an `xargs` line works after 2.1.347 is untested.
- Approve the call in a `PreToolUse` hook. For a `find` command that carries a `*`, the docs name a hook that returns `"allow"`. Whether that works for an `xargs` line is untested.
- Run the command in a sandbox. The permissions page says that when you enable sandboxing and set `sandbox.autoAllowBashIfSandboxed` to `true`, "sandboxed Bash commands run without prompting". The same section lists exceptions: content-scoped ask rules still force a prompt, other sandboxed commands can still go through the regular permission flow, plan mode skips the substitution, and on v2.1.345 or later the setting does not approve commands in auto mode ([permissions](https://code.claude.com/docs/en/permissions#how-permissions-interact-with-sandboxing)).

Swapping `xargs` for `find -delete` or `find -exec` does not help if you rely on a prefix rule. The docs say a `Bash(find *)` rule "can't auto-approve" a `find` with an action that "runs commands, deletes files, or writes files", so in Manual mode it prompts too ([permissions](https://code.claude.com/docs/en/permissions#exec-wrappers-and-find-actions)).

## Why it works

Bash allow rules are text matches. "Bash rules match the whole command text, with `*` standing in for any text" ([permissions](https://code.claude.com/docs/en/permissions#bash)). Before the match, Claude Code strips a fixed set of wrappers, and each stripped wrapper "runs its argument as the actual command". If `xargs` is no longer stripped before the match for these commands, the rule meets a line that starts with `xargs`, not with `rm`, and does not match (inference, since neither source describes the mechanism of the change). A call that no rule approves then takes the ask path, or is denied where nobody can answer.

Why Anthropic made the change is not stated. No source calls the old behavior a bug or the new one a security fix.

## When this backfires

- The job uses `xargs` with flags. The entry sets no condition on flags, but the docs describe no allow-rule match for a flagged `xargs`, so a prompt or denial there may not be new in 2.1.347 (inference).
- The command is read-only, such as `grep`. The permissions page says the rule matches `xargs grep pattern`, and the entry names `rm` and `sed` as examples only. Whether the change reaches read-only commands is unstated.
- The run is in `auto`, `acceptEdits` or `dontAsk` mode, or has a `PermissionRequest` hook or `--permission-prompt-tool`. The entry says only "they now ask, or are refused in `claude -p`", so it does not state the outcome there.
- A hook or an auto-allowing sandbox already approves the command. The allow rule text is not the gate, so rewriting it changes nothing (inference).
- The job runs in a throwaway container or worktree. Its safety then comes from the filesystem boundary, not from rule text, and a `PreToolUse` hook or `--permission-prompts none` plus the sandbox may cost less than rewriting rules (inference).
- A replacement rule fails the same way. No source says `Bash(xargs rm *)` or a similar rule works after 2.1.347, and in Manual mode a `find -delete` or `find -exec` rewrite still prompts under a `Bash(find *)` rule.
- The page rests on one vendor. The changelog and the docs are Anthropic's own pages.

## Key Takeaways

- Search unattended jobs for unflagged `xargs` that runs a command an allow rule such as `Bash(rm *)` approves. The entry states no condition on flags, but the permissions page describes an allow-rule match only for unflagged `xargs`, so those are the jobs most likely to change (inference).
- The entry names `rm` and `sed` as examples, and the permissions page shows `xargs grep` matching. Treat the set of affected commands as unknown and run the job once on the new version.
- A Manual mode `claude -p` run denies the call unless something else approves it, such as a hook, a `canUseTool` callback or `--permission-prompt-tool`. The entry does not say what other modes do.
- A rewrite is a test, not a fix: the docs support an exact-match rule, a `PreToolUse` hook or a sandbox, and none was tested against `xargs`.

## Related

- [Allowing mv in Accept Edits Mode for Unattended Runs](accept-edits-mv-allow-rule.md) — the 2.1.340 change to one allow rule in unattended runs, with the same footing in the changelog
- [Deny-Fallback Permissions for Unattended Agent Runs](deny-fallback-unattended-permissions.md) — the flag that turns an unanswerable prompt into a denial
- [Allowing One Skill to Run in Scheduled Tasks and /loop](unattended-skill-allow-rule.md) — the 2.1.325 rule for skills in the same unattended runs
- [Scoped-Looking Permission Grants](../anti-patterns/scoped-looking-permission-grants.md) — why a rule that names a runner or `find` can approve more than it appears to
- [Parser-Versus-Shell Evasion in Command Permission Checks](../../security/parser-versus-shell-permission-evasion.md) — why command text is a weak boundary
