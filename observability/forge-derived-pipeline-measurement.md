---
title: "Issue-to-Merge Agent Pipeline Cost and Autonomy (Forge-Derived Pipeline Measurement)"
term: "Forge-Derived Pipeline Measurement"
description: "Measure cost, autonomy, and escalation in an autonomous issue-to-merge agent pipeline from forge and API billing records without population or squash traps."
tags:
  - observability
  - cost-performance
  - workflows
  - tool-agnostic
  - arxiv
aliases:
  - observer-side pipeline instrumentation
  - measuring an autonomous issue-to-merge pipeline
last_reviewed: 2026-12-03
maturity: emerging
---

# Issue-to-Merge Agent Pipeline Cost and Autonomy (Forge-Derived Pipeline Measurement)

> Measure an autonomous issue-to-merge pipeline from forge and billing records; in one single-repository deployment, instrumentation that relied on agents or operators failed.

Canonical web edition: https://agentpatterns.ai/observability/forge-derived-pipeline-measurement/ · CC BY 4.0

Forge-derived pipeline measurement computes cost and autonomy for an issue-to-merge agent pipeline from records the forge and API biller keep themselves: request authorship and state, label history, commit authorship, and billed cost per key per day. Evidence comes from one deployment: one repository, one team, largely one human author, one application domain, one model vendor, and one CI platform. It covers 151 daily aggregates, and two of the authors built the pipeline they measure ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). The authors name measurement lessons and cost structure as the transferable part, "not the absolute figures or the exact ratios".

## Deployment setup and regimes

A person applies one label, `dev-ready`, to an issue in a Spring Boot application with real users. Triage, implementation, parallel review and test jobs, and repair loops then run without further intervention up to a merge-ready request, which a person merges. A repair loop allows at most two consecutive agent commits, then a `dev-stuck` label hands the request to a person ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). Roughly three of the five months carried autonomous production. The paper reports per regime (R1 one monolithic key, R2 per-agent keys, R3 autonomous and instrumented, R4 review and documentation only), because the window is not homogeneous and "no figure should be averaged across it."

## Five measurement rules

### Declare each billing key's request population

A key's population is whatever its CI rule fires on. Review and documentation-sync jobs ran on every non-draft request targeting the mainline branch, human or agent, while implementation and repair jobs saw agent-authored requests only. The review key's cost therefore spans 91 agent requests and 99 human ones ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)).

Uncorrected, review plus review-finding repair comes to 1.935 times implementation. Corrected for population, it costs "between 0.9352 and 1.601 times implementation". That range spans 1.0, so "this deployment cannot settle which of the two is larger". The same correction moves cost per merged agent request from $12.30 to $7.54 in R2, and from $13.13 to $9.18 in R3 ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)).

Implementation is 31.0% of the $569.65 attributable to agent-authored requests. The authors conclude that a cost model pricing generation alone understates the running cost by roughly a factor of three ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)).

### Count autonomy as human commits before merge

The paper measures autonomy as "whether a person had to commit on a branch before it could merge" and prefers this to the merge rate (89.0%). Of 81 merged bot-authored requests, 55 (67.9%) needed no human commit on the branch ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). Counting a human-authored merge commit as intervention moves the intervention share from 32.1% to 33.3%. Any human commit counts, including a rename, a lint fix, or a conflict resolution. The authors therefore treat 32.1% as an upper bound on how often the agent needed rescuing, and 67.9% as a lower bound on autonomy. The count is per request, so if agent requests are systematically smaller than human ones, the share overstates the work carried autonomously.

### Capture commit lists before squash erases them

Squashing was enabled for most of the window, so each branch became a single agent-authored commit. One request appears as a single agent commit while its recorded history holds eleven, nine of them a person's. The paper concludes: "A squashed repository thus reports perfect autonomy as an artifact." The authors recovered the histories from the merge-request commit lists the forge retains after a branch is gone ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). They advise capturing those lists at merge time, or disabling squashing on agent branches. [Agent commit attribution](../workflows/agent-commit-attribution.md) describes the same loss for commit metadata on `main`.

### Count escalation labels by occurrence

A label query at one point in time undercounts escalation: 26 requests were ever labeled stuck, but only 18 still carried the label when last observed. Counted from timestamped label events, escalation tracks intervention. Of 25 escalated requests that merged, 19 (76.0%) needed a human commit, against 7 of 56 (12.5%) that were never escalated ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). In 12 of those 19, the human commit came after the label, so the authors claim "a strong association throughout" and a causal reading only where the ordering establishes one.

### Keep a missing value distinct from a zero

Four absence-as-zero errors reached the authors' analysis code, among them a blank list price read as $0.00 and an absent denominator read as a 0% merge rate. None was caught by review, and only a test asserting the absence case caught any ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). One of the authors' defenses is to "assert each assumption as a test over real data rather than as a sentence in a comment."

