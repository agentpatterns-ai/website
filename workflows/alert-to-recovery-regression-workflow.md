---
title: "Alert-to-Recovery Workflow for Performance Regressions"
term: "Alert-to-Recovery Workflow"
description: "A task record with four states carries a performance regression from alert to measured recovery, and a merged PR does not close it. It needs queryable telemetry and review capacity."
tags:
  - workflows
  - agent-design
  - tool-agnostic
aliases:
  - Regression Workflow
  - recovery-verified regression task
last_reviewed: 2026-12-10
maturity: emerging
---

# Alert-to-Recovery Workflow for Performance Regressions

> A performance alert opens a task that agents and engineers move through four states, and a recovery check closes it.

Canonical web edition: https://agentpatterns.ai/workflows/alert-to-recovery-regression-workflow/ · CC BY 4.0

An alert-to-recovery workflow turns each performance alert into a task record with explicit states: needs investigation, root caused, fix proposed, resolved. An agent investigates and drafts the fix, an engineer reviews and deploys it, and a later agent compares the metric with its earlier baseline before the task closes. OpenAI describes this shape as the Regression Workflow inside its Performance Factory ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)). The post is a vendor account of its own system, with no merged-fix count, recovery count or cost.

## When this applies

- Alerts are specific and mostly real. At Mozilla, at least 12.5% of 3,912 alert summaries were false alerts, 31.2% stayed unresolved, and 6.8% contained manually created alerts that indicate regressions the automated system missed ([Besbes et al., 2026](https://arxiv.org/abs/2606.18377v1)). That system flags regressions with a t-test across daily code changes in CI, not production service alerts, but a noisy alert still opens a task on noise.
- The agent can query the telemetry, and the telemetry still exists when the recovery check runs. OpenAI says this about backtesting past incidents: "Metrics and traces expire" ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)). Applying the limit to a late recovery check is this site's inference.
- Deployments and flag changes carry timestamps, and some traffic stays unexposed to each change, which the reviewer's counterfactual test needs.
- Regressions arrive often enough to repay the platform. OpenAI tracked more than 1,700 investigations in just over three months. A team with a few regressions a month gets most of the value from an alert-triggered investigation posted to a ticket that a person owns, with a recovery reminder. That threshold is this site's judgment.
- Reviewers have time. The post names review as today's constraint: "the bottleneck may be waiting for an engineer to review and merge the fix" ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)).

## The stopped-at-reply problem

OpenAI's earlier automated investigations started a Codex session from an alert and posted findings in the Slack thread, but "the automation ended with that reply". An engineer still had to pick up the diagnosis, develop a fix and check it after deployment ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)). [Auto-triage](auto-triage-workflow.md) ends earlier than recovery, at a fix PR or an owner tag.

## Implementation layers

```mermaid
flowchart TD
    A[Needs investigation] --> B[Root caused]
    B -->|Reviewer disproves diagnosis| A
    B -->|Diagnosis survives review| C[Fix proposed]
    C -->|Engineer merges and deploys| D{Recovery check}
    D -->|Back to baseline| E[Resolved]
    D -->|Partial recovery| F[Resolve, open task for remainder]
    D -->|No improvement| A
```

### Layer 1: Task record and dispatch

The task "records its status and key findings outside of any one agent's context so that other agents or engineers can pick up the work" ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)). Anthropic names the same constraint for long coding tasks: agents "must work in discrete sessions, and each new session begins with no memory of what came before" ([Anthropic, 2025](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). The post describes four parts.

- A task service where engineers define workflows as configuration and Markdown prompts. The configuration lists the states, the allowed transitions and which steps need an engineer.
- A dispatch loop that periodically finds ready tasks and starts a Codex turn with the instructions for the task's current state.
- A cloud execution API with repository and observability access, run under a service identity so permissions can be scoped.
- Event subscriptions that wake a waiting task on a review comment, a failed CI check or a completed deployment.

See [event-driven agent routing](../patterns/agent-design/event-driven-agent-routing.md) and [PR-subscribed agent ownership](../patterns/agent-design/pr-subscribed-agent-ownership.md).

### Layer 2: Investigation, fix and adversarial review

"An alert fires when a metric crosses a threshold, but the regression may have started hours earlier", so the agent first finds when the metric began to move. It then compares groups of requests to see whether similar requests got slower or the mix shifted toward slow ones, and only then checks deployments and flag changes and reads code ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)).

Early agents "sometimes stopped at the first plausible explanation they found, and some of those diagnoses turned out to be wrong". A separate Codex session now tries to disprove the diagnosis, testing counterfactuals such as whether unexposed requests stayed healthy ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)).

- OpenAI "graded 70% as accurate, with 30% needing further refinement or not fully establishing causality" across 100 root cause suggestions. The authors graded their own system, gave no sampling method and did not say whether the 100 came before or after adversarial review. The figure does not show that the review works.
- On ORCA-bench, the best of five frontier agents reaches 25.3% RCA accuracy on Medium tasks and 10.0% on Hard. Those tasks start from user-facing reports in a curated six-day testbed, so the numbers are not comparable with OpenAI's ([Gong et al., 2026](https://arxiv.org/abs/2607.28545v3)).
- Across 1,675 OpenRCA runs, hallucinated data interpretation and incomplete exploration "persist across all models regardless of capability tier" ([Kim et al., 2026](https://arxiv.org/abs/2602.09937v2)); see [observability legible to agents](../observability/observability-legible-to-agents.md).

Fixes are the weaker step. "Getting fixes right has been harder than finding the cause", and agent changes can be "more complicated than necessary or introduce new issues", so each fix also gets an adversarial review. An engineer decides on the merge. Some fixes need an engineer who knows the service to weigh a trade-off, since "adding a cache might improve performance but introduce stale data" ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)). On SWE-fficiency, agents reached on average less than 0.23 times the expert speedup across 498 optimization tasks ([Ma et al., 2025](https://arxiv.org/abs/2511.06090v3)).

### Layer 3: Recovery check

After an engineer deploys the fix, the workflow wakes an agent to check whether performance has returned to its earlier baseline ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)).

