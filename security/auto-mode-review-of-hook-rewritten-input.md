---
title: "Auto Mode Review of Hook-Rewritten Tool Input"
description: "Claude Code's server check reviews the tool call Claude wrote, not a hook's rewrite. What gets denied, what is exempt, and what to audit."
tags:
  - security
  - hooks
  - claude
aliases:
  - hook-rewritten input classifier review
  - updatedInput in auto mode
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-09
maturity: emerging
status: current
---

# Auto Mode Review of Hook-Rewritten Tool Input

> Auto mode's server check reviews the input Claude wrote, so a hook rewrite with no `permissionDecision` can get the call denied.

Canonical web edition: https://agentpatterns.ai/security/auto-mode-review-of-hook-rewritten-input/ · CC BY 4.0

This applies when your session is in auto mode, the server reviews its actions, and a `PreToolUse` hook returns `updatedInput`, the field that replaces a tool's input. The vendor states the mismatch: the server reviewed "the input Claude wrote, not the input your hook returned". With no `permissionDecision`, "Claude Code can deny the changed call" ([hooks reference](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode)). The denial "isn't a judgment that the action is unsafe" ([error reference](https://code.claude.com/docs/en/errors#hook-changed-input-after-review)).

Many sessions ask for server review on new enough versions. They include direct Anthropic API connections (as Anthropic rolls it out), Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, LLM gateways, and Anthropic-hosted cloud sessions ([permission modes](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)). The `Auto mode server` row in `/status` shows whether yours runs on the server ([changelog 2.1.278](https://code.claude.com/docs/en/changelog#2-1-278)).

## When the changed call is denied

In interactive terminal and VS Code sessions on a direct Anthropic API connection, the denial includes `a hook changed this call's input after auto mode reviewed it`. Later calls in the same response can be denied too, as `another call in this response was changed after auto mode reviewed it, or could not be confirmed unchanged` ([error reference](https://code.claude.com/docs/en/errors#hook-changed-input-after-review)).

After that denial, Claude can issue the changed call again so the server reviews it. If Claude repeats the changed input exactly in its next response, your hook still runs and can deny the call or send it to the permission prompt. "Any `updatedInput` it returns is dropped, so what runs is what the server reviewed" ([hooks reference](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode)).

Some rewrites avoid the denial in those same sessions. A `command` hook in settings or a plugin's hooks file can change Bash, PowerShell, Monitor, Edit, Write, and NotebookEdit calls without it. The denial can still appear, "such as when any hook changed an earlier call in the same Claude response or a Bash command asks to run outside the sandbox" ([hooks reference](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode)). That section does not say what reviews the exempt calls.

Claude Code 2.1.340 (December 8, 2026) fixed "auto mode refusing many actions that one of your hooks had changed" ([changelog](https://code.claude.com/docs/en/changelog#2-1-340)). The entry does not say which actions or hooks it covers. Test your rewrite hooks on 2.1.340 or later before you rely on the denial behavior above.

## Who decides each kind of rewrite

| Hook output | What the vendor documents |
|---|---|
| `PreToolUse` rewrite, no `permissionDecision` | The server reviewed the original, and Claude Code can deny the changed call ([hooks reference](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode)) |
| `PreToolUse` rewrite with `"ask"` | The prompt shows you the modified input ([decision control](https://code.claude.com/docs/en/hooks#pretooluse-decision-control)). In auto mode, `"ask"` normally goes to the prompt and the classifier does not decide it, with exceptions such as protected-path writes ([ask decisions](https://code.claude.com/docs/en/hooks#pretooluse-ask-decisions-in-auto-mode)) |
| `PreToolUse` rewrite with `"allow"` | `"allow"` skips the permission prompt, with listed exceptions ([decision control](https://code.claude.com/docs/en/hooks#pretooluse-decision-control)) |
| `PermissionRequest` `"allow"` with a rewrite | The new input is "re-evaluated against deny and ask rules" ([PermissionRequest](https://code.claude.com/docs/en/hooks#permissionrequest-decision-control)). That section mentions no classifier re-review |

Do not treat `"allow"` as a way past the denial. The hooks reference describes the denial for a rewrite with no `permissionDecision`. The permission modes page words it without that condition: if a hook or mod changes an action's input after the server's review, "Claude Code can deny the action with no verdict" ([permission modes](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)).

## The announced end of the built-in check

Claude Code 2.1.339 (December 7, 2026) added two warnings ([changelog](https://code.claude.com/docs/en/changelog#2-1-339)):

- "Added a warning that auto mode's built-in safety check is ending, in sessions that connect to Anthropic directly or through a gateway and don't get the server-side check that replaces it"
- "Added a warning about what will change for hooks that edit tool input after auto mode's built-in safety check ends, for sessions that connect to Anthropic directly or through a gateway"

Neither line says what will change for those hooks, or when the check ends. As of 2026-12-09, the hooks, permission modes, and error references do not say either. They also leave open which version of a rewritten call Claude Code's own classifier reads. The permission modes page says its inputs include tool calls, without saying which version ([how the classifier evaluates actions](https://code.claude.com/docs/en/permission-modes#how-the-classifier-evaluates-actions)).

## Controls that act on the rewritten input

- Permission rules are evaluated "against the input your hook returns, not the input Claude sent" ([decision control](https://code.claude.com/docs/en/hooks#pretooluse-decision-control)).
- A matching deny rule blocks the call, and a matching ask rule still prompts when the hook returned `"allow"` or `"ask"` ([permissions](https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods)).
- Since 2.1.300, `updatedInput` is validated like Claude's own input: unknown keys are dropped, and input the tool rejects denies the call ([changelog](https://code.claude.com/docs/en/changelog#2-1-300)).

One exception involves mods. In a setup without managed settings, a `managed-mcp.json` file, or a Team or Enterprise `/login` as the credential, a mod that handles `tool.check` can skip an ask-rule prompt. It can also approve a call a `PreToolUse` hook blocked, and some calls a deny rule refuses ([permissions](https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods)).

## Audit your rewrite hooks

1. List what rewrites input, using `/hooks` for hooks and `/plugin` in a terminal session for mods ([error reference](https://code.claude.com/docs/en/errors#hook-changed-input-after-review)). Note each one's type, location, tool, and `permissionDecision`.
2. Mark every rewrite outside the exemption above: another hook type or location, another tool, or another session type.
3. Move enforcement out of the rewrite. Where a rewrite exists to stop a dangerous form of a command, refuse that form with a deny rule or a `"deny"` decision instead. A Bash deny rule "doesn't match the same program invoked in a different form" ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)).
4. Keep one rewriting hook per tool. With several, "Claude Code doesn't merge the rewrites or guarantee which rewrite the tool runs with" ([hooks guide](https://code.claude.com/docs/en/hooks-guide#limitations)).
5. In interactive terminal and VS Code sessions on a direct connection, search transcripts for both denial strings. Repeat the audit after upgrades.

## Why it works

Server review happens "as part of the session's model requests" ([permission modes](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)), so the verdict describes the call Claude wrote. A hook changes the call after that, and the review "doesn't cover what would run" ([error reference](https://code.claude.com/docs/en/errors#hook-changed-input-after-review)). Reissuing the call puts the new text into a response the server can review.

## When this backfires

In interactive terminal and VS Code sessions on a direct connection, leaving your hooks alone is a defensible choice. The vendor says you need no hook change for this denial unless Claude reports that auto mode could not check the call ([hooks reference](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode)). The price is reissued calls, sometimes including later calls that your hook never touched.

The audit also returns little in these cases:

- Your hooks block or prompt without returning `updatedInput`.
- You work in an interactive terminal or VS Code session on a direct connection, and every rewrite is an exempt `command` hook. Recheck this once the built-in check ends.

Do not swap a rewrite hook for an instruction to Claude to save the retries. That trades an [enforced control for an advisory one](enforced-versus-advisory-controls.md).

## Example

A `PreToolUse` command hook in settings, matched to Bash, prints this on exit 0. The shape follows the [hooks reference](https://code.claude.com/docs/en/hooks#pretooluse-decision-control), and the command is illustrative.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "updatedInput": {
      "command": "npm test -- --ci",
      "description": "Run the test suite"
    }
  }
}
```

In an interactive terminal session on a direct connection, this rewrite falls under the exemption, though the denial can still appear. The hooks reference states no exemption for a `-p` run, so expect that the changed call can be denied wherever the server reviews it.

With `"permissionDecision": "ask"` added, the call normally goes to a permission prompt that shows the rewritten command ([ask decisions](https://code.claude.com/docs/en/hooks#pretooluse-ask-decisions-in-auto-mode)). In a `-p` run where no one can answer, Claude Code denies the call and Claude reads your `permissionDecisionReason`, if you set one ([decision control](https://code.claude.com/docs/en/hooks#pretooluse-decision-control)).

## Key Takeaways

- "Was this call reviewed?" and "is the executed call the reviewed one?" are separate questions. Ask the second of every hook that returns `updatedInput`.
- A deny rule is checked against the input your hook returns, whatever a classifier read. A Bash deny rule covers the invocation Claude usually produces and "isn't a security boundary around the program" ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)). Check the mod exception too.
- Date any note that a rewrite hook is exempt, with its Claude Code version. The 2.1.339 changelog announces a warning about these hooks without saying what changes.

## Related

- [A PermissionRequest Rewrite Can Move a Command Outside the Sandbox](permissionrequest-rewrite-sandbox-exit.md) — the sandbox side of reviewing a rewrite.
- [Fall Back to the No-Hook Decision When a Permission Check Errors](hook-allow-failed-permission-check.md) — what happens when the check after a hook `"allow"` errors.
- [Claude Code Auto Mode](../tools/claude/auto-mode.md) — the classifier, its fallback path, and gateway requirements.
- [Deny-Fallback Permissions for Unattended Agent Runs](../patterns/agent-design/deny-fallback-unattended-permissions.md) — what a prompt becomes with nobody to answer it.
- [Enforced Versus Advisory Controls in LLM-Native IDEs](enforced-versus-advisory-controls.md) — why a runtime check outranks an instruction.
- [Rewriting Workaround Hooks That Outlive the Bug They Cover](../patterns/anti-patterns/stale-input-rewriting-workaround-hooks.md) — a rewrite hook written for a harness bug turns harmful when the harness changes.
