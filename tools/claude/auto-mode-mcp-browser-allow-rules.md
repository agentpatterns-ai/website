---
title: "Flagged MCP Browser Actions Beat Allow Rules in Auto Mode"
description: "From Claude Code 2.1.340, auto mode blocks MCP browser and simulator actions its safety check flags, even if a rule allows them. What the docs leave open."
tags:
  - claude
  - security
  - agent-design
aliases:
  - MCP browser actions in auto mode
  - allow rule versus auto mode safety check
  - Playwright clicks blocked in auto mode
applies_to: "claude-code@2.1.340"
last_reviewed: 2026-12-10
status: current
---

# Flagged MCP Browser Actions Beat Allow Rules in Auto Mode

> From Claude Code 2.1.340, auto mode blocks MCP browser and simulator actions that its safety check flags, even when a rule allows them.

Canonical web edition: https://agentpatterns.ai/tools/claude/auto-mode-mcp-browser-allow-rules/ · CC BY 4.0

In Claude Code 2.1.340 or later, an allow rule does not guarantee that a flagged MCP browser action runs in auto mode. The changelog entry dated December 8, 2026 reads: "Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them" ([changelog 2.1.340](https://code.claude.com/docs/en/changelog#2-1-340)). The entry blocks the actions the check flags, not every MCP browser action, and it does not name the rule type. This page covers allow rules.

## What the docs leave open

No page checked says what the check flags, which MCP servers count as browser or simulator servers, or why Anthropic made the change. None says whether the block is hard or soft, or whether `autoMode.allow` or a message that names the action clears it. The [permission modes](https://code.claude.com/docs/en/permission-modes), [configure auto mode](https://code.claude.com/docs/en/auto-mode-config) and [permissions](https://code.claude.com/docs/en/permissions) pages, read in December 2026, never mention Playwright or simulators.

## Where the entry sits in the decision order

The permission modes page says that actions matching your allow, ask or deny rules "resolve immediately apart from cases such as these" ([permission modes](https://code.claude.com/docs/en/permission-modes#how-the-classifier-evaluates-actions)). The listed cases include a classifier review of Claude in Chrome actions that an allow rule matches. MCP browser and simulator servers are not on the list, which opens with "such as" and so is not exhaustive. Citing only the list misstates the precedence for these actions.

A `deny` rule still comes first: "Rules are evaluated in order: deny, then ask, then allow" ([permissions](https://code.claude.com/docs/en/permissions#manage-permissions)).

## What a block looks like in an unattended run

A non-interactive `claude -p` run with no `--permission-prompt-tool` has no prompt to fall back to. When classifier blocks reach a threshold of 3 in a row or 20 in total, "the action doesn’t run and Claude keeps working. Claude Code doesn’t stop the run" ([repeated-block thresholds](https://code.claude.com/docs/en/permission-modes#repeated-block-thresholds)).

The docs say this for classifier blocks in general. They do not say whether a flagged MCP click counts toward the thresholds or how it ends a `-p` run. A job could therefore finish with its browser step never run. Test for that.

## Options when the browser step must run

| Option | What the docs support | What to test |
|---|---|---|
| Run the step outside auto mode, for example with `--permission-mode dontAsk --allowedTools "..."` | The permission modes page lists this as the CI route with an exact allowlist | The entry names auto mode only. A classifier review can reach Claude in Chrome actions in Manual, `acceptEdits` and `dontAsk` modes, so confirm your MCP server runs |
| Add the action to `autoMode.allow` in `~/.claude/settings.json` | Allow entries override matching `soft_deny` rules, and `hard_deny` rules ignore them ([configure auto mode](https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules)). The classifier does not read `autoMode` from project settings | The tier of the 2.1.340 block is undocumented, so the entry may do nothing |
| Name the exact action in your prompt | A stated approval that names the action and its specifics can clear a block, but some blocks stay in place ([permission modes](https://code.claude.com/docs/en/permission-modes#approvals-you-state-in-conversation)) | Whether this block is one it clears is undocumented |

## Why it works

Allow rules normally resolve an action at the first step of the decision order, so the classifier never reviews it ([permission modes](https://code.claude.com/docs/en/permission-modes#how-the-classifier-evaluates-actions)). The 2.1.340 entry blocks a flagged MCP browser action even when a rule allows it, so a matching rule does not settle the outcome for that action.

The reason is unstated. The default block list names "Claude in Chrome browser actions that could send page content, cookies, or credentials off-origin" ([permission modes](https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default)) and no MCP server.

## When this backfires

- The change applies from 2.1.340. The entry does not describe earlier behavior, so older installs fall outside this page.
- No source says how often the check flags a browser action. A pipeline that is never flagged gains nothing from a redesign.
- `dontAsk` mode denies every call that would otherwise prompt, so the allowlist must name each tool the job uses that would otherwise prompt ([permission modes](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)).
- A different failure looks similar. Since 2.1.337, `claude -p` and SDK runs end with `is_error: true` and exit 1 "when auto mode could not check an action" ([changelog 2.1.337](https://code.claude.com/docs/en/changelog#2-1-337)). That covers an unchecked action, not a flagged one.

## Example

A nightly job drives a staging login page through a Playwright MCP server in auto mode. The script checks the output the browser step must produce:

```bash
claude -p "Use the Playwright MCP server to open the staging login page and write its page title to out/title.txt" --permission-mode auto
test -s out/title.txt || { echo "browser step did not run"; exit 1; }
```

The file test fails the job when the browser step never ran, whatever the exit status of `claude -p`. A `PermissionDenied` hook can capture the input of each denial ([configure auto mode](https://code.claude.com/docs/en/auto-mode-config#review-denials)).

## Key Takeaways

- In 2.1.340 and later, an allow rule does not guarantee that a flagged MCP browser action runs in auto mode.
- The docs do not define what the check flags or classify the block as hard or soft.
- An unattended `-p` run may skip a blocked step and keep working, so assert on the output.
- To stop an action for certain, use `permissions.deny`, which resolves before allow rules.

## Related

- [Claude Code Auto Mode](auto-mode.md) — the classifier, its decision order and its fallbacks
- [Hard-Deny Classifier Rule](hard-deny-classifier-rule.md) — the tier that user intent and allow entries cannot clear
- [Parameter-Level Permission Rules](tool-param-value-permission-rules.md) — deterministic rules that run outside the classifier
- [Managed PostToolUse Hooks Skip Refused Tool Calls](managed-posttooluse-skips-refused-calls.md) — what a hook sees when a call is refused
- [Deny Fallback for Unattended Permissions](../../patterns/agent-design/deny-fallback-unattended-permissions.md) — what refusing instead of prompting buys and costs