| Outcome | What the agent does |
|---|---|
| Back to baseline | Marks the task resolved |
| Partial recovery | Resolves the original regression and opens a new task for the remaining slowdown, "which may have a different cause" |
| No improvement | Records what happened and sends the regression back for investigation |

The post gives no observation window, no threshold, no traffic-mix correction and no bound on returns to investigation. These four additions are this site's recommendations, not OpenAI's.

- Fix the window and threshold when the task reaches fix proposed, before post-deploy data exists, so the agent cannot fit them to the result.
- Compare against traffic the fix did not touch. Metric regressions come from "changes in user population" and telemetry loss as well as product changes ([Pool et al., 2020](https://arxiv.org/abs/2006.12793v1)). A baseline read can reflect load, not the fix. That inference about recovery checks is this page's, not Lumos's.
- Add a fourth outcome, cannot tell, that keeps the task open and widens the window. [Per-change deploy monitors](../verification/per-change-deploy-monitors.md) explain why attribution is weaker than detection.
- Cap the returns to investigation, then hand the task to an engineer.

### Layer 4: Testing the agents

Investigation skills are backtested against past incidents. Each case starts "with a fresh Codex investigator and the original signal, stripped of details that might give away the answer". The agent "cannot use saved memories (notes from earlier investigations), read the incident writeup, or see results from previous runs". Timing and blame are scored separately. "An agent can get the timing right and still blame the wrong deployment." A separate grader scores handoff summaries on saved task snapshots. A daily agent reads recent run logs for tool failures and access errors, and creates a task when the same error blocks several investigations ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)). See [incident-to-eval synthesis](../verification/incident-to-eval-synthesis.md).

## Triggers and constraints

An alert opens the task, events wake it, and engineers hold the merge and deploy steps. The post lists four items as work in progress, so do not treat them as shipped: synthetic performance tests before review, comparing proposed fixes with merged ones, shipping low-risk fixes with no human, and detecting slowdowns when no alert fires.

## Multi-tool coverage

The workflow is tool-agnostic. OpenAI runs Codex turns, but the task record, dispatch loop and subscriptions need nothing Codex-specific.

## Why it works

A session starts without memory, while some work has to wait for a person or a deployment. A task record lets any later session or engineer resume, and subscriptions mean an agent does not have to keep running during the wait. Requiring a recovery check before the resolved state means a merged PR does not end the work, and the partial-recovery case gets a new task instead of a closed ticket with the slowdown still live. The separate reviewer does not inherit the investigator's commitment to the first plausible cause. The support is OpenAI's anecdote and coding-benchmark evidence on separate critics ([Zhang et al., 2026](https://arxiv.org/abs/2610.34577v1)), not a controlled root-cause ablation. See [separate critic over self-recheck](../verification/separate-critic-over-self-recheck.md).

## When this backfires

- Alert volume is low, and a ticket with a recovery reminder gets most of the value.
- Alerts are noisy, telemetry expires before the recovery check, or releases ship many changes at once with no flags and no unexposed group. The counterfactual tests cannot run, and the loop opens tasks on noise.
- Traffic shifts by hour or season. A before-and-after comparison can mark a regression recovered because load fell, or send a good fix back because load rose.
- Review capacity is saturated. OpenAI says "the bottleneck may be waiting for an engineer to review and merge the fix" and states no merged-fix count.
- The fix needs an architectural trade-off. The diagnosis helps, but the agent's patch may not.

## Example

An agent traced failing ChatGPT conversations to errors in image downloads and marked the cause as found. The reviewer session noticed that the internal service responsible for locating files had already recovered while image requests were still failing. The diagnosis did not explain the continuing failures, so the reviewer reopened the investigation ([OpenAI, 2026](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast)).

## Key Takeaways

- Check alert quality, telemetry retention, change attribution, volume and review capacity first.
- Keep state in a task record outside any session and wake it on events.
- Do not close a regression at merge. Set the recovery window, threshold and baseline correction up front, and add a cannot-tell outcome and a cap on returns.
- Treat 70% as the vendor's self-graded number. The fix step is the weak one.
- Backtest investigators on past incidents with the answer hidden.

## Related

- [Auto-Triage Workflow: Bug-Monitoring Agent that Connects Related Reports and Opens Fix PRs](auto-triage-workflow.md) — the alert-to-fix-PR chain that ends at the PR or an owner tag
- [Self-Healing Production Agent](../patterns/agent-design/self-healing-production-agent.md) — post-deploy regression detection and autofix PR
- [Per-Change Deploy Monitors](../verification/per-change-deploy-monitors.md) — per-PR deploy verdicts and why attribution is weaker than detection
- [PR-Subscribed Agent Ownership](../patterns/agent-design/pr-subscribed-agent-ownership.md) — event wake on review comments and CI failures
- [Incident Log Investigation Skill: Parallel Queries](incident-log-investigation-skill.md) — the telemetry side of the investigation stage
