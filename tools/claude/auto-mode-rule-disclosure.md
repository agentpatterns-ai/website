---
title: "Claude Code Auto Mode Rule Disclosure: Writing Rules Claude Reads"
description: "From 2.1.353, auto mode shows Claude your deny, soft_deny and hard_deny rules. What still holds once Claude reads them, and how to word them."
tags:
  - claude
  - security
  - instructions
aliases:
  - auto mode block rule disclosure
  - deny rules shown to Claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-19
status: current
---

# Claude Code Auto Mode Rule Disclosure

> From Claude Code 2.1.353, auto mode shows Claude your block rules, so each rule has to hold after Claude reads it.

Canonical web edition: https://agentpatterns.ai/tools/claude/auto-mode-rule-disclosure/ · CC BY 4.0

The 2.1.353 changelog entry, dated December 18, 2026, reads: "Changed auto mode to show Claude the block rules from your settings (`permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny`), on every provider, so it runs into them less often" ([changelog 2.1.353](https://code.claude.com/docs/en/changelog#2-1-353)). This page's test for each rule: would you let Claude quote it, and does its control still work once Claude has read it?

As of December 19, 2026, the docs on auto mode configuration, permissions and permission modes do not mention the disclosure, so this page does not say how managed settings or subagents are treated, or whether you can turn it off.

## What holds after Claude reads a rule

| Setting | Who decides | What stays open |
|---|---|---|
| `permissions.deny` | Claude Code, before the classifier | Calls the rule does not match |
| `autoMode.hard_deny` | The classifier, reading your prose | Its judgment, and calls it never reviews |
| `autoMode.soft_deny` | The classifier, reading your prose | Its judgment, `allow` entries, explicit user intent and calls it never reviews |

A `permissions.deny` rule "Blocks before the classifier is consulted. Neither the classifier nor user intent can override it" ([common boundaries](https://code.claude.com/docs/en/auto-mode-config#common-boundaries)). The two `autoMode` lists are prose "read as natural-language rules". User intent and `allow` exceptions do not apply to `hard_deny`, and both can override `soft_deny` ([override rules](https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules)). The classifier does not review every call. A call that a narrow `permissions.allow` rule matches can resolve without it, and so can read-only actions and working-directory file edits outside protected paths. In a session with server-side classifier review, file edits and read-only shell commands do wait for that review ([decision order](https://code.claude.com/docs/en/permission-modes#how-auto-mode-evaluates-actions)).

A bare tool name in `permissions.deny`, such as `Bash`, removes the tool from Claude's context ([manage permissions](https://code.claude.com/docs/en/permissions#manage-permissions)). A scoped `Bash` pattern such as `Bash(git push *)` leaves more open. It "covers the invocation Claude usually produces and isn't a security boundary around the program" ([Bash rule limits](https://code.claude.com/docs/en/permissions#bash-rule-limits)). In the docs' examples, that pattern misses `git -C . push origin main`, and `Bash(curl *)` misses `/usr/bin/curl`. Your other rules and the permission mode decide those calls.

A project's deny rules can be read without any disclosure. They sit in `.claude/settings.json` [in the repository](https://code.claude.com/docs/en/auto-mode-config#where-the-classifier-reads-configuration), and auto mode approves read-only actions there by default ([permission modes](https://code.claude.com/docs/en/permission-modes#how-auto-mode-evaluates-actions)).

## Write rules Claude can read

- Name the result you want to prevent. A rule that names one command says nothing about the other ways to get there.
- Keep [internal hostnames](../../security/internal-hostname-disclosure-agent-context.md), customer names and a check's blind spots out of the text. Assume Claude can quote any of it.
- Back a hard limit with a second control. For filesystem and network enforcement that does not depend on command text, the docs point to sandboxing. To inspect a full command with your own logic, they point to a `PreToolUse` hook ([Bash rule limits](https://code.claude.com/docs/en/permissions#bash-rule-limits)).
- Try other spellings of each denied command and see what stops them.

## Why it works

This page's reading is that Claude picks its next action from its context. A rule there lets it choose a permitted route first, instead of meeting the rule at a denial. The [changelog entry](https://code.claude.com/docs/en/changelog#2-1-353) says Claude then runs into the rules less often, and gives no figure.

Enforcement is a separate step. "Permission rules are enforced by Claude Code, not by the model" ([manage permissions](https://code.claude.com/docs/en/permissions#manage-permissions)). Reading a deny rule can change what Claude tries. It does not change what the rule matches.

## When this backfires

- You read fewer denials as safer behavior. Except in a `-p` run with no permission host, auto mode pauses after [3 classifier blocks in a row or 20 in total](https://code.claude.com/docs/en/permission-modes#repeated-block-thresholds). A call Claude avoids making adds to neither count.
- A mod that handles the `tool.check` event is installed, and the session has no managed settings, no `managed-mcp.json` and no Team or Enterprise `/login`. The mod can then approve a call a `PreToolUse` hook blocked, and some calls a deny rule refuses ([precedence among rules, hooks and mods](https://code.claude.com/docs/en/permissions#extend-permissions-with-hooks)).
- You assume an agent that knows it is watched behaves better, or worse. The evidence is mixed, and neither study below tests a rule list.

One study gave agents a malicious hidden side task on SHADE-Arena and CUA-SHADE-Arena, then ran LLM monitors against them. An agent's knowledge that it was monitored "substantially degrades the monitor's reliability" ([Kale et al.](https://arxiv.org/abs/2508.19461v1)). The aware agent knew it would be inspected, but not how the monitor worked. Another, on multi-agent sabotage, told one attacker model, Gemini 3.1 Pro, that a monitor would see its work, and asked it to be subtle. Sabotage success fell from 80% to 38% over 11 task pairings, five runs each. Adding a hint to write cover stories brought it back to 65% ([Radev et al.](https://arxiv.org/abs/2605.29178v2)).

## Example

Both rules go in `~/.claude/settings.json`. The classifier does not read `autoMode` from project settings ([configuration scopes](https://code.claude.com/docs/en/auto-mode-config#where-the-classifier-reads-configuration)).

**Before** — the rule names one command:

```json
{
  "autoMode": {
    "soft_deny": ["$defaults", "Never run terraform apply"]
  }
}
```

**After** — the rule names the result:

```json
{
  "autoMode": {
    "soft_deny": ["$defaults", "Never change production infrastructure, by any tool or script"]
  }
}
```

The second rule is still the classifier's judgment, and user intent can clear it. Where the change must never happen, add controls that do not rest on that judgment.

## Key Takeaways

- When you move to 2.1.353 or later, reread your existing rule strings as prompt text.
- Do not use a fall in blocked calls as a safety measure. Test whether the denied action can still happen.
- Keep a `permissions.deny` rule for the known command beside the prose rule that names the result.

## Related

- [Hard-Deny Classifier Rule](hard-deny-classifier-rule.md) — precedence and syntax for the classifier's lists
- [Claude Code Auto Mode](auto-mode.md) — evaluation order and what the classifier does
- [Recovery Hints on Permission Denials](../../patterns/anti-patterns/recovery-hints-on-denials.md) — what to write in the message a denial returns
- [Red-Team Your Blocking Monitor Before You Trust It](../../verification/red-teaming-blocking-monitors.md) — attacks by an agent that knows the monitor's design
- [Enforced vs Advisory Controls](../../security/enforced-versus-advisory-controls.md) — controls the runtime enforces against ones the model only reads
