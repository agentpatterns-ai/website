---
title: "Allowing mv in Accept Edits Mode for Unattended Runs"
term: "Accept Edits mv Allow Rule"
description: "Claude Code 2.1.340 changed accept edits mode to ask before every mv. An unattended run in that mode needs an allow rule, and Bash(mv *) names no path."
tags:
  - agent-design
  - automation
  - claude
aliases:
  - Bash(mv *) allow rule
  - accept edits mv prompt
  - unattended mv permission
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-09
maturity: emerging
status: current
---

# Allowing mv in Accept Edits Mode for Unattended Runs

> Claude Code 2.1.340 changed accept edits mode to ask before every `mv`, so unattended runs in that mode need an allow rule.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/accept-edits-mv-allow-rule/ · CC BY 4.0

The changelog for 2.1.340 (December 8, 2026) lists under Changed: "Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`" ([changelog 2.1.340](https://code.claude.com/docs/en/changelog#2-1-340)). The entry gives no reason. It does not say whether a run with nobody to answer waits or is denied. The rule it names, `Bash(mv *)`, names no path.

## Conditions that apply

The entry touches a run only if the run is in accept edits mode, Claude Code is 2.1.340 or later, and no allow rule covers `mv` yet. On v2.1.302 or later, a `claude -p` run with no permission mode set starts in Manual mode ([headless guide](https://code.claude.com/docs/en/headless#auto-approve-tools)). Only a run that sets accept edits, for example with `--permission-mode acceptEdits`, is in scope.

A cloud routine is probably outside the entry (inference). The scheduling comparison table gives cloud scheduled tasks auto mode by default, Desktop tasks "Configurable per task", and `/loop` "Inherits from session" ([scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks#compare-scheduling-options)). Check the mode of each job. No scheduling option was tested for this page.

## What happens with nobody to answer

Two outcomes are documented for a prompt in a headless run, and the changelog entry picks neither.

In a Manual mode `claude -p` run, "Calls needing approval are denied unless you approve them with an allow rule, hook, `canUseTool` callback, or `--permission-prompt-tool`" ([permission modes](https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in)). The docs state this for Manual mode. An `mv` prompt in accept edits mode most likely ends the same way, with the call denied and the run continuing (inference, untested).

A run with a permission host waits. Without `--permission-prompts none` or `permissions.denyInsteadOfPrompting`, "your run waits for that host to answer each permission request" ([headless guide](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs)).

The permissions page says `permissions.denyInsteadOfPrompting` denies "calls that would wait on a permission prompt, so an unattended session keeps working" ([permissions](https://code.claude.com/docs/en/permissions)).

## Add the rule

Put the rule where the run reads it:

```json
{
  "permissions": {
    "allow": ["Bash(mv *)"]
  }
}
```

For one `claude -p` run, pass it on the command line:

```bash
claude -p "Move the build output into archive/" --permission-mode acceptEdits --allowedTools "Bash(mv *)"
```

A `*` at the end of a rule, with a space before it, also matches the bare command when it is the rule's only wildcard: "`Bash(ls *)` matches `ls`" ([permissions](https://code.claude.com/docs/en/permissions#wildcard-patterns)). Allow rules rank last: "Rules are evaluated in order: deny, then ask, then allow" ([permissions](https://code.claude.com/docs/en/permissions)). A deny or ask rule for `mv` still wins.

## The rule names no path

The permission modes page limits accept edits auto-approval to a scope: "Like file edits, auto-approval applies only to paths inside your working directory or `additionalDirectories`" ([permission modes](https://code.claude.com/docs/en/permission-modes#auto-approve-file-edits-with-acceptedits-mode)). The pattern of a Bash rule is command text, and `Bash(mv *)` writes no directory into it. "Bash rules match the whole command text, with `*` standing in for any text" ([permissions](https://code.claude.com/docs/en/permissions#tool-specific-permission-rules)). So `Bash(mv *)` matches `mv a.txt /etc/a.txt` as well as `mv a.txt archive/` (inference from those two sentences, untested).

A narrower pattern such as `Bash(mv ./out/* ./archive/*)` is untested, and a `..` segment probably matches the `*` (inference). For a limit that does not depend on command text, the permissions page points to sandboxing.

## Alternative: dontAsk with an allowlist

If the job should fail fast on anything unlisted, drop accept edits. The permission modes page gives a CI form: `claude -p "run the test suite" --permission-mode dontAsk --allowedTools "Bash(npm test)" "Read"` ([permission modes](https://code.claude.com/docs/en/permission-modes)). In `dontAsk` mode "Claude Code auto-denies every tool call that would otherwise prompt you" ([permission modes](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)). An unlisted `mv` is denied at once, with no wait, though a mod you installed can still approve some calls that would otherwise prompt.

The `default` row of the modes table names reads, not edits, so `Edit` and `Write` probably need rules under `dontAsk` too (inference, untested).

To keep accept edits and still refuse to wait, pass `--permission-prompts none`. "Anything that would prompt is denied unless a `PermissionRequest` hook allows it" ([headless guide](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs)). The flag needs v2.1.259 or later. [Deny-Fallback Permissions for Unattended Agent Runs](deny-fallback-unattended-permissions.md) covers it.

## The docs still list mv as auto-approved

As fetched on 2026-12-09, a day after the release date, three Claude Code pages still list `mv` as auto-approved in accept edits mode:

- Permission modes: "`acceptEdits` mode auto-approves common filesystem Bash commands: `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, and `sed`" ([permission modes](https://code.claude.com/docs/en/permission-modes#auto-approve-file-edits-with-acceptedits-mode)).
- Headless: "Claude Code auto-approves common filesystem commands such as `mkdir`, `touch`, `mv`, and `cp`" ([headless guide](https://code.claude.com/docs/en/headless#auto-approve-tools)).
- Permissions: "Automatically accepts file edits and common filesystem commands such as `mkdir`, `touch`, `mv`, and `cp` for paths in the working directory or `additionalDirectories`" ([permissions](https://code.claude.com/docs/en/permissions)).

The `anthropics/claude-code` `CHANGELOG.md` carries the same sentence under 2.1.340 ([CHANGELOG.md](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)). The changelog entry and these three pages disagree about `mv` in accept edits mode, so reread them before you rely on this one.

## Audit after an upgrade

Run this after every Claude Code upgrade:

1. Read the Changed entries of each release since your last version for permission wording. Entries that touch it include: 2.1.321 "Changed `cp` and `mv` spelled by a path, such as `/bin/cp`, to get the same path checks as `cp` and `mv`", 2.1.325 (the skill prompt, covered in [Allowing One Skill to Run in Scheduled Tasks and /loop](unattended-skill-allow-rule.md)), 2.1.326 "Changed some `cp` and `mv` commands to ask first", and 2.1.340 (the `mv` entry above).
2. Run each unattended job once on the new version, and watch it.
3. For each denied or waiting call, choose one: an allow rule, `dontAsk` with a list, or a task change that avoids shell `mv`.

## Why it works

Accept edits works from a list of commands it auto-approves for in-scope paths, and the changelog takes `mv` to the ask path. In a Manual mode `claude -p` run, a call that needs approval is denied unless "an allow rule, hook, `canUseTool` callback, or `--permission-prompt-tool`" approves it ([permission modes](https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in)). An `mv` prompt in accept edits mode most likely ends the same way (inference, untested). A run with a permission host waits for that host to answer ([headless guide](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs)). The allow rule moves that decision from a prompt nobody answers to a line in settings that a reviewer can read.

Why Anthropic made the change is not stated. The 2.1.321 and 2.1.326 entries show earlier work on `cp` and `mv` checks, but no source links them to 2.1.340.

## When this backfires

- The run is not in accept edits mode. In auto, `dontAsk` or Manual mode the entry does not apply, so the rule adds a standing grant and nothing else (inference). In `bypassPermissions`, "Allow rules have no effect in `bypassPermissions`" ([permission modes](https://code.claude.com/docs/en/permission-modes)).
- The rule names no path. Accept edits sends "Paths outside that scope" to a prompt, and whether `Bash(mv *)` clears that prompt is untested.
- Another rule or subcommand blocks it. A deny or ask rule for `mv` wins. In a compound command such as `mkdir x && mv a x/`, "Every subcommand must be allowed for a compound command to run without a prompt" ([permissions](https://code.claude.com/docs/en/permissions#tool-specific-permission-rules)), so one unlisted subcommand keeps the prompt.
- The call takes a different form. The permissions page says a Bash rule "doesn't match the same program invoked in a different form", and gives `/bin/rm` as an example for a deny rule ([permissions](https://code.claude.com/docs/en/permissions#tool-specific-permission-rules)). Whether `Bash(mv *)` covers `/bin/mv` or a script that calls `mv` is untested.
- The target is a protected path such as `.git` or `.claude`. Accept edits prompts for writes to protected paths. Whether an allow rule for `mv` clears that prompt is untested.

## Key Takeaways

- Check the mode first. The 2.1.340 entry names accept edits mode only.
- Name the outcome per job: a Manual mode `claude -p` run denies the call (documented), an accept edits run most likely does the same (inference, untested), and a run with a permission host waits.
- `Bash(mv *)` names no path, so it probably matches any path (inference). Use `dontAsk` with exact commands, or a sandbox, when the job must stay inside one directory.
- Three Claude Code pages still list `mv` as auto-approved in accept edits mode as of 2026-12-09, while the changelog entry says accept edits mode asks before every `mv`. Run the job once after each upgrade instead of trusting the pages.

## Related

- [Deny-Fallback Permissions for Unattended Agent Runs](deny-fallback-unattended-permissions.md) — the flag that turns an unanswerable prompt into a denial
- [Allowing One Skill to Run in Scheduled Tasks and /loop](unattended-skill-allow-rule.md) — the 2.1.325 rule for skills in the same unattended runs
- [bypassPermissions Silently Overrides allowedTools (The Restricted-Bypass Trap)](../anti-patterns/bypass-permissions-overrides-allowlist.md) — why an allow list does nothing under `bypassPermissions`
- [Claude Code Auto Mode: Classifier-Based Permission Gating](../../tools/claude/auto-mode.md) — the classifier mode that cloud scheduled tasks use by default
- [Session Scheduling with Loop and Cron in Claude Code](../../tools/claude/session-scheduling.md) — how `/loop` and scheduled tasks fire inside a session
