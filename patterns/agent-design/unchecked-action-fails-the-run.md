---
title: "Run-Level Failure When Auto Mode Cannot Check an Action"
description: "Claude Code 2.1.337 ends a headless run with is_error true and exit 1 when auto mode could not check an action. Read is_error beside subtype."
tags:
  - agent-design
  - claude
  - automation
  - security
aliases:
  - unchecked action run error
  - auto_mode_unchecked result flag
  - CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-07
maturity: emerging
status: current
---

# Run-Level Failure When Auto Mode Cannot Check an Action

> Claude Code 2.1.337 ends a `claude -p` or SDK run with `is_error: true` and exit 1 when auto mode could not check an action.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/unchecked-action-fails-the-run/ · CC BY 4.0

The flag applies to `claude -p` and Agent SDK runs on Claude Code 2.1.337 or later (December 4, 2026). The opt-out keeps `is_error` false but does not always keep the exit code at 0. The changelog entry is one line: "Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out" ([changelog 2.1.337](https://code.claude.com/docs/en/changelog#2-1-337)).

## What changed

By default the unchecked action is denied, not allowed. From Agent SDK v0.3.339, `askWhenAutoModeCannotCheck: true` sends tool calls to your `canUseTool` callback when the check does not run for the session, and an allowed call runs unchecked. The calls stay denied if you or your administrator added auto mode block rules ([SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript#options)). When the server gives no verdict, "Claude Code denies the action rather than run it unreviewed" ([Choose a permission mode](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)). When the conversation is too long for the classifier request and Claude Code can't compact it on its own, the main conversation of a `-p` run without `--permission-prompt-tool` has "no prompt to fall back to, so the action doesn't run and the run continues" ([Errors](https://code.claude.com/docs/en/errors#auto-mode-cannot-determine-the-safety-of-an-action)). [Auto Mode](../../tools/claude/auto-mode.md) covers the per-action denial, thresholds and ten-no-verdict stop.

This page covers the run's final status. The denied call lands in the result's `permission_denials` array with an `auto_mode_unchecked` field, which needs Agent SDK v0.3.337 or later. The field takes two values ([SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript#sdkpermissiondenial)):

- `no_check_in_session`: "the check doesn't run for the session"
- `no_verdict`: "the check gave no verdict on this call"

The same reference says you can receive a `success` result with `is_error: true` when such an entry exists. So `subtype` can be `success` while `is_error` is true.

## Reading the result

The Agent SDK loop guide says "The `subtype` field (available in both SDKs) is the primary way to check termination state", and its sample branches on `message.subtype == "success"` ([Agent loop](https://platform.claude.com/docs/en/agent-sdk/stop-reasons)). My inference: a caller that copies that branch reads an unchecked run as a success. The [Agent SDK page](../../tools/claude/agent-sdk.md) already says to check `subtype` rather than `is_error` alone. This case needs both.

The two values suggest two routes, which is my inference and not documented guidance. `no_check_in_session` describes the session, so a retry on the same configuration will likely meet it again. `no_verdict` describes one call. For an unavailable classifier, the errors page says "Retry after a few seconds; Claude sees the same message and usually retries on its own" ([Errors](https://code.claude.com/docs/en/errors#auto-mode-cannot-determine-the-safety-of-an-action)).

## Why it works

A gate has three outcomes: allow, deny, no verdict. By default Claude Code maps the third to a per-action deny, which keeps the action from running. That denial sits in the `permission_denials` list, and a scheduler that never opens the list cannot see it. Setting `is_error` and the exit status puts the missing-verdict fact where a scheduler already looks. Anthropic states no rationale, so this reading is mine, built from the changelog line and the reference pages above.

A plain classifier block is a different case. The SDK reference ties `is_error` to `auto_mode_unchecked` entries, and the permission-modes page says that in a `-p` run without `--permission-prompt-tool`, repeated blocks do not end it: "Claude Code doesn't stop the run" ([Choose a permission mode](https://code.claude.com/docs/en/permission-modes#repeated-block-thresholds)).

## Example

This sketch uses only fields the SDK reference documents, to route an unchecked run apart from a content failure. `reportInfrastructureFault` is a placeholder for your own handler.

```ts
for await (const message of query({ prompt, options })) {
  if (message.type === "result") {
    const unchecked = message.permission_denials
      .map((d) => d.auto_mode_unchecked)
      .filter(Boolean);
    if (message.is_error && unchecked.length > 0) {
      reportInfrastructureFault(unchecked);
    }
  }
}
```

## The opt-out and what it leaves open

Setting `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` to `1` keeps a `success` result's `is_error` false. It does not remove every exit 1: "With text or JSON output, `claude -p` can still exit with code 1 if auto mode's safety check doesn't run for the session" ([environment variables](https://code.claude.com/docs/en/env-vars)). The same page says "Claude Code reads the variable from the launch environment only." So whoever owns the launch environment owns the policy, which is my inference.

The docs leave these open, so do not assume either answer:

- The exit code of a `stream-json` run, or of a `no_verdict` run, under the opt-out.
- Whether a denial that Claude later retries past still sets `is_error`.
- Which of the documented no-verdict cases map to `no_check_in_session` and which to `no_verdict`.
- Whether the opt-out changes what `permission_denials` lists.

## When this backfires

- Gateway fleets. An LLM gateway or proxy that cuts responses short or makes the results unreadable can cause no-verdict denials ([Choose a permission mode](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)). Runs behind one can end flagged.
- Retry wrappers that treat exit 1 as a content failure. They rerun the whole task, and pay for it again, to answer a fault in the safety check.
- Advisory or read-only runs. If the deliverable is complete and the unchecked action was optional, the flag can page someone for finished work. Without the opt-out, a caller can read `permission_denials` and fail only on the tools that matter. A global opt-out discards the signal for the runs where it matters.
- Mixed-version fleets. The field needs Agent SDK v0.3.337 and the opt-out needs Claude Code 2.1.337, so hosts on either side of those versions differ and one fleet can behave two ways.

## Other tools

Codex's auto-review reviewer fails closed per action too: "Prompt-build, review-session, and parse failures fail closed. Timeouts are surfaced separately, but the action still does not run" ([Codex approvals and security](https://developers.openai.com/codex/agent-approvals-security)). That page does not say whether a `codex exec` run's exit status changes after a failed review, so a run-level equivalent is undocumented there.

## Key Takeaways

- Read `is_error` and `permission_denials[].auto_mode_unchecked` as well as `subtype` and the exit code. A `success` subtype does not rule out an unchecked action.
- Route an unchecked run as an infrastructure fault, not a content failure, and do not retry the whole task blindly.
- Treat the opt-out as a policy owned by the launch environment. It keeps `is_error` false, and with text or JSON output `claude -p` can still exit 1 when the check does not run for the session.
- Test your gateway before a fleet rollout. A gateway that cuts responses short or makes the results unreadable can cause no-verdict denials.

## Related

- [Deny-Fallback Permissions for Unattended Agent Runs](deny-fallback-unattended-permissions.md) — the denial that keeps the run going, without the run-level flag
- [Failed Reviewer Is Not a Clean Pass](../multi-agent/failed-reviewer-not-clean-pass.md) — the same rule in fan-out review: a check that did not run is not a pass
- [Declaring a Per-Hook Failure Mode for Agent Policy Gates](../../security/per-hook-failure-mode.md) — fail closed or open when a gate breaks, declared per hook
- [Auto Mode](../../tools/claude/auto-mode.md) — the classifier pipeline, thresholds and server-side check
- [Claude Agent SDK](../../tools/claude/agent-sdk.md) — the result message these fields sit on
