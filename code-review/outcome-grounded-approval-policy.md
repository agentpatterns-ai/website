---
title: "Outcome-Grounded Approval Policy for High-Volume Pull Requests"
term: "Outcome-Grounded Approval Policy"
description: "Test which pull requests need a human against labeled incidents and reverts, backtest the classifier, and recheck it daily. One team reports it, self-measured."
tags:
  - code-review
  - tool-agnostic
  - human-factors
  - testing-verification
aliases:
  - outcome-based approval policy
  - incident-grounded review routing
last_reviewed: 2026-12-10
maturity: emerging
---

# Outcome-Grounded Approval Policy for High-Volume Pull Requests

> Test which pull requests need a human against labeled incidents and reverts, then recheck the policy against outcomes daily.

Canonical web edition: https://agentpatterns.ai/code-review/outcome-grounded-approval-policy/ · CC BY 4.0

An outcome-grounded approval policy tests its rules against what broke before, then rechecks them against new outcomes every day. Two conditions come first. You need a labeled history that ties incidents to the changes that caused them, because the team in the post tracked every incident that impacted users down to the changes that caused it ([Hegazy, claude.dev, 8 December 2026](https://claude.dev/blog/our-prs-doubled-every-45-days/)). And every figure below from the post comes from the team that built the tools.

## The load that forced the change

The post reports that "PRs for Claude Code and the Claude apps were doubling roughly every 45 days." Merged changes per week grew more than 12x in 23 weeks (1 June to 15 November 2026, across the web and desktop, mobile and CLI repos, with one week of incomplete data left out) ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)). Some teams "started stamping changes for each other" in Slack channels, and others "held the line on review" and carried weeks of backlog. Hegazy writes that, in his experience, "adding an AI reviewer alone is not enough. If a person still has to approve every change, people are still the limit."

The same team's October post covers the review stack, the always-human list and rounds-to-pass. See [layered code review with a human-approval budget](../workflows/layered-review-human-approval-budget.md). This page covers what the December post adds. For the general volume problem, see [agent PR volume vs. value](agent-pr-volume-vs-value.md).

## Build the eval from outcomes, not review comments

The team first tried review comments and dropped them. They "can be subjective" and "tend to not be consistent or exhaustive, so it is hard to build an eval on top of them." It switched to outcomes, which "usually have a single source of truth", and collected five inputs from 12 months of activity ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)):

- Incidents that impacted users, traced to the changes that caused them.
- Public issues that were trending or drew reactions from several users.
- Reverts, all of them.
- Fix-forwards, meaning changes that repaired regressions the team introduced.
- For the CLI, each canary release that failed to promote to stable, traced to the changes that blocked it.

The team then built Code Review and "optimized it on that data set". By the end of September it was "catching close to 80% of the real incidents in our eval." The reviewer was tuned on the data that scored it, and the post reports no held-out result for it, so read 80% as an in-sample figure ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)).

## A described-system classifier beat a decision tree

The first attempt was a decision tree over which files were risky, a general risk analysis, the change itself and its size. "The recall was fine. The problem was the precision: we were flagging too many safe changes as issues." What worked was simpler. The team wrote down what kind of product it ships, where the risks are and "where we feel the cost of fixing is high", and a classifier asked a model whether a change "needs additional human input or not." It tuned the classifiers on historic data with a held-out set, and ran the same classifier over the previous year's PRs to see what it would have done ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)).

That sorted changes into high risk, which still needs two humans, and lower risk, which goes in with one human when the signals are green. The post names billing, user data, security, login and credentials as areas where the scope of impact makes the risk inherent, says compliance paths "always need a person", and aims its push toward zero human approvals at everything else. By early November, 96% of changes went in with one human or fewer, and about a third with no human review, "where policy allows." Fig C of the post defines "one human or fewer" as a human author plus anyone who approved the final commit ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)).

This differs from [risk-score threshold calibration](risk-score-threshold-calibration.md), which moves the cutoff on a learned diff score. Here a model answers from a prose description of the system. The post says nothing about splitting PRs into smaller ones. It routes whole changes by policy. For slicing, see [agent-driven PR slicing](agent-driven-pr-slicing.md).

## The daily outer loop and the revert series

Each day the team looks at incidents, bugs, reverts, reliability and blocked canaries, runs its evals against baselines, and updates the classifiers. In its words, "A missed baseline means there is a problem to look at" ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)). Fig E reports merged reverts per 1,000 merged changes across the web and desktop, mobile and CLI repos, with fix-forwards not counted as reverts.

| Month, 2026 | Reverts per 1,000 merged changes | Changes merged |
|---|---|---|
| June | 4.9 | 13,362 |
| July | 3.6 | 13,098 |
| August | 2.5 | 30,527 |
| September | 1.6 | 58,235 |
| October | 1.6 | 100,788 |

The post says "the rate at which we revert changes went down by about two thirds, while we landed more than seven times as many changes." The table fits that: 4.9 to 1.6 is a 67% fall, and 100,788 is 7.5 times 13,362. Two details sit under the headline. The rate was flat between September and October, so the fall came by September. And rate times volume gives roughly 65 reverts in June and roughly 160 in October (the rates are rounded to one decimal), so the count rose while the rate fell.

## Per-team policies and re-approval

