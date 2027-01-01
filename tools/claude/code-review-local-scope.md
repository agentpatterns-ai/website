---
title: "Claude Code /code-review: What It Reviews With No Target"
description: "With no target, /code-review compares against origin's default branch; stacks found by v2.1.347 or later and Opus 5 at medium or high effort use another base."
tags:
  - claude
  - code-review
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-22
status: current
---

# Claude Code /code-review: What It Reviews With No Target

> With no target, `/code-review` reviews against `origin`'s default branch, except on stacks that v2.1.347 or later detects and some Opus 5 runs.

Canonical web edition: https://agentpatterns.ai/tools/claude/code-review-local-scope/ · CC BY 4.0

The [Review locally with /code-review](https://code.claude.com/docs/en/code-review-local) page, read on December 22, 2026, states the default this way: "With no target, `/code-review` reviews your branch's commits ahead of your `origin` remote's default branch, plus your uncommitted changes to tracked files."

Two cases change which commits it reviews, so pass a target when the scope matters.

## When the base changes

The [local-review page](https://code.claude.com/docs/en/code-review-local#choose-what-to-review) lists both cases:

| Case | What the review compares against | Holds when |
|---|---|---|
| Branch stacked with Graphite or git-town | The parent branch | Claude Code v2.1.347 or later detects the stack |
| Any other case | Your branch's upstream, so it "skips commits you already pushed there" | The model is Claude Opus 5 at `medium` or `high` effort |

To review the whole branch in the second case, the page says to pass a target such as `main...my-feature`.

For a stack, Claude Code 2.1.352 (December 17, 2026) "Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch" ([changelog, 2.1.352](https://code.claude.com/docs/en/changelog#2-1-352)). The same entry says that with `--comment`, "each finding goes to its own branch's pull request". The local-review page did not list `--stack` on December 22, 2026. On 2.1.347 to 2.1.351, the [2.1.347 changelog entry](https://code.claude.com/docs/en/changelog#2-1-347) gives `/code-review origin/main...HEAD plus uncommitted changes`.

`/code-review ultra`, the cloud review, has its own scope: "your current branch against the repository's default branch, plus uncommitted and staged changes in the working tree". Passing a branch name, such as `/code-review ultra develop`, compares against that base instead.

## What a default run hides

The base decides which commits Claude reviews, and the report can still leave findings out. The [local-review page](https://code.claude.com/docs/en/code-review-local#show-nits-and-pre-existing-bugs) says: "Below `max` effort on Fable models and Claude Opus 5.5 or later, `/code-review` hides pre-existing bugs and minor issues called nits by default."

- The page says this default applies in the terminal, from v2.1.347 with `claude -p` and the Agent SDK, and from v2.1.348 in the VS Code extension, the desktop app and cloud sessions.
- To include those findings, run `/code-review --include-nits --include-pre-existing`. You can pass one flag or both, on v2.1.339 or later.
- A nit or pre-existing bug still appears if Claude marks it as a security problem or a `REVIEW.md` violation.

The changelog gives later releases for two of these surfaces. It records the change in 2.1.348 for "the terminal and cloud" and in 2.1.352 for "`claude -p` and VS Code" ([2.1.348](https://code.claude.com/docs/en/changelog#2-1-348), [2.1.352](https://code.claude.com/docs/en/changelog#2-1-352)). If you need the minor findings, pass both flags rather than rely on a default.

## What 2.1.329 changed

Claude Code 2.1.329 (November 19, 2026) changed the no-target default and two pull request behaviors ([changelog, 2.1.329](https://code.claude.com/docs/en/changelog#2-1-329)). The default-scope row records that release, before the 2.1.347 stack change:

| Change | Verbatim entry | Holds when |
|---|---|---|
| Default scope | "Changed `/code-review` with no target on most models to review the whole branch against the default branch, and fixed it losing the diff on multi-commit branches" | No target is typed, and the model is one of "most models" (the entry does not list them) |
| PR failure | "Changed `/code-review <pr number> --fix`, and `/code-review` given a pull request URL, to stop without reviewing when `gh pr diff` is refused or fails" | The target is a PR number with `--fix`, or a PR URL |
| PR number | "Fixed `/code-review <pr number>` sometimes reviewing the checked-out branch instead of the pull request without saying so: it now reads the pull request with `gh pr diff`, or says when it can't" | The target is a PR number |

## Choosing a target

Without `ultra`, text typed after the effort level and flags reaches Claude "as the review target" ([local-review page](https://code.claude.com/docs/en/code-review-local)). The page lists these forms:

| To review | Type |
|---|---|
| Your current branch and uncommitted changes | `/code-review` |
| Your last 15 commits | `/code-review HEAD~15..HEAD` |
| One branch against another | `/code-review main...my-feature` |
| A single commit | `/code-review abc1234^..abc1234` |
| A pull request by number | `/code-review 1234` |
| A file or directory path | `/code-review src/auth` |

Pass a range or a branch pair when you want a fixed base, whatever the default does on your version. Pass a PR number or URL to review a pull request that is not checked out.

## When this backfires

- The base differs from the one you assumed. A default-branch comparison includes every commit ahead of it, including ones you reviewed earlier. Use a range such as `HEAD~15..HEAD` to review only recent work.
- Pushed commits go unreviewed. On Claude Opus 5 at `medium` or `high` effort, outside a detected stack, the review starts from your branch's upstream.
- Lower branches of a stack go unreviewed. When Claude Code v2.1.347 or later detects a Graphite or git-town stack, the review starts from the parent branch. From 2.1.352, `--stack` reviews those branches too.
- A PR review stops. With `--fix` or a PR URL, a refused or failed `gh pr diff` ends the run with no review. A run that stopped is not a clean review, as [Failed Reviewer Is Not a Clean Pass](../../patterns/multi-agent/failed-reviewer-not-clean-pass.md) describes for fan-out reviewers.

## Key Takeaways

- The no-target default is your commits ahead of `origin`'s default branch, plus uncommitted changes to tracked files. Two cases below change the commits.
- A Graphite or git-town stack that v2.1.347 or later detects moves the base to the parent branch. Otherwise, Opus 5 at `medium` or `high` effort moves it to the upstream.
- From 2.1.352, `/code-review --stack` reviews a branch and those it is stacked on in one run.
- Below `max` effort on Fable models and Opus 5.5 or later, pass `--include-nits --include-pre-existing` to see hidden findings.
- A PR URL, or a PR number with `--fix`, stops without a review when `gh pr diff` is refused or fails. Treat a stopped run as not reviewed.
- Range and branch-pair targets such as `HEAD~15..HEAD` and `main...my-feature` fix the base.

## Related

- [Claude Code Review](code-review.md) — the managed GitHub service, a separate feature from the local command
- [Tunable Effort Levels for Code Review Agents](../../code-review/tunable-review-effort.md) — the effort levels a review runs at
- [Review-Then-Implement Loop for AI Agent Development](../../code-review/review-then-implement-loop.md) — what `/code-review --fix` applies after the review
- [Diff-Based Review Over Output Review](../../code-review/diff-based-review.md) — review what changed, not the full output
- [Failed Reviewer Is Not a Clean Pass](../../patterns/multi-agent/failed-reviewer-not-clean-pass.md) — record a reviewer that did not run as not run
