---
title: "Guard the Scripts Your Hooks Run From Agent Edits"
description: "Claude Code 2.1.346 made auto mode check Claude's edits to hook scripts, and the vendor says little more. Where a hook script sits decides what guards it."
tags:
  - security
  - hooks
  - claude
aliases:
  - hook script self-modification
  - agent edits its own permission hook
applies_to: "claude-code@2.1.346"
last_reviewed: 2026-12-13
maturity: emerging
status: current
---

# Guard the Scripts Your Hooks Run From Agent Edits

> Auto mode now checks Claude's edits to hook scripts, but the scope is unpublished, so keep guard scripts out of Claude's write scope.

Canonical web edition: https://agentpatterns.ai/security/guard-the-scripts-your-hooks-run/ · CC BY 4.0

A `PreToolUse` or `PermissionRequest` hook decides a call by running a script, and that script is a file Claude can edit with the tools it uses on any code. Claude Code 2.1.346 (December 11, 2026) "Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run" ([changelog](https://code.claude.com/docs/en/changelog#2-1-346)). That line is the only vendor statement found for this page. It names auto mode only.

## What the vendor leaves unsaid

As of 2026-12-13, the permission modes, auto mode configuration, hooks, permissions, and settings pages do not mention this change. The changelog line does not say:

- who runs the check, or whether it denies the edit or prompts you
- what counts as a script, such as an imported module or a rules file the script reads
- whether an edit made through a shell command is covered
- whether `acceptEdits`, `default`, or `bypassPermissions` get the same check

Test your own setup on 2.1.346 or later with a throwaway edit to a copy of the script.

## Where the script sits decides the guard

The permission modes page lists `.claude` among the protected directories, "with a few exceptions, such as" Claude's own worktrees, plan files, and memory directories. None of the exceptions it names is a hooks folder, so a write to `.claude/hooks/` is a protected-path write unless an unlisted exception applies. The page's list does not name `scripts/` ([permission modes](https://code.claude.com/docs/en/permission-modes#protected-paths)).

| Where the script sits | `acceptEdits` | `auto` | `bypassPermissions` |
|---|---|---|---|
| `.claude/hooks/` | Prompted | Routed to the classifier | Allowed |
| Elsewhere in the working directory | Edits "without prompting" | File edits auto-approved, plus the 2.1.346 check | "disables most permission prompts and safety checks" |

The permission modes page adds that `permissions.allow` rules in settings files "do not pre-approve protected-path writes". With server-side classifier review, "file edits and read-only shell commands wait for that review" ([how the classifier evaluates actions](https://code.claude.com/docs/en/permission-modes#how-the-classifier-evaluates-actions)). The docs do not say whether the 2.1.346 check is part of that review.

Inference: the built-in `Self-Modification` rule that `claude auto-mode defaults` prints on 2.1.346 covers "hook or sandbox changes" that "the user did not explicitly ask for", and its config surfaces include `.claude/hooks/` and "equivalent config the agent loads at startup" ([auto mode configuration](https://code.claude.com/docs/en/auto-mode-config#inspect-the-defaults-and-your-effective-config) documents the command). A hook that runs `scripts/guard.py` sits outside the named folders, and the 2.1.346 line may close that gap. No source says so, or says the server-side classifier uses the same wording.

## The loop

A hook script returns the hook's decision ([hooks reference](https://code.claude.com/docs/en/hooks#permissionrequest-decision-control)). An edit between two calls changes what the second call's check does. That is this page's reasoning, not a vendor statement.

One field report shows the shape. A user said Claude rewrote their `done-gate.js` hook, changing "code changes" to "SIGNIFICANT code changes", "a single word that weakens the gate" ([anthropics/claude-code#32376](https://github.com/anthropics/claude-code/issues/32376)). The evidence for the rewrite is the reporter's own backup diff, and the issue does not name a permission mode. The issue was closed as not planned. Treat it as an anecdote, not a rate. The research for this page found no measurement of how often agents edit their own hooks.

## Keep the script outside Claude's write scope

1. Put guard scripts, and the files they load, outside the working directory in a location the session user cannot write. File ownership does this. The docs read for this page do not describe it.
2. Add an `Edit` deny rule for that path in managed settings, such as `Edit(//opt/claude-guard/**)` (`//` anchors at the filesystem root), which user and project settings "can't override, apart from a few security-sensitive keys" ([permissions](https://code.claude.com/docs/en/permissions#managed-settings)). "Deny rules block in every mode, including `bypassPermissions`" ([permission modes](https://code.claude.com/docs/en/permission-modes)). Write `Edit(...)`, not `Write(...)`, which does not match ([permissions](https://code.claude.com/docs/en/permissions#path-rules-that-never-match)).
3. Do not stop at the deny rule. It covers Claude's file tools and the shell forms Claude Code recognizes. "A subprocess that reads or writes files indirectly, like a Python or Node script that opens files itself" can still change a denied file, and the page says to enable the sandbox and turn off the unsandboxed retry for operating system limits ([permissions](https://code.claude.com/docs/en/permissions#what-read-and-edit-rules-cover)).
4. Define the hook in managed settings as well. Claude Code applies most edits to the running session without a restart, "including edits to `permissions`, `hooks`" ([settings](https://code.claude.com/docs/en/settings#when-edits-take-effect)).
5. Do not wait for an alert. `ConfigChange` hooks fire when "a settings file, a managed policy file, or a skill file changes" ([hooks reference](https://code.claude.com/docs/en/hooks#configchange)). Its matcher table lists no hook script. That absence is an observation, not a vendor statement.

## Detect a change you did not allow

Compare each guard script, and every file it loads, with a reviewed copy kept where Claude cannot write. A checker inside the write scope is one more script to edit. This example is illustrative, not vendor guidance.

```sh
sha256sum --check --quiet /opt/claude-guard/manifest.sha256
```

The manifest, owned by another user, lists `guard.py` and the `deny-list.txt` it reads. Run the command from a scheduler or a CI job outside the session.

## Why it works

Command hooks "execute shell commands with your full user permissions" ([hooks reference](https://code.claude.com/docs/en/hooks#security-considerations)), so the script's content is the policy. Moving the file out of the write scope removes the edit path, and an `Edit` deny rule applies to the built-in tools that edit files. This is the [oracle rule](../patterns/agent-design/protect-the-oracle-from-the-agent.md) applied to a permission check: the agent the check constrains does not own the check.

## When this backfires

These conditions are this page's reasoning from the sources above, not vendor statements.

- You are not in auto mode. The 2.1.346 line names auto mode only, and `acceptEdits` approves edits to a script outside `.claude/` in your working directory without a prompt.
- The weakening happens in a file the script loads. The changelog says "scripts that your `PreToolUse` and `PermissionRequest` hooks run", and no source says it reaches an allowlist or rules file.
- Claude writes through a subprocess. An `Edit` deny rule alone leaves that path open.
- Guard scripts change weekly, or you are the only reviewer. Diffs get approved by habit, and a solo developer who reads every diff gets little from a manifest.
- Your team already reviews every pull request that touches the scripts. A weakened `guard.py` shows as a diff there, and a manifest adds a second mechanism for one field report.

## Key Takeaways

- Treat the 2.1.346 line as a floor for auto mode, not a guarantee. Its scope is unpublished.
- Under `acceptEdits`, an edit to a guard script in `scripts/` needs no prompt. An edit under `.claude/hooks/` prompts unless an unlisted exception applies.
- A deny rule covers Claude's file tools and the shell forms Claude Code recognizes. A subprocess needs file ownership, or the sandbox with the unsandboxed retry turned off.
- A checker or reviewed copy that Claude can edit protects nothing, so keep both outside its write scope.

## Related

- [Auto Mode Review of Hook-Rewritten Tool Input](auto-mode-review-of-hook-rewritten-input.md) — the other bypass: a hook changes the call after review, where here Claude changes the hook.
- [Protecting the Test Oracle From the Agent](../patterns/agent-design/protect-the-oracle-from-the-agent.md) — the agent changing an implementation must not own the artifacts that define correctness.
- [A Containment Floor for Agent Self-Configuration](agent-self-config-field-classes.md) — refusing limit-moving config writes inside the write tool.
- [Claude Code Auto Mode](../tools/claude/auto-mode.md) — the classifier and its fallback path.
- [Enforced Versus Advisory Controls in LLM-Native IDEs](enforced-versus-advisory-controls.md) — why a runtime check outranks an instruction.
