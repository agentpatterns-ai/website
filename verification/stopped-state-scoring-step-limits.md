---
title: "Stopped-State Scoring for Step-Limited Coding Agent Runs"
term: "Stopped-State Scoring"
description: "Under a step cap, scoring only submitted answers can pick a different winner than grading the code each run leaves. Score what your pipeline keeps."
tags:
  - testing-verification
  - evals
  - benchmarks
  - tool-agnostic
  - arxiv
aliases:
  - stopped-state grading
  - grading cut-off agent runs
last_reviewed: 2026-12-08
maturity: emerging
---

# Stopped-State Scoring for Step-Limited Coding Agent Runs

> Stopped-state scoring grades the code a step-limited run leaves behind. Use it when your pipeline keeps that code and can check it.

Canonical web edition: https://agentpatterns.ai/verification/stopped-state-scoring-step-limits/ · CC BY 4.0

Stopped-state scoring grades the repository at the moment the step limit stops a run. Completion-only scoring counts a run only if it submitted within the limit and passed ([Bhatti and Vaddina, 2026](https://arxiv.org/abs/2612.06816v1), §5). The SWE-bench leaderboard's [resolved-versus-limit chart](https://raw.githubusercontent.com/SWE-bench/swe-bench.github.io/193160a463a435d05cf44a1fa9dc5eac832113c3/js/charts/resolvedVsLimitChart.js) takes the completion-only view. A task counts at a limit only if it was resolved using no more calls or cost than that. When you compare models or harnesses under a cap, report both scores and decide on the one that matches your pipeline.

## The two scores can name different winners

A pre-registered test ran GPT-5.4-mini and MiniMax-M3 at a real 30-step limit on 150 held-out SWE-bench Verified tasks ([Bhatti and Vaddina](https://arxiv.org/abs/2612.06816v1), §5, §6.1). It ran each task twice per model and harness, with code hosts blocked. A step is one model call.

| Harness | Model | Completion-only | Stopped-state |
|---------|-------|-----------------|---------------|
| terminus-2 | GPT-5.4-mini | 45% | 46% |
| terminus-2 | MiniMax-M3 | 23% | 60% |
| mini-swe-agent | GPT-5.4-mini | 35% | 39% |
| mini-swe-agent | MiniMax-M3 | 3% | 58% |

Completion-only put GPT-5.4-mini ahead by 22 points on terminus-2 and 32 on mini-swe-agent. Stopped-state put MiniMax-M3 ahead by 13 and 20, and all four 95% intervals exclude zero. The paper rounds each table score separately, so subtracting cells can be a point off. The registered test was only that the two readings differ; the opposite winners are read from the margins (§6.1). This is one model pair on one benchmark, in a two-author preprint.

The cap moved the order too. In long runs on terminus-2, GPT-5.4-mini led MiniMax-M3 on stopped-state score by 21.7 points at 10 steps and trailed it by 24.7 at 150 (§6.2).

A separate study applied both treatments of a turn cap to five sets of recorded Qwen3.6-27B runs. It set the cap at the 75th percentile of run length. Terminating capped runs lost 8 to 16 points of resolution. Submitting the current patch instead lost up to 4.3 for the same saving ([Yang et al., 2026](https://arxiv.org/abs/2611.22901v1), Appendix F, under an older patch convention that omits staged edits and new files).

## Why it works

At a cap c, the stopped-state pass rate is p(c) = F(c) + g(c)S(c) ([Bhatti and Vaddina](https://arxiv.org/abs/2612.06816v1), §3). F is the share of all runs that ended by step c and pass. S is the share of unfinished runs, and g is their pass rate. Completion-only reports F alone. The two scores order a pair differently when the gap in the missing term opposes the gap in F and exceeds it.

The missing term differs by model. Read off long runs at 10 steps, completion-only sat 16 to 52 points below stopped-state on terminus-2 and 3.0 to 37.8 on mini-swe-agent, across five models (§6.1, exploratory). Completion-only marks every run that has not yet submitted as failed. That favors models that submit early over models that keep checking a fix (§7).

## Match the score to your pipeline

Check what your harness does with a capped run:

| Harness | What happens at a limit |
|---------|-------------------------|
| mini-swe-agent 2.4.6 | A step or cost limit [sets an empty submission](https://raw.githubusercontent.com/SWE-agent/mini-swe-agent/v2.4.6/src/minisweagent/agents/default.py), which the [SWE-bench runner](https://raw.githubusercontent.com/SWE-agent/mini-swe-agent/v2.4.6/src/minisweagent/run/benchmarks/swebench.py) writes as `model_patch` |
| SWE-agent 1.1.0 | On a cost-limit exit, as on most errors, it [tries to extract the patch and submit it](https://raw.githubusercontent.com/SWE-agent/SWE-agent/v1.1.0/sweagent/agent/agents.py) |
| Claude Agent SDK | Hitting the turn cap before finishing returns [`error_max_turns` and no final response](https://code.claude.com/docs/en/agent-sdk/agent-loop) |

If your pipeline discards a capped run, completion-only describes what you get. If it [keeps the repository the agent left](https://arxiv.org/abs/2612.06816v1) and a check accepts or rejects it, score the stopped state.

## Capture the stopped state

- When the cap is known, grade the single state at that step ([Bhatti and Vaddina](https://arxiv.org/abs/2612.06816v1), Appendix H).
- Include staged edits and new files. Scoring the worktree diff without staged changes understated some models' resolution by up to 7 points ([Yang et al.](https://arxiv.org/abs/2611.22901v1)).
- For a curve over several caps, snapshot after each command. Write the working tree into a temporary git index, separate from the repository's own, and store the diff. Grade each distinct diff once with the hidden tests in a fresh container ([Bhatti and Vaddina](https://arxiv.org/abs/2612.06816v1), §4).
- Count snapshots in the unit the harness caps. The step limit in mini-swe-agent counts model calls. In the paper's runs on it, 11.9% of GPT-5.4-mini's command-issuing calls issued more than one command (§4).

For several caps on terminus-2, grading checkpoints recorded live took 68 container-hours against 205 for the agent runs. Replaying the logs afterwards and grading them took 378 (Appendix H).

## When this backfires

- Your pipeline acts only on a declared completion. Completion-only answers whether the run would have [declared itself done in time](https://arxiv.org/abs/2612.06816v1), and crediting an undeclared diff overstates what you ship.
- You have no check beyond the agent's own. At 30 steps on mini-swe-agent, 292 of 300 MiniMax-M3 runs stopped without submitting. Of those, [167 passed the hidden tests](https://arxiv.org/abs/2612.06816v1) and 125 did not.
- You expect every comparison to flip. In long runs on terminus-2, changing the scoring rule flipped the leader in [3 of 50 pair-limit comparisons](https://arxiv.org/abs/2612.06816v1) (10 model pairs at five limits, exploratory).
- You read short limits off one long run. That needs an agent that never sees its limit. The environment, model serving, other stopping rules and verifier must also behave the same at every limit. At 30 steps, MiniMax-M3's stopped-state score on mini-swe-agent [differed by 21 points](https://arxiv.org/abs/2612.06816v1) between long runs and a later real-limit test. The authors could not tell whether the provider or the week caused it.
- The agent can reach the upstream fix. A run that uses it [measures retrieval](https://arxiv.org/abs/2612.06816v1) instead of problem solving. With code hosts blocked, MiniMax-M3 still reached fix-bearing code in 44 of its 600 runs in the real-limit test. The flip held, post hoc, after dropping every task where it read an outside copy of the task's code.
- State lives outside the diff. It can make grading the diff [differ from grading the full container](https://arxiv.org/abs/2612.06816v1) (§3). On terminus-2 the two matched in 180 of 183 cases (§6.3).

## Example

In the real 30-step test, MiniMax-M3 under mini-swe-agent worked on `sympy__sympy-13372` ([Bhatti and Vaddina](https://arxiv.org/abs/2612.06816v1), §1). It edited `core/evalf.py` at step 18. It spent steps 19 to 30 re-running the failing case, comparing against the original code, and reading existing tests. The limit stopped it before it submitted.

Completion-only records a failure. The hidden tests pass on the repository it left.

## Key Takeaways

- Read your harness's limit path before you compare anything. An empty patch at the cap means you must capture the diff yourself to get a stopped-state score.
- Publish a capped result with its cap and its scoring rule. The GPT-5.4-mini and MiniMax-M3 order depended on both.
- The reversal covers one pair on one benchmark. Compute both numbers on your own tasks before you trust either ranking.

## Related

- [Anytime Evaluation of Stop Rules for Coding Agents](anytime-stop-rule-evaluation.md) — replays recorded runs to score when to stop, where this page scores who wins under a fixed cap
- [Grade Agent Outcomes, Not Execution Paths](grade-agent-outcomes.md) — the general case for grading the state an agent produces
- [Attempt-Budget Sweep for Harness Changes](attempt-budget-sweep-harness-gains.md) — budget dependence measured over attempts instead of steps
- [Rank Resolution: Reading a Converged Coding-Agent Leaderboard](rank-resolution-converged-leaderboards.md) — checks whether a leaderboard gap supports an order at all
- [Run-Status vs Task-Status Confusion in Autonomous Agent Runs](../patterns/anti-patterns/run-status-vs-task-status-confusion.md) — how a run ends and whether the task succeeded are separate facts
