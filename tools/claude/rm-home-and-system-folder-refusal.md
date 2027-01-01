---
title: "Claude Code rm Refusal on Home and System Folders"
description: "Release 2.1.347 refuses an rm of your home folder, the whole disk or a top-level system folder on macOS, Linux and WSL. Where it does not apply, and what the changelog leaves unstated."
tags:
  - claude
  - security
  - automation
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-16
status: current
---

# Claude Code rm Refusal on Home and System Folders

> Claude Code 2.1.347 refuses an `rm` of your home folder, the whole disk or a top-level system folder on macOS, Linux and WSL, with two stated exclusions.

Canonical web edition: https://agentpatterns.ai/tools/claude/rm-home-and-system-folder-refusal/ · CC BY 4.0

The 2.1.347 changelog (December 14, 2026) lists under Added: "a check on macOS, Linux and WSL that refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script; not on self-hosted runners or with a temporary config folder" ([changelog](https://code.claude.com/docs/en/changelog#2-1-347)). The changelog gives that line and one side-effect line. The permission modes and permissions references do not mention the check. Release 2.1.330 had already changed more `rm` commands aimed at the root, home, a top-level folder or the working folder "to ask for approval; where nobody can answer, they're refused" ([changelog](https://code.claude.com/docs/en/changelog#2-1-330)). The [critical-path check](critical-path-rm-check.md) page covers that older check.

## Where the refusal applies

| Condition | What the entry says |
|---|---|
| macOS, Linux, WSL | The check applies |
| Native Windows | Not named. The entry does not say what happens |
| Self-hosted runner | The check does not apply |
| Temporary config folder | The check does not apply. The changelog does not define the term |
| Other targets | Only the home folder, the whole disk and a top-level system folder are named. A working folder is not |

An unattended fleet on self-hosted runners gets no refusal from this entry. The permissions reference points to sandboxing for enforcement that does not depend on the command text, and to a `PreToolUse` hook to inspect the full command text ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)). A run that points Claude Code at a throwaway config folder may fall inside the exclusion, so test it.

## The PATH side effect

The same release changed Claude's `PATH` "for the new `rm` check: if Bazel 8 or earlier rebuilds as you and Claude take turns, set `--action_env=PATH=<your PATH>` and `--host_action_env=PATH=<your PATH>` in its config" ([changelog](https://code.claude.com/docs/en/changelog#2-1-347)). The entry does not say what the changed `PATH` holds or how the check uses it.

## What the entry does not say

- How the check sees into a script. The older check looks inside `bash -c` scripts, subshells and command substitution ([permission modes](https://code.claude.com/docs/en/permission-modes#removals-inside-nested-commands-and-inline-scripts)), so "even in a script" does not separate the two checks.
- How the check relates to the older one. The entry calls it "the new `rm` check" and does not name the 2.1.330 change.
- Whether it catches `/bin/rm`, or covers `rmdir`. The entry names `rm` only.
- Any approval prompt or override. The entry says "refuses" and names no setting.

## Why it works

The changelog gives no mechanism, so this page cannot explain one. The docs explain why a command-text rule is not enough. A Bash rule "doesn't match the same program invoked in a different form", so `Bash(rm *)` stops `rm -rf build/` but not `/bin/rm -rf build/` or `bash -c 'rm -rf build/'`. For enforcement that does not depend on the command text, the reference says "use sandboxing" ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)). Whether the 2.1.347 check closes that gap is unstated.

## When this backfires

- Self-hosted runners and temporary config folders are outside the check, as the table shows.
- For the older check, Anthropic writes that it "can miss some commands, so it doesn't replace an operating-system control such as sandboxing" ([permission modes](https://code.claude.com/docs/en/permission-modes#critical-paths)). The 2.1.347 entry gives no reason to expect better.
- Bazel 8 or earlier may rebuild when you and Claude take turns. The entry's fix is to set the two flags above.

## Key Takeaways

- The 2.1.347 refusal covers three named targets on macOS, Linux and WSL.
- It does not apply on self-hosted runners or with a temporary config folder.
- The mechanism, the override and native Windows behavior are unstated.
- Cover a run the exclusions leave open with a sandbox or a `PreToolUse` hook.

## Related

- [Critical-Path rm Check for Unattended Runs](critical-path-rm-check.md)
- [Hard-Deny Classifier Rule](hard-deny-classifier-rule.md)
- [Deny-Fallback Permissions for Unattended Agent Runs](../../patterns/agent-design/deny-fallback-unattended-permissions.md)
- [bypassPermissions Silently Overrides allowedTools](../../patterns/anti-patterns/bypass-permissions-overrides-allowlist.md)
- [Keep the Agent's Own Program Read-Only Inside Its Sandbox](../../security/keep-agent-program-read-only-in-sandbox.md)