## Read every closed request before trusting the merge rate

Ten bot requests closed without merging, and the authors read every one: "not one was closed because the agent's implementation was wrong." Six implemented work already delivered, three were dispatched before their prerequisites existed, and one closed after the repair loop gave up ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). A dispatch check for already-delivered work and revalidated dependencies would have prevented 9 of the 10. For the dependency half, [work dispatch and change integration](../factory-engineering/work-dispatch-and-change-integration.md) proposes integration as the event that releases dependent work.

## Why forge and billing records work

The authors call the pattern structural: "what the forge and the biller record is not contingent on anyone's cooperation, and everything that was contingent produced nothing in five months" ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). The structured event stream was specified and never implemented, so orchestration decisions, review rounds, and escalation categories are empty on every recorded day. The defect-linkage commit convention was never used, so the paper publishes only a lower bound of 7.4% (6 confirmed defects across all 81 merged requests), never a rate. Per-invocation cost capture diverged from billed cost by an unstable factor, so the paper never uses it as cost.

Observer-side records decay too. Automated collection "was silently switched off after 21 days and unnoticed for weeks, because nothing watched the watcher." The paper's advice is to treat forge state as perishable and commit the extract ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)).

## When measurement backfires

- Diagnosis needs producer-side data. Forge records give each request's author, state, labels, and commits, and billing gives cost per key per day. Orchestration decisions and review rounds needed the event stream, which was never built. One end of each corrected cost range comes from the per-invocation wrapper, which covered only 41 days and left $166.05 of review cost in that span attributed to neither party ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). For the why, pair forge records with trace data such as [agent observability with OpenTelemetry](agent-observability-otel.md).
- Small or confounded regimes. Intervention fell from 51.9% in R1 (27 merged) to 21.3% in R3 (47 merged), but the authors make no significance claim. Several of R1's human commits were pipeline construction rather than rescue ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)).
- Generalizing the rates. Peralta et al. manually inspected 364 merged, human-reviewed agentic pull requests from repositories with at least 500 stars, balanced across agents and repositories. They observed human involvement in 56 (15.4%), counted as feedback loops or reviewer-applied commits ([Peralta et al., arXiv:2605.22534v1](https://arxiv.org/abs/2605.22534v1)). Peralta's measure differs from the 32.1% above. A Peralta feedback loop is reviewer feedback followed by agent-only revisions, so it needs no human commit. Reviewer-applied commits alone were 7.7% ([Peralta et al., arXiv:2605.22534v1](https://arxiv.org/abs/2605.22534v1)).

## Example

Table II of the paper lists billed cost by role with the population each key can bill against ([Chumchal et al., arXiv:2612.01448v1](https://arxiv.org/abs/2612.01448v1)). Five of its eleven rows:

| Role | Billed | Population the key bills against |
|---|---|---|
| Reviewer | $327.86 | all non-draft requests targeting the mainline |
| Documentation sync | $274.44 | all non-draft requests targeting the mainline |
| Implementation | $176.33 | agent-authored requests only |
| Review-finding repair | $13.42 | agent-authored requests only |
| Orchestration | $3.33 | pipeline schedule, no request |

Dividing reviewer plus review-finding repair ($341.28) by implementation ($176.33) gives the uncorrected 1.935. The reviewer key also covers 99 human-authored requests, so the paper splits its cost with two estimators and reports the corrected 0.9352 to 1.601 as a range. As the table caption states, "A ratio across two populations is not a ratio."

## Key Takeaways

- Write down, per billing key, which requests its CI rule can bill against before dividing one key's cost by another's.
- Report autonomy as the share of merged agent requests with no human commit on the branch, and report the merge rate as a separate figure.
- Capture merge-request commit lists at merge time, and commit an extract of forge state such as label events, since squash merges and deleted issues remove the evidence.
- Watch the collector itself: in this deployment it stopped after 21 days and nobody noticed for weeks.
- Transfer the measurement rules and the cost structure: generation was the minority of the bill, and review and documentation were of the same order as implementation. The dollar figures and exact ratios belong to one codebase, one agent configuration, and one price list.

## Related

- [Total Cost Accounting per Accepted Software Factory Change](../factory-engineering/cost-per-accepted-change.md) — full-cost ledger including failed attempts and human repair
- [Outcome-Attributed Coding Agent Spend Tracking](outcome-attributed-coding-agent-spend.md) — trace-based spend attribution to pull requests
- [Intervention Rate as a Diagnostic North Star, Not a Target](../human/intervention-rate-diagnostic-north-star.md) — reading human corrections as a segmented diagnostic
- [Post-Merge Fix Signals for Agent Merges](../verification/post-merge-fix-signals-agent-merges.md) — post-merge defect signals for agent-authored changes
- [Agent Commit Attribution: Signed Commits and Agent Identity](../workflows/agent-commit-attribution.md) — telling agent commits apart, and what squash merge erases
