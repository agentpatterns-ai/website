---
title: "Agent-Authored PR Integration: Collaboration Signals That Determine Merge Success"
description: "Reviewer engagement, not iteration count, best predicts whether an agent-authored PR merges. Follow-up rounds add cost, so budget per task."
term: "Agent-Authored PR Integration"
tags:
  - human-factors
  - agent-design
  - workflows
  - tool-agnostic
  - code-review
last_reviewed: 2026-06-13
maturity: established
---

# Agent-Authored PR Integration: Collaboration Signals That Determine Merge Success

> Reviewer engagement, not iteration count, is the strongest correlate of whether an agent-authored PR merges; force pushes correlate with lower merge odds.

Canonical web edition: https://agentpatterns.ai/code-review/agent-authored-pr-integration/ · CC BY 4.0

## The finding

[arXiv:2602.19441](https://arxiv.org/abs/2602.19441v1) — "When AI Teammates Meet Code Review: Collaboration Signals Shaping the Integration of Agent-Authored Pull Requests" (Nachuma & Zibran, MSR 2026) — analyzes 33,596 agent-authored PRs across 2,807 repositories with logistic regression. It covers 5 agents: Claude Code, OpenAI Codex, Devin, GitHub Copilot, and Cursor. The overall merge rate is 71.5% (95% CI: [0.710, 0.720]). Merge rates vary by agent from 43.0% (Copilot) to 82.6% (OpenAI Codex), with Devin at 53.8%.

The study uses repository-clustered standard errors and reports associations, not causal effects. The authors conclude that integration depends on code quality and also on alignment with review and coordination practices.

## Collaboration signals

Receiving at least one review is the strongest correlate of merging. The paper suggests that "reviewers selectively invest effort in changes perceived as viable." In its qualitative sample, 30 of 32 PRs coded as an actionable review loop were merged.

Force pushes during review are consistently associated with lower merge likelihood. Rewriting history mid-review can disrupt shared understanding and raise the reviewer's coordination cost.

Larger changes are less likely to merge, even after controlling for agent identity and reviewer engagement.

Iteration intensity has limited standalone value. Neither iteration intensity nor test additions are significantly associated with merging once reviewer engagement and coordination stability are in the model. The authors conclude that success depends less on activity volume than on alignment with review norms.

Among reviewed PRs, a longer time to first review is associated with merging. The authors say this likely reflects repository-level prioritization, not a direct benefit of delayed review.

## Failure modes

Qualitative analysis of 60 PRs (30 merged, 30 unmerged) identifies 6 failure categories among the unmerged PRs:

| Failure mode | Cases |
|---|---|
| Design disagreements | 10 |
| Incomplete solutions | 7 |
| Process or policy issues | 3 |
| Coordination breakdown (including force pushes) | 2 |
| Incorrect or failing CI | 2 |
| Other (scope, style, or stalled discussion) | 4 |

The remaining 2 unmerged PRs were coded as actionable review loops. Design disagreements are the largest failure category, and the paper describes them as misalignment with project principles.

## Actionable review loop

Specific feedback, a targeted response, and convergence toward what reviewers expect make up the dominant success pattern in the qualitative sample. To design for it:

- scope PRs so reviewers can form a complete opinion on a design in one pass
- make agent responses to review comments targeted and atomic (one commit per coherent change set, not a rebase)
- batch reviewer feedback into single review rounds rather than iterating comment by comment

## What follow-up rounds cost

Budget a delegated task through to merge or close, not only its first run. [Shakizada et al.](https://arxiv.org/abs/2612.28460v1) study GitHub Copilot cloud agent tasks in public repositories with more than 10 stars. A round is each later session that a developer starts on a task, typically with a review comment.

- 29.3% of tasks draw at least one round. In those tasks, rounds generate 57% of the output tokens (median share per task: 44%).
- 48% of rounds are followed by another corrective round, meaning a later failure report or request to modify existing code.
- Most of these tasks still converge. Tasks with a round end merged slightly more often than one-shot tasks (73% against 68%, unresolved tasks included). Only 7% of them end with a developer taking over.

Toolchain Operation rounds (9.6% of rounds) include requests to rebase, commit or re-run. Our inference, which the paper does not test, is to do these yourself when you can. Update the branch by merging the base, not rebasing, so you add no force push.

Inquiry asks, which seek information or advice instead of code, merge least: 57%, against 77% across all resolved PRs. They often return a change nobody asked for. [Agent surface selection](../workflows/agent-surface-selection.md) covers when to keep a task in chat.

These figures are observational and show no cause. A language model assigned the ask and round types (κ = 0.66 against human labels). The takeover rate is a lower bound, because work redone elsewhere leaves no trace. The 57% counts output tokens only, so it is not a share of your bill: input tokens are far larger (median 1.9M against 12.7k per task). The 77% is not comparable with the 43.0% Copilot rate above, which comes from another dataset and counts open PRs.

[Cost per accepted change](../factory-engineering/cost-per-accepted-change.md) keeps failed work in the total. The [issue-to-PR delegation pipeline](../workflows/issue-to-pr-delegation-pipeline.md) separates model charges from review and repair.

## Structural constraints as a design reference

GitHub Copilot's coding agent cannot force push by design. Branch restrictions and the absence of direct `git push` access [structurally enforce](https://docs.github.com/en/copilot/using-github-copilot/coding-agent/about-assigning-tasks-to-copilot) merge-friendly behavior. Teams building [custom agents](../tools/copilot/custom-agents-skills.md) can treat this as a reference: disabling force push during active review removes a behavior the study associates with lower merge odds.

[GitHub's best practices for Copilot tasks](https://docs.github.com/en/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks) converge on the same principles. Well-scoped tasks, pre-validated changes, and batched review comments reduce friction and align with these findings.

## When this backfires

Optimizing for reviewer engagement assumes reviewers are available and their expectations are sound. 5 conditions undermine the pattern:

- chronic reviewer scarcity: you cannot manufacture reviewer attention by producing more engagement. High-volume agents compete for the same reviewer bandwidth.
- design disagreement: the largest failure category (10 of 30 unmerged PRs) is design or architectural disagreement. The paper finds engagement effective only when agents take part in stable, goal-aligned review interactions.
- reviewer abandonment after queueing: the link between a longer wait and merging was measured only on reviewed PRs, so it is no reason to leave a PR queued. To keep changes small, see [agent-driven PR slicing](agent-driven-pr-slicing.md).
- CRA-only review: the pattern assumes human reviewers with discretionary merge authority. Repositories reviewed only by automated agents show much lower merge rates (45% against 68%).
- high comment volume as a correction signal: each extra reviewer comment decreases agentic-PR merge odds by 2.8% (against +2.7% for human PRs), read as required corrections rather than productive alignment ([arXiv:2601.18749](https://arxiv.org/abs/2601.18749v1)). Related work reports 1 to 10% ghosting after feedback ([arXiv:2601.00753](https://arxiv.org/abs/2601.00753v2)).

## Example

An agent opens a 200-line PR adding a new webhook handler. The reviewer comments: "This should use the existing `EventBus` abstraction rather than calling handlers directly." The agent replies in a single follow-up commit that reroutes through `EventBus` and updates the test fixture, with no rebase and no force push. The reviewer approves in the next pass. This is the actionable review loop: the feedback was specific, the response was targeted, and the PR converged in one round. Contrast a failed pattern: the agent reads the same feedback as a signal to rewrite the entire event handling layer, force pushes 600 lines, and the reviewer abandons the thread.

## Key Takeaways

- Reviewer engagement is the strongest predictor of merge success; integration depends on review and coordination practice, not only on code quality
- Force pushes during active review are associated with lower merge odds; treat avoiding them as a hard constraint in agent configuration
- Keep agent PRs small; larger changes are less likely to merge
- More iterations do not substitute for review alignment; optimize for reviewer expectations over iteration volume
- Budget delegation per task, not per first run; in Copilot cloud agent tasks with follow-ups, those rounds generate 57% of output tokens

## Related

- [PR Scope Creep as a Human Review Bottleneck](../patterns/anti-patterns/pr-scope-creep-review-bottleneck.md)
- [Agentic Code Review Architecture](agentic-code-review-architecture.md)
- [Signal Over Volume in AI Review](signal-over-volume-in-ai-review.md)
- [PR Description Style as a Lever for Agent PR Merge Rates](pr-description-style-lever.md)
- [Predicting Reviewable Code](predicting-reviewable-code.md)
- [Agent PR Volume vs. Value](agent-pr-volume-vs-value.md) — merge rate gaps and the productivity paradox of high-volume agent PRs
- [CRA-Only Review and the Merge Rate Gap](cra-merge-rate-gap.md) — empirical data on how reviewer composition (CRA-only vs. human) affects merge rates
- [Human-AI Review Synergy](human-ai-review-synergy.md) — complementary strengths of AI and human reviewers in code review collaboration
