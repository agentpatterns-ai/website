---
title: "Where to Put Strict Rules Instead of MEMORY.md (Claude Code Auto Memory)"
description: "From 2.1.348, Claude Code stops presenting MEMORY.md as instructions to follow exactly. Use CLAUDE.md, AGENTS.md, or hooks for strict rules and size the index."
tags:
  - claude
  - instructions
  - memory
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-26
status: current
---

# Where to Put Strict Rules Instead of MEMORY.md (Claude Code Auto Memory)

> From 2.1.348, Claude Code stops presenting `MEMORY.md` as instructions to follow exactly; put strict rules in instruction files.

Canonical web edition: https://agentpatterns.ai/tools/claude/auto-memory-index-rule-placement/ · CC BY 4.0

The [2.1.348 changelog](https://code.claude.com/docs/en/changelog#2-1-348) reads: "Changed auto memory so that `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`". Moving rules there does not enforce them: Claude Code [treats both as context](https://code.claude.com/docs/en/memory), and `AGENTS.md` repositories need another target.

## Where each rule goes

| What you have | Where it goes |
|---|---|
| An action that must be blocked | A [`PreToolUse` hook](https://code.claude.com/docs/en/memory) |
| A strict team rule | `CLAUDE.md`, or `AGENTS.md` if the repository relies on it |
| A strict personal rule | `~/.claude/CLAUDE.md`, which [loads alongside `AGENTS.md`](https://code.claude.com/docs/en/memory#agents-md) |
| Your preferences, corrections, context Claude cannot derive from the code | [Auto memory](https://code.claude.com/docs/en/memory#claude-md-vs-auto-memory) |
| Detail behind a memory entry | A [topic file](https://code.claude.com/docs/en/memory#how-it-works) beside the index |

Asking Claude to remember something [saves it to auto memory](https://code.claude.com/docs/en/memory#view-and-edit-with-%2Fmemory), so rules can collect there. To put one in `CLAUDE.md`, say "add this to CLAUDE.md" or edit the file through `/memory`.

In an `AGENTS.md` repository, a new `CLAUDE.md` or `CLAUDE.local.md` changes what loads. [By default](https://code.claude.com/docs/en/memory#agents-md), "Claude reads `AGENTS.md` only when you have no `CLAUDE.md` in your working directory or above it", and `CLAUDE.local.md` counts for that check. Put the rule in `AGENTS.md`, or in `.claude/rules/`, which does not count.

## Size the `MEMORY.md` index

While auto memory is on, the [first 200 lines or 25KB](https://code.claude.com/docs/en/memory#how-it-works) of `MEMORY.md`, whichever comes first, load at session start. Topic files do not load at startup. Claude reads them when it needs them.

You can notice and inspect an oversized index in three ways:

- From [2.1.354](https://code.claude.com/docs/en/changelog#2-1-354), a start-up warning and a `/status` line appear when the index is over the limit.
- When Claude's own write leaves it over, Claude Code [returns an error to Claude](https://code.claude.com/docs/en/errors#memory-index-is-over-its-read-limit), so you may notice it only in the transcript.
- `/memory` opens the files so you can [audit them](https://code.claude.com/docs/en/memory#audit-and-edit-your-memory).

To shrink it, the [errors reference](https://code.claude.com/docs/en/errors#memory-index-is-over-its-read-limit) advises one line per entry, detail moved into topic files, and stale entries merged or dropped.

## Why placement matters

Claude Code decides how each file is presented and how much of it loads. Since 2.1.348 it [no longer presents](https://code.claude.com/docs/en/changelog#2-1-348) the index as instructions to follow exactly, and text past the limit is [dropped on load](https://code.claude.com/docs/en/errors#memory-index-is-over-its-read-limit). `CLAUDE.md` is where the changelog sends strict rules, but it gives no guarantee either. It arrives as a user message, and [the docs say](https://code.claude.com/docs/en/memory#claude-isnt-following-my-claude-md) "there's no guarantee of strict compliance, especially for vague or conflicting instructions". The changelog entry gives no figure for how much the change affects behavior.

## When this backfires

- The item is a personal preference. The docs say shared project instructions should [focus on project-level standards rather than personal preferences](https://code.claude.com/docs/en/memory).
- You move everything out of the index. The docs [target under 200 lines per `CLAUDE.md` file](https://code.claude.com/docs/en/memory), because longer files consume more context and reduce adherence.
- You expect a layout change to fix compliance. Within the conditions it tested, a [study of Claude Code sessions](https://arxiv.org/abs/2605.10039v1) found no detectable effect, after multiple-testing correction, from file size, instruction position, file architecture or contradictions in adjacent files. It measured one trivial annotation and did not test auto memory.
- The rule has to reach a subagent. The [documented startup context](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup) of a non-fork subagent lists `CLAUDE.md` files and does not list your main auto memory. The built-in Explore, Plan and `web-fetch` agents skip `CLAUDE.md`, so restate the rule in the delegation prompt.
- Auto memory is [off](https://code.claude.com/docs/en/memory#enable-or-disable-auto-memory). The index loads only while it is on.

Keeping rules in memory still has a case. Auto memory [takes no manual effort](https://code.claude.com/docs/en/memory#claude-md-vs-auto-memory). The [2.1.345 changelog](https://code.claude.com/docs/en/changelog#2-1-345) also recorded that Claude "can again act on a go-ahead that you asked it to remember" without asking each time. The 2.1.348 release notes do not say whether that still holds.

## Example

The write-time error that Claude receives, as the [errors reference](https://code.claude.com/docs/en/errors#memory-index-is-over-its-read-limit) prints it:

```text
Error: this write left the memory index at MEMORY.md at 214 lines, over its 200-line read limit. The write succeeded, but everything past the limit is silently dropped each time the index is loaded — entries at the end are already invisible to readers. Rewrite it to under 140 lines now: keep one line per entry, move detail into topic files, and merge or drop stale entries.
```

A strict rule on line 214 of this index would not load at the next session start.

## Key Takeaways

- Before you save a rule, ask whether a miss is acceptable. If it is not, block the action with a [`PreToolUse` hook](https://code.claude.com/docs/en/memory) or a [`permissions.deny` rule](https://code.claude.com/docs/en/memory#deploy-organization-wide-claude-md).
- Check which instruction file your repository loads before you create a `CLAUDE.md`.
- Check the transcript for the over-limit error, since your terminal does not print it as a banner.

## Related

- [CLAUDE.md Convention](../../instructions/claude-md-convention.md) — scopes and structure of the file that holds standing rules
- [Hooks vs Prompts](../../instructions/hooks-vs-prompts.md) — choosing between enforcement and instruction
- [Size Limits on Instruction Files That Load on Demand](../../instructions/on-demand-instruction-file-size-limit.md) — the separate limits on nested `CLAUDE.md` and rules files
- [Claude Code /status Diagnostics for Broken and Ignored Config](status-config-diagnostics.md) — other problems `/status` reports
