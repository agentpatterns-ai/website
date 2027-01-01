---
title: "Test a REVIEW.md Change on Past Pull Requests With /eval-builder"
description: "Claude Code's beta /eval-builder replays /code-review on past bug pull requests and reports recall and noise, so you can test a REVIEW.md rule before you merge it."
tags:
  - testing-verification
  - evals
  - code-review
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-16
maturity: emerging
status: current
---

# Test a REVIEW.md Change on Past Pull Requests With /eval-builder

> `/eval-builder` replays `/code-review` on past pull requests that introduced a bug, so you can compare recall and noise before and after a `REVIEW.md` rule.

Canonical web edition: https://agentpatterns.ai/verification/eval-builder-review-md-tuning/ · CC BY 4.0

Treat the scores as a beta signal from a small sample. `/eval-builder` "is in public beta", needs a subscription and telemetry, and scores the local `/code-review` command, not the managed Code Review service. The first test set holds "up to three" pull requests that introduced a bug, while the docs say to aim for "at least 20" ([Claude Code docs](https://code.claude.com/docs/en/eval-builder)).

## Requirements and limits

- A Claude subscription. API keys are not supported, so remove `ANTHROPIC_API_KEY`. The [feature availability page](https://code.claude.com/docs/en/feature-availability#features-that-require-a-claude-subscription) adds that such features are "not reachable with an Anthropic Console API key or from a third-party provider".
- Telemetry on. `DISABLE_TELEMETRY` and `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` turn the command off.
- Claude Code v2.1.346 or later. The [changelog](https://code.claude.com/docs/en/changelog#2-1-347) lists it under 2.1.347 (December 14, 2026) as "beta on paid Claude plans".
- A full Git clone with bug fixes or reverts in its history.
- For code review evals, a session model other than Claude Opus 5, such as Claude Opus 5.5. A HIPAA-enabled organization cannot use it on a subscription.

## What it replays and scores

`/code-review` "reviews each pull request in the set as it was when you merged it" ([Claude Code docs](https://code.claude.com/docs/en/eval-builder)), three times each at `high` effort by default. It reports two scores:

- Recall counts known bugs caught. A bug counts as caught when "more than half of its pull request's reviews give it a severity of important".
- Noise is the average comment count on a healthy pull request. Comments you label as real bugs are excluded.

The docs' first-run example reports "3 of 4 findings caught". With four findings, one catch moves recall by 25 percentage points. Building the set and running the eval both count toward your usage. Claude shows a cost limit before each run, and your total "can be higher than that limit".

## Build and grow the test set

Tell Claude where you record incidents, or use Git history alone. Check each pull request, then save the set to `.claude/code-review/eval/` and commit that folder. Grow the set to at least 20 bug pull requests plus as many healthy ones before you test a rule.

## Test a rule before you merge it

1. Disable auto-updates, and keep the same model and test set.
2. Run the eval twice before you change `REVIEW.md`, to see how much identical runs vary.
3. Add a rule to the root `REVIEW.md`.
4. Run the eval again. Claude shows whether scores changed by "more than chance" and recommends keeping the rule or not.
5. Merge `REVIEW.md` into your default branch.

At 20 bug pull requests, the eval keeps about a third as a final check and shows only total scores for it, so you can tell whether a rule works on bugs you did not write it for.

Step 5 matters because the local review follows the root `REVIEW.md` from your `origin` default branch as of your last fetch ([local review page](https://code.claude.com/docs/en/code-review-local#what-the-review-reads-and-edits)). The docs do not say how the eval applies an unmerged rule.

## Why it works

On this site's reading, every bug pull request in the set carries a bug that someone later fixed, so recall needs no judge to supply ground truth. Three reviews and the "more than half" rule turn one variable review into a vote. Healthy pull requests measure noise, so a rule that gains recall by flagging everything shows up as more comments there.

The statistical case is an analogy. Miller's paper from Anthropic argues that "evaluations are experiments" and lists resampling first among its variance-reduction strategies ([Miller, arXiv:2411.00640v1](https://arxiv.org/abs/2411.00640v1)). The paper does not discuss code review; mapping questions to pull requests is this site's reading. The docs name no test behind "more than chance".

## When this backfires

- Your repository is young, with too few bug fixes to reach 20.
- A managed service is your reviewer. The service "runs its own review, so its results can differ" ([Claude Code docs](https://code.claude.com/docs/en/eval-builder)).
- The rule targets a new kind of bug. The held-out third contains only bugs already in the set.
- The version or model changes between the before and after runs.
- Cost outweighs the information. Twenty bug and 20 healthy pull requests at three reviews each is 120 reviews per run, and the steps above call for three runs.

## Key Takeaways

- Check the conditions first: beta status, a subscription, telemetry on, and a score for the local command only.
- Aim for 20 bug pull requests and as many healthy ones before you compare scores. The first set has up to three.
- Run the eval twice before the rule, disable auto-updates, keep the model fixed, and read the held-out third.
- Merge `REVIEW.md` to the default branch to change reviews. The docs leave unstated how the eval treats an unmerged rule.

## Related

- [Claude Code Review](../tools/claude/code-review.md) — the managed service whose results can differ from the local command's scores
- [Claude Code /code-review: What It Reviews With No Target](../tools/claude/code-review-local-scope.md) — what the local command reviews by default
- [Incident-to-Eval Synthesis: Production Failures as Evals](incident-to-eval-synthesis.md) — turn production failures into regression evals
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — measure an agent's spread between its own runs, then size a comparison on it
- [Review-Comment-Derived Benchmarks for Code Review Agents](review-comment-derived-benchmarks.md) — build a code review benchmark from curated reviewer comments on merged pull requests
