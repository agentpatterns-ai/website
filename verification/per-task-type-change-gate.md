---
title: "Test Every Task Type When You Judge an Agent Change"
term: "Per-Task-Type Change Gate"
description: "At a 2-point threshold, one run before and after misjudged most no-effect agent changes on τ-bench retail; totals missed planted one-type drops."
tags:
  - testing-verification
  - evals
  - tool-agnostic
  - arxiv
aliases:
  - per-type regression gate
  - repeated-run change testing
  - sequential per-task-type gate
last_reviewed: 2026-12-31
maturity: emerging
---

# Test Every Task Type When You Judge an Agent Change

> One run before and one after can misjudge a small agent change, so test every task type over repeated runs.

Canonical web edition: https://agentpatterns.ai/verification/per-task-type-change-gate/ · CC BY 4.0

This technique applies when a prompt, tool, or model change could move your score by only a few points. It also applies when a drop in one kind of task matters on its own. If you care only about large swings in the total, one run on each side can be enough.

The numbers below come from one single-author preprint. It covers the τ-bench 2.0 retail domain, 114 tasks, and a gpt-4.1 simulated customer ([Kansal, 2026](https://arxiv.org/abs/2612.45641v1), Sections 3 and 6).

## How often one run is wrong

The unchanged gpt-4.1-mini agent ran 20 times, and single runs differed by up to 11.4 points ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Section 4.1). The author then scored every pair of one reference run and one change run. A pair counted as a gain or loss when the total moved by at least the threshold. A verdict was wrong when it disagreed with the estimate from all runs.

| Estimated effect of the change on gpt-4.1-mini | Wrong verdicts, 2-point threshold | Wrong verdicts, 5-point threshold |
|---|---|---|
| None detectable | 58–70% | 22–37% |
| Gain of 3.5 or 3.7 points | 34–39% | 58% |
| Gain of 6.4 points | 16% | 36% |
| Gain of 9.5 points | 7% | 12% |
| Loss of 12.9 points | 1% | 6% |
| Loss of 37.5 points | 0% | 0% |

Source: [arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Table 3, with 200 run pairs per change that are not independent. "None detectable" includes effects smaller than about 3 points (Section 3.5). On Qwen-3-32B, the no-effect rates were 52–73% and 18–44% (Table 6). A looser threshold trades false verdicts for missed gains.

## Why totals miss a one-type drop

A drop in one task type can be offset by passes elsewhere, which leaves the total flat. The author simulated this by planting drops in one type and adding the lost passes back to other tasks. A test on totals with 10 runs blocked these about 5% of the time, the same rate as for an identical agent ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Section 4.4). More runs do not help, because the total has not moved.

None of the study's changes produced a significant regression confined to one type. The author does not know how often real changes do (Section 6).

## The testing recipe

The recipe tests the total and every task type after each run of a change ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Table 7 and Appendix E). The author calls this check a gate.

1. Give each task a type. The study typed tasks by the write action a correct agent makes, such as cancel, return, or exchange. Tasks with none or several got their own types (Section 3.2).
2. Run the unchanged agent 10 times, and reuse those runs as the reference for later changes.
3. Calibrate the blocking boundary on your reference runs, so an identical agent is blocked about 5% of the time. The [released code](https://github.com/tanukansalgit/tau2-change-eval) includes a `calibrate` function.
4. After each change run, compare the change runs so far with the reference. Compute a z-score for the total and for each type.
5. Block when any z-score falls below the negative boundary. Otherwise ship after 5 runs.

The 5-run budget costs at most 570 conversations per change, against 114 for one run. In simulations based on gpt-4.1-mini runs, it blocked an identical agent 6% of the time (Tables 4 and 7). One run on each side at a 2-point threshold blocked it 32% of the time.

Also on gpt-4.1-mini, with the total held flat, the recipe caught planted drops of 18.5 points in multi-action tasks 95% of the time. It caught 16.9-point drops in exchange tasks 84% of the time. In the 8-task cancel type, it caught a 20-point drop 53% of the time (Table 7).

Testing every type does most of the work, not the stopping rule. On the same model, one corrected per-type test after 10 runs caught the three large planted drops slightly more often than the sequential version with a 10-run budget (Section 4.4). Testing after each run lets you stop early on a bad change.

Test all types, including those you do not expect to move. The author predicted 16 type-level effects in advance, and none was significant after correction. None was significantly contradicted either (Section 4.2).

## Tasks per type set the limit

The author simulated drops in one type on gpt-4.1-mini and held the total flat. With 10 runs, the gate caught planted drops of 13–16 points at least 80% of the time in types with 10 to 30 tasks. In the two 8-task types, it needed 23–24 points. Going from 5 to 10 runs lowered the limit by only 2–4 points ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Section 4.5). For a type you need to protect, the author suggests 20–30 tasks or more on τ-bench retail. Recompute that number for your own suite.