One policy and one set of classifiers across the web and desktop, mobile and CLI repos failed: "cross-cutting risk classification does not work", being "either too strict or too loose." Now a default policy covers most code, projects and teams override its risk classifications, and a central policy governs how policy and classifier changes land. Teams have built classifiers for risk, architecture, decisions and break glass, which relaxes some rules during incident response ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)). Claude Approvals can detect whether "the intent or the shape of the PR has changed enough" to require re-approval, instead of asking after every push. A reviewer can approve with comments and trust the PR to land if later changes "stay within your comments and do not add risk or scope."

## Example

The Claude Code CLI startup path is the post's example of revisiting the design of the system. A crash on startup, before auto-update runs, costs more to recover from than a later bug, and loading most components on that path made unrelated code risky too. The post says the solution is to "tie it down to the smallest set of pieces that are required to start the application, and handle exceptions normally after that", and that the team "embarked on some of these design changes, and that allowed us to isolate the risk into significantly smaller components" ([Hegazy](https://claude.dev/blog/our-prs-doubled-every-45-days/)). Where the team could not decide to allow a change, "it got us to look at the design of the system."

## What transfers and what depends on the setup

The post does not say which pieces other teams can copy. Read each row as what the team's own version rested on, then check whether you have it.

| Piece | What the post used |
|---|---|
| Outcome-labeled eval and classifier | 12 months of incidents, reverts and fix-forwards, plus a held-out set to backtest |
| Daily outer loop and per-team policy files | Baselines that flag a miss, and a central policy that governs policy changes |
| Canary signal | A canary release, which the post uses for the CLI |
| Tooling | Claude Ship bundles [Code Review](../tools/claude/code-review.md), PR Steward and Claude Approvals for Team and Enterprise plans. Code Review is generally available and the other two are in public beta ([Claude Ship docs](https://code.claude.com/docs/en/claude-ship)) |

Trust is a rollout cost too. After zero-human approvals were enabled, people still requested reviews and blocked "their own changes until someone had reviewed them." The post's lesson is that "the tools to enable the policy were only part of the puzzle."

## Why it works

Human approval is the scarce input, and the team's stated target was to "minimize human review time without raising the incident rate." Outcome records usually have one source of truth, where review comments are subjective. A backtest on historic data gives, in the post's words, "a good indicator of what it would do" before the classifier is enabled in production. The daily loop runs the evals against baselines, and "A missed baseline means there is a problem to look at." The post gives no controlled comparison, so this is the team's account of its mechanism and not an experiment.

## When this backfires

- The figures are self-measured. The team optimized Code Review on the data set that scores it, and the team that built the tools reports the results.
- You have no labeled outcome history. The method as described starts from 12 months of traced incidents, so a team without that record cannot backtest a classifier or set a baseline.
- Recovery is slow or costly. The post prices risk by "where we feel the cost of fixing is high", and its own startup example shows what that cost looks like.
- Approval records can hide who decided. The post counts a human author plus anyone who approved the final commit, and it does not describe how it checks who made each decision. A twelve-week report from one fintech startup found that 71 of 263 non-bot merges into main from 3 October (27%) "rested only on an approval that a coding agent had submitted through the technical lead's GitHub account", and "the records cannot show who decided any of them" ([Manji, arXiv:2610.28683v1](https://arxiv.org/abs/2610.28683v1)). That is one startup, and the post does not say its own accounts work this way.
- The policy is not enforced. Claude Approvals "blocks a merge only where you make it a required check in GitHub", and under auto-merge or a merge queue with a policy that needs no person's approval, "a change can merge without anyone acting" ([Claude Ship docs](https://code.claude.com/docs/en/claude-ship)).
- Volume is low. The post names no volume below which the apparatus stops paying, and its lowest month in Fig E, July, still merged 13,098 changes.
- Authors are outside the team. The data covers the team's own web and desktop, mobile and CLI repos. For agent-only review in open source, see [CRA-only review and the merge rate gap](cra-merge-rate-gap.md).

## Key Takeaways

- Count the past incidents you can trace to a causing change before you design a classifier. That count sets whether you can build the eval at all.
- Score the classifier on PRs it never saw. The 80% figure comes from the set the reviewer was tuned on.
- Track the revert count next to the revert rate. In Fig E the rate fell 67% while the implied count rose.
- Make the approval policy a required check, or it reports and blocks nothing.
- Record who decided each approval as well as which account approved.

## Related

- [Layered Code Review with a Human-Approval Budget](../workflows/layered-review-human-approval-budget.md) — the same team's October post: the six layers of checks with rollback under them, the always-human list and rounds-to-pass
- [Tiered Code Review: AI-First with Human Escalation](tiered-code-review.md) — static path-criticality routing, the alternative when no outcome history exists
- [Risk-Score Threshold Calibration for Auto-Approval](risk-score-threshold-calibration.md) — a learned score with a tunable cutoff instead of a described-system classifier
- [Incident-to-Eval Synthesis: Production Failures as Evals](../verification/incident-to-eval-synthesis.md) — turning incidents into regression evals
- [Agent Approval Authority in Code Review](agent-approval-authority.md) — what an AI approval may clear once enabled
- [Gate Merges with a Path-Scoped Claude Approvals Policy](claude-approvals-path-policy.md) — making a required check ask for a non-author on chosen paths
