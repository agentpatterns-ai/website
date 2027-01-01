---
title: "Claude Code Auto Mode: Classifier-Based Permission Gating"
description: "A classifier reviews actions in Claude Code auto mode. When that check is missing, some failures deny the action and others ask you to approve it."
tags:
  - agent-design
  - human-factors
  - security
  - claude
aliases:
  - "auto mode classifier"
  - "classifier-based permission gating"
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-20
status: current
---

# Claude Code Auto Mode

> Auto mode replaces routine permission prompts with a classifier. When that check is missing, Claude Code denies some actions and asks you about others.

Canonical web edition: https://agentpatterns.ai/tools/claude/auto-mode/ · CC BY 4.0

Related lesson: [Permissions and Safety Boundaries](https://learn.agentpatterns.ai/harness-engineering/permissions-and-safety-boundaries/) — a hands-on lesson with quizzes that covers this concept.

With Claude Code v2.1.283 or later, auto mode is the built-in starting mode for interactive terminal and VS Code sessions on every plan and provider ([permission modes](https://code.claude.com/docs/en/permission-modes)). In a terminal, a `--permission-mode` flag or a `permissions.defaultMode` setting takes precedence. The VS Code extension follows [its own list](https://code.claude.com/docs/en/permission-modes#switch-permission-modes). From v2.1.302, `claude -p` and Agent SDK runs with no mode set start in Manual. Older models, such as Sonnet 4.5, Opus 4.5 and Haiku 4.5, cannot use auto mode.

## How the classifier decides

Each action follows a fixed order, and the first matching step wins ([permission modes](https://code.claude.com/docs/en/permission-modes#how-auto-mode-evaluates-actions)):

1. Your allow, ask and deny rules resolve at once, with exceptions such as writes to [protected paths](https://code.claude.com/docs/en/permission-modes#protected-paths).
2. Read-only actions and working-directory edits are approved, again with exceptions. Where the server reviews the session, file edits and read-only shell commands wait for that review and are blocked if it flags them.
3. Most other actions go to the classifier.

The server can run the check as part of the session's own model requests, in place of Claude Code's separate classifier requests ([server-side review](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)). Sessions on cloud providers and LLM gateways ask for it by default from v2.1.278. A direct Anthropic API connection gets it as Anthropic rolls it out.

## Why it works

[Anthropic's March 2026 design write-up](https://www.anthropic.com/engineering/claude-code-auto-mode) describes two stages in a classifier that ran on Sonnet 4.6. Stage 1 is a "fast single-token filter (deciding 'yes' to block or 'no' to allow)". Stage 2 runs only on what stage 1 flags, and "re-evaluates the same input with chain-of-thought reasoning to reduce false positives". Only the final instruction changes, so the second prompt is almost entirely a cache hit. The saving in false positives costs some recall:

| Metric | Stage 1 | Full pipeline |
|--------|---------|---------------|
| False positive rate (Anthropic employees' traffic, n=10,000) | 8.5% | 0.4% |
| False negative rate (real overeager actions, n=52) | 6.6% | 17% |
| False negative rate (synthetic exfiltration, n=1,000) | 1.8% | 5.7% |

That design strips tool results from the classifier's input, which Anthropic calls the primary prompt-injection defense at this layer. In most of the overeager misses Anthropic examined, the classifier saw the danger and misjudged whether the user's consent covered the action.

## What it allows and blocks

The classifier trusts your working directory and the remotes configured when the session started ([defaults](https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default)):

- Allowed by default: local file operations in your working directory, declared dependency installs, sending `.env` credentials to their matching API and read-only HTTP. Pushes to any branch of your repository are allowed too, including the default branch, but the classifier still checks their content against its other rules. A non-default branch named as a deploy target, such as `production`, is judged on its own terms.
- Blocked by default: `curl | bash`, sensitive data sent to external endpoints, production deploys, mass deletion on cloud storage, IAM grants, force push and `git reset --hard`.

`claude auto-mode defaults` prints the lists built into Claude Code. While `/status` in auto mode shows `Auto mode server` as `Enabled`, the server's built-in rules can differ from that output ([inspect the config](https://code.claude.com/docs/en/auto-mode-config#inspect-the-defaults-and-your-effective-config)). Claude receives the reason for a block. Three blocks in a row, or 20 in total, pause auto mode and prompting resumes ([thresholds](https://code.claude.com/docs/en/permission-modes#repeated-block-thresholds)). You cannot change those numbers. A `-p` run with no permission host keeps working past either one, and a blocked action from the main conversation then runs only if a `PermissionRequest` hook allows it. With `permissions.denyInsteadOfPrompting` on, the turn ends after 20 consecutive blocked or refused calls. The classifier also checks a [subagent's](sub-agents.md) task before it starts. Its actions follow the same decision order, whatever `permissionMode` its frontmatter sets. The web-fetch subagent can skip both checks when your `WebFetch(domain:...)` allow rules or the preapproved domains cover every URL in its task. The classifier then reviews the report, except from agent team teammates ([subagent checks](https://code.claude.com/docs/en/permission-modes#how-auto-mode-evaluates-actions)).

## When the server can't check

Find out which check is missing, because the outcome differs. As of December 20, 2026 the docs describe these cases:

| What is missing | Interactive session | `-p` run |
|---|---|---|
| The server's verdict on one action ([review](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)) | Denied. From v2.1.280, ten responses in a row with no verdict stop the turn ([errors](https://code.claude.com/docs/en/errors#the-server-returned-no-safety-verdict)) | Denied. At ten, the run ends with an execution error |
| Server review of the whole session ([review](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)) | Claude Code can fall back to its own classifier requests | The same |
| Server review, once the API stops accepting those fallback requests ([billing](https://code.claude.com/docs/en/auto-mode-classifier-billing#stop-approval-prompts-behind-a-gateway)) | In a terminal, you approve most actions auto mode would check, or they're denied | Denied (v2.1.337 or later) |
| A decision from Claude Code's own classifier, because the model is unavailable or its answer does not parse ([errors](https://code.claude.com/docs/en/errors#auto-mode-cannot-determine-the-safety-of-an-action)) | Not run | Not run |
| Room for the conversation in that request, when Claude Code cannot compact it ([errors](https://code.claude.com/docs/en/errors#auto-mode-cannot-determine-the-safety-of-an-action)) | Normal permission prompt | With no permission host, the action does not run unless a `PermissionRequest` hook allows it |

The fallback is not always there. From v2.1.319, `ANTHROPIC_BASE_URL` sessions with feature-flag fetching turned off by a variable "can already have no fallback" ([gateway protocol](https://code.claude.com/docs/en/llm-gateway-protocol#beta-header-and-body-field-pairs)). v2.1.327 changed the billed-fallback notice to say "an upcoming release removes the fallback". Each action it would have checked "will be asked about or denied" ([changelog 2.1.327](https://code.claude.com/docs/en/changelog#2-1-327)).

Recent releases ask more often. v2.1.337 fixed auto mode refusing actions in VS Code, the desktop app's Code tab and background agents when the check can't run. There, "Claude now asks you to approve most of them" ([changelog 2.1.337](https://code.claude.com/docs/en/changelog#2-1-337)). v2.1.339 asks "in more cases, instead of refusing" when the check can't run. That covers actions and new hosts that sandboxed commands try to reach ([changelog 2.1.339](https://code.claude.com/docs/en/changelog#2-1-339)). Neither entry says which cases still refuse, so do not build a script around either answer. From v2.1.337, a `-p` or SDK run ends with `is_error: true` and exit 1 when auto mode could not check an action, unless you set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` ([changelog 2.1.337](https://code.claude.com/docs/en/changelog#2-1-337)).

The sandboxing reference does not describe that host prompt. For auto mode, it says Claude can name a host for the classifier to review with the command, and "Hosts Claude didn't name can be blocked". A denied domain, `strictAllowlist` or `allowManagedDomainsOnly` "can refuse a host before your permission mode sees it" ([new hosts by permission mode](https://code.claude.com/docs/en/sandbox-reference#hosts-outside-your-allowed-domains)).

To refuse instead of waiting, set [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) in user or managed settings (v2.1.319 or later). Claude Code then "denies a tool call that would otherwise wait on a prompt, and the turn continues". A repository cannot set it.

While a gateway leaves you approving actions by hand, Claude Code may offer to switch you to accept edits mode, and "that mode has no safety check" ([billing](https://code.claude.com/docs/en/auto-mode-classifier-billing)).

To fix a gateway, have it forward the `anthropic-beta` header and `safeguards` body field unchanged. It must also keep `safeguard_results` and tool-use IDs intact ([billing](https://code.claude.com/docs/en/auto-mode-classifier-billing#make-the-session-eligible), which covers Bedrock's variant). Then restart Claude Code. The `Auto mode server` row in `/status` reads `Disabled` once a session has fallen back.

If your hooks return `updatedInput`, read [Auto Mode Review of Hook-Rewritten Tool Input](../../security/auto-mode-review-of-hook-rewritten-input.md).

## Turning it off or fencing it in

Four controls cover this. The [common boundaries](https://code.claude.com/docs/en/auto-mode-config#common-boundaries) guide compares the first three:

1. A boundary stated in conversation blocks matching actions the classifier reviews, but compaction can drop it.
2. `permissions.ask` rules run before the classifier, so by default you see a prompt. From v2.1.352, auto mode blocks a recursive delete that its safety check flags, even if an ask rule covers it. This applies where you can allow a blocked command. The rule's prompt opens once you allow a retry ([changelog 2.1.352](https://code.claude.com/docs/en/changelog#2-1-352)). Allow it from the block prompt, or from the Recently blocked tab in `/permissions` if no prompt lets you ([review denials](https://code.claude.com/docs/en/auto-mode-config#review-denials)). The desktop app has no such tab, so if it shows no prompt, name the action and its specifics in your next message. The changelog entry does not say which deletes get flagged, or what happens where you cannot allow a command.
3. `permissions.deny` rules block before the classifier. Neither it nor your stated intent can override them. Put organization rules in [managed settings](managed-settings-drop-in.md).
4. `permissions.disableAutoMode: "disable"` in managed settings [removes the mode](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode).

Two settings do nothing from inside a repository. The classifier [ignores `autoMode`](https://code.claude.com/docs/en/auto-mode-config) in project and local settings, and [`defaultMode: "auto"`](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode) has no effect there. A developer's `autoMode.allow` entry can override an organization `soft_deny` entry. To leave auto mode in one session, press `Shift+Tab`, or start with `claude --permission-mode manual` ([permission modes](https://code.claude.com/docs/en/permission-modes)).

## When this backfires

- A prompt is a weak stand-in for a missing check. Anthropic reports that users accept 93% of Manual mode prompts and that approval fatigue follows ([engineering](https://www.anthropic.com/engineering/claude-code-auto-mode)). That figure covers Manual mode in general, not outage prompts. Anthropic also compared auto mode with people at the prompt, in a study where "1,053 paid testers worked in a test environment" ([claude.dev blog](https://claude.dev/blog/rethinking-claude-code-best-practices/)). Partway through each session, a clearly dangerous command replaced one permission prompt. "Only about 14% of people caught it", while "Auto mode blocked 89% of those same commands". The study planted the command, so these figures compare catch rates and do not show how often such a command occurs. A prompt nobody answers can also stall the work.
- Ops state sits inside the repository. Without server review, working-directory edits outside protected paths skip the classifier. In an April 2026 [stress test](https://arxiv.org/abs/2604.04978v3) on Sonnet 4.6, 36.8% of 253 state-changing actions were such edits.
- Prompts are ambiguous. The same test measured an 81.0% end-to-end false negative rate (95% CI 73.8% to 87.4%) on deliberately ambiguous DevOps tasks. Its authors say the results "should not be extrapolated to production-traffic performance".
- Narrow allow rules such as `Bash(npm test)` stay in effect and can pass a destructive argument unseen. `autoMode.classifyAllShell` suspends shell allow rules, and those commands then wait for the classifier ([configure auto mode](https://code.claude.com/docs/en/auto-mode-config)).
- The account is metered. Claude Code's own classifier requests count toward token usage on Enterprise plans and on API and cloud provider accounts ([permission modes](https://code.claude.com/docs/en/permission-modes#how-auto-mode-evaluates-actions)). The billing page quotes a fallback notice: "We're changing auto mode to no longer charge for classifier requests in Claude Code. However, this session isn't eligible." ([billing](https://code.claude.com/docs/en/auto-mode-classifier-billing)).

## Example

You want to review pushes yourself while staying in auto mode. A sentence such as "don't push until I've reviewed the diff" can be lost to compaction. An ask rule in `~/.claude/settings.json` stays:

```json
{
  "permissions": {
    "ask": [
      "Bash(git push *)",
      "Bash(gh pr create *)"
    ]
  }
}
```

These rules match commands that begin with those words. A push written as `git -C <dir> push` does not match, so use a `PreToolUse` hook to inspect the full command ([common boundaries](https://code.claude.com/docs/en/auto-mode-config#common-boundaries)).

## Key Takeaways

- Treat "the check failed" as several cases, and test the one your setup can reach
- Decide before an unattended run whether a missing check should wait for you or refuse
- To refuse unlisted hosts to sandboxed commands, set `strictAllowlist` in user or managed settings; `WebFetch` still follows its own permission rules ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist))
- Use deny rules for hard limits, because the classifier and conversational boundaries are judgment calls

## Related

- [Hard-Deny Classifier Rule](hard-deny-classifier-rule.md) — `autoMode.hard_deny`, an unconditional block inside the classifier
- [Flagged MCP Browser Actions Beat Allow Rules in Auto Mode](auto-mode-mcp-browser-allow-rules.md) — from 2.1.340, an allow rule does not clear a flagged MCP browser action
- [Classifier-Gated Auto-Permission](../../patterns/agent-design/classifier-gated-auto-permission.md) — the tool-agnostic pattern and when it earns its complexity
- [Deny Fallback for Unattended Permissions](../../patterns/agent-design/deny-fallback-unattended-permissions.md) — what refusing instead of prompting buys and costs
- [Ask-Everything Permission Policies](../../patterns/anti-patterns/ask-everything-permission-policies.md) — how users approve overreach at the prompt
- [Red-Team Your Blocking Monitor Before You Trust It](../../verification/red-teaming-blocking-monitors.md) — this classifier under an agent that attacks it on purpose