## Why it works

A run's total is one draw from a set of per-task pass chances. On gpt-4.1-mini, 79 of 114 tasks had mixed outcomes across 10 unchanged runs ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Section 4.1). Across the study's 15 gpt-4.1-mini conditions, the standard deviation of run totals averaged 3.3 points, as independent per-task draws predict (Section 3.5).

The gate compares each task with its own reference runs, which controls for task difficulty. A type score leaves out the gains elsewhere that hide a loss in the total. Testing the total and seven types after every run raises the chance of a false alarm, so the calibrated boundary accounts for all of them (Section 4.4).

## When this backfires

- Large effects. One run on each side was rarely wrong about the 12.9-point loss and never wrong about the 37.5-point loss ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Table 3). Repeats add cost there.
- Smaller drops. On gpt-4.1-mini, planted drops of about 10 points in one type were caught only 19–50% of the time, even with 10 runs (Section 4.4).
- Drops spread across types. In a simulated 5.4-point loss on Qwen-3-32B, a totals test with 10 runs blocked 97% of the time. The gate blocked 78% and used 5.5 runs on average, more than the recipe's 5-run budget (Appendix D).
- Correlated tasks. If outcomes are positively correlated, for example through shared database state, the calibrated gate would block too often (Appendix E).
- Harmless changes. The gate blocks about one in 20 by design, so look closer at a block on a small type (Appendix F).
- Drifting hosted models. Providers can change a model silently. A repeat of the unchanged agent would reveal it. The study's repeat had 10 runs (Figure 1 and Section 3.5).

## Example

The study removed one retail policy rule, which said exchange or modify tools can be called only once per order. The tool descriptions kept saying so. The author predicted a small drop ([arXiv:2612.45641v1](https://arxiv.org/abs/2612.45641v1), Table 1 and Appendix A).

On gpt-4.1-mini the total rose by 3.5 points, with a 95% interval of +0.7 to +6.1. On Qwen-3-32B it fell by 5.4 points, with an interval of −7.6 to −3.0. At a 5-point threshold, one run on each side missed the Qwen loss in 46% of pairs (Section 4.7). Retest a change on every agent model you use.

## Key Takeaways

- Do not judge a small change on one pair of runs.
- Keep your reference runs, and test each change against them.
- Test every task type, and correct for the number of tests.
- To catch smaller drops in a type, add tasks to it before you add runs.
- A pass is not proof of no harm, because drops of about 10 points in one type often slip through.

## Related

- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — runs per arm when you rank models or agents.
- [Equivalence Testing for Agent Configuration Changes](equivalence-testing-agent-config-changes.md) — show that a change moved less than a margin.
- [Frozen Task Sets for Affordable Agent A/B Testing](../workflows/frozen-task-set-agent-ab-testing.md) — a cheaper task set, which leaves fewer tasks per type.
- [Use pass@k and pass^k to Separate Agent Capability from Consistency](pass-at-k-metrics.md) — per-task consistency across runs.
