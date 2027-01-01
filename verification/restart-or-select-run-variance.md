---
title: "Restart or Select: What a Harness Can Recover From Run-to-Run Variance"
term: "Restart Versus Selection"
description: "In one offline replay, restart schedules did not beat letting coding-agent runs finish. LLM judges picking among five finished runs recovered part of the gap."
tags:
  - testing-verification
  - evals
  - cost-performance
  - tool-agnostic
  - arxiv
aliases:
  - restart versus selection
  - schedule-based restarts for coding agents
  - selecting among agent runs without tests
last_reviewed: 2027-01-01
maturity: emerging
---

# Restart or Select: What a Harness Can Recover From Run-to-Run Variance

> In one replay study, restart schedules did not beat letting runs finish, while LLM judges selecting among finished runs recovered part of the gap.

Canonical web edition: https://agentpatterns.ai/verification/restart-or-select-run-variance/ · CC BY 4.0

A harness can answer run-to-run variance by restarting a run, or by running several and selecting one. A single-author preprint by Shabani compares the two on public leaderboard data with the agent's model held fixed ([arXiv:2612.47484v1](https://arxiv.org/abs/2612.47484v1)). Across two SWE-rebench sets (48 configurations) and Terminal-Bench 2.0 (67), with five runs per configuration and task, pass@5 exceeded [pass@1](pass-at-k-metrics.md) by 13 to 18 points. The data are observational, cover agents of early to mid 2026, and restarts are replayed offline.

## Restarts on a schedule

Restarted runs are drawn from the same five observed runs, which tends to understate restart gains. Budgets are one to three times the configuration's median run length, and an aborted run leaves no patch. The baseline retries a detectable crash and keeps the crashed patch as a fallback ([§4](https://arxiv.org/abs/2612.47484v1)).

No tested fixed cutoff or Luby schedule beat that baseline on any dataset. A run still going was a better bet than a new one. At a budget of three medians, continuing beat a fresh start at every tested cut point, by 0.4 to 24 points. On Terminal-Bench, cutting at the median, continuing succeeded 42.4% of the time against 33.5% (run-weighted, without crash retry; [§4, Table 3](https://arxiv.org/abs/2612.47484v1)).

A visible failure can be retried. On Terminal-Bench, one retry after a timeout raised success from 65.0% to 66.1% at 1.3 times the expected spend ([§4](https://arxiv.org/abs/2612.47484v1)). That analysis is post hoc ([Appendix A](https://arxiv.org/abs/2612.47484v1)).

## Selecting among finished runs

The harness submits one of five finished runs without running tests. Each selector is scored by its gain over a random pick, as a share of the pass@1 to pass@5 gap. Only SWE-rebench has patches, so Terminal-Bench is excluded ([§6](https://arxiv.org/abs/2612.47484v1)).

| Selector | Python | Multilingual |
|---|---|---|
| Largest patch | 14% [5, 22] | 11% [1, 20] |
| Claude Sonnet 5.5 judge | 49% [36, 61] | 39% [26, 52] |
| GPT-6.2 judge | 44% [30, 60] | 49% [37, 62] |
| Claude Opus 4.5 judge (released before the tasks) | 26% [13, 41] | 26% [14, 38] |

Share of the gap recovered, with 95% intervals over tasks ([Table 5](https://arxiv.org/abs/2612.47484v1)). Sonnet 5.5 and GPT-6.2 average two candidate orders, and Opus 4.5 saw one. Judges read the issue and distinct non-empty patches, on 240 flaky groups per dataset, reweighted by configuration. Heuristics and three learned selectors recovered at most 16% ([§6](https://arxiv.org/abs/2612.47484v1)).

Do not credit the 39 to 49% to judging skill alone. The newer judges are 2026 models and the tasks date to March through June 2026, so they may have seen the fixes. A post hoc probe used 59 judged tasks whose issue did not name the files that successful patches edit. Shown only the repository name and issue, Sonnet 5.5 named a correct file for 66%, GPT-6.2 for 63% and Opus 4.5 for 36%. The contamination checks are indirect. Opus 4.5 is also likely weaker, so the newer judges' advantage may come from exposure or from strength ([§6](https://arxiv.org/abs/2612.47484v1)).

## Why it works

A restart policy must cut a run before it knows the outcome. A finished run with a wrong patch looks like one with a right patch ([§4](https://arxiv.org/abs/2612.47484v1)). In flaky Python pairs, longer runs also succeeded more often. A selector reads finished patches.

## What this does not refute

This result covers blind, schedule-based restarts. Shabani says a learned monitor that predicts failure from the trajectory prefix can beat cold restarts ([§4](https://arxiv.org/abs/2612.47484v1)). Such a [predictor-based kill](../loop-engineering/early-termination-and-warm-restart.md) uses information these schedules lack. An offline replay also cannot represent a patch salvaged from an aborted run ([§10](https://arxiv.org/abs/2612.47484v1)).

## When this backfires

- Another agent is cheaper. In a post hoc cost view of 20 Python configurations with reported costs, for 16 of them one run of another configuration matched or beat five runs plus a judge at no higher cost ([§6](https://arxiv.org/abs/2612.47484v1)).
- Your setup differs. The paper cites an AI21 report of a judge recovering about 16% of the gap for one strong agent, with a different prompt and task window ([§6](https://arxiv.org/abs/2612.47484v1)).
- Candidate order sways the judge. After reversal, Sonnet 5.5 kept its pick in 52 to 55% of groups with more than one candidate, and GPT-6.2 in 69 to 75%. Sampling noise is mixed into these figures ([§6](https://arxiv.org/abs/2612.47484v1)).
- Attempts can break your rules. Apply [a compliance gate](compliance-gated-best-of-k-selection.md) first.

Test a judge on your own agent against the largest-patch rule ([§8](https://arxiv.org/abs/2612.47484v1)), using tasks newer than the judge ([§11](https://arxiv.org/abs/2612.47484v1)). Price it against a [budget-matched best-of-n baseline](budget-matched-best-of-n-baseline.md).

## Key Takeaways

- Do not add restart schedules on the strength of run-to-run variance. No tested cutoff or Luby schedule beat retrying crashes and letting runs finish.
- Retry what the harness can see. The measured gains were small: 1.1 points after a Terminal-Bench timeout.
- A 2026 judge picking among five SWE-rebench runs recovered 39 to 49% of the pass@1 to pass@5 gap, but may have seen the tasks. A judge older than the tasks recovered 26%.
- Cost the judge and the extra runs against one run of a different configuration before you build selection.
- The result says nothing against a trained failure predictor or a warm restart that salvages a killed run's patch.

## Related

- [Calibrated Early Termination and Warm Restart for Agent Runs](../loop-engineering/early-termination-and-warm-restart.md) — the predictor-based alternative to a restart schedule
- [Gate Best-of-k Selection on Compliance Before Score](compliance-gated-best-of-k-selection.md) — what to reject before a selector picks
- [Judge a Technique Against a Budget-Matched Best-of-n Baseline](budget-matched-best-of-n-baseline.md) — the baseline for any method that spends extra calls
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — how many runs a comparison of harness variants needs
