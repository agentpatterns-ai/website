---
title: "Ideal-Trajectory Efficiency Ratios for Agent Evals"
term: "Ideal-Trajectory Efficiency Ratios"
description: "Compare agents that already pass a task by observed over ideal steps, tool calls and latency, on shared successes, against a versioned reference."
tags:
  - testing-verification
  - evals
  - cost-performance
  - tool-agnostic
last_reviewed: 2026-12-24
maturity: emerging
---

# Ideal-Trajectory Efficiency Ratios for Agent Evals

> Ideal-trajectory efficiency ratios divide an agent's steps, tool calls and latency by a reference trajectory, to compare candidates that already pass.

Canonical web edition: https://agentpatterns.ai/verification/ideal-trajectory-efficiency-ratios/ · CC BY 4.0

Use these ratios to compare candidates, never to pass or fail a run ([grade the outcome](grade-agent-outcomes.md) for that). They hold for correct runs on tasks every candidate passed, against a versioned reference, with latency repeated under the same conditions.

LangChain's Deep Agents team gates on correctness first. Once several models clear that bar, it compares efficiency against an ideal trajectory: "a sequence of steps that produces a correct outcome with no 'unnecessary' actions" ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)). It is one vendor's internal practice, with no reported experiment showing that the ratios predict cost or quality.

## The three ratios

Lower is better ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)).

| Metric | Definition |
|---|---|
| Step ratio | Observed agent steps / ideal agent steps |
| Tool call ratio | Observed tool calls / ideal tool calls |
| Latency ratio | Observed latency / ideal latency |

The table has no token or cost ratio. Report both alongside, because a run with fewer, larger steps can cost more.

## Building and keeping the reference

For simple, well-scoped tasks, the optimal path is usually obvious. For open-ended ones, LangChain approximates it with the best-performing model seen so far and revisits it as models and harnesses improve ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)). Then 1.0 means only "as good as the current baseline".

Version the reference, and recompute old results when it changes. Count a "step" the same way in every harness you compare. A candidate with a code REPL or a different tool set can change the shape of the ideal run. Ratios against separate references do not rank the two shapes against each other, and ratios against one shared reference partly measure the difference in shape.

## Rules for a fair comparison

A run that gives up early has a low ratio. A study of computer-use agents makes the point: "only looking at efficiency favors an agent that fails a task with fewer steps over one that succeeds with more steps" ([Abhyankar et al., arXiv:2506.16042v2](https://arxiv.org/abs/2506.16042v2)). It gives failed tasks zero efficiency credit.

Averaging each candidate over its own successes still compares different task sets. Restrict the averages to tasks every candidate passed. With many candidates that set can shrink too far. In a tool-use benchmark, only 18 of 191 tasks are solved by all 27 models, so its authors compare each pair of models on the tasks both solve ([arXiv:2611.38972v1](https://arxiv.org/abs/2611.38972v1)). Show the per-task spread too. One extra call on a 2-call task scores 1.5, and on a 20-call task 1.05, so short tasks can dominate a plain mean.

## When raw counts are enough

On one task, dividing every candidate by the same constant keeps their order. Anthropic notes that latency, token usage and cost per task "can be tracked on a static bank of tasks" ([Anthropic, 2026](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). The reference earns its annotation cost when you average across tasks of very different sizes, or want to know how far from good every candidate is.

## Treat solve rate with care

LangChain also reports solve rate: expected steps divided by observed latency, scored 0 when the task fails ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)). Higher is better. The post says it can be easier to work with than latency ratio on simple tasks, but you still need the expected step count.

From the definitions, on a passed task solve rate equals the reference pace (ideal steps over ideal latency) divided by the latency ratio. For one task it orders runs as latency ratio does, inverted. It is in steps per second, so an average across tasks mixes in each reference pace.

## Why it works

A correctness score cannot separate two runs that both pass. Extra turns, unneeded tool calls and slower execution show up in production as "higher latency, higher cost, and a worse overall user experience" ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)). Dividing by a per-task reference puts tasks of different sizes on one scale.

## When this backfires

- The ratio becomes a gate. Anthropic found checks on specific tool sequences too rigid: "it's often better to grade what the agent produced, not the path it took" ([Anthropic, 2026](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).
- The task rewards verification. In 9,374 coding-agent trajectories, successful runs averaged longer than failed ones on 63% of contested tasks, those some agents solve and others fail ([arXiv:2604.02547v1](https://arxiv.org/abs/2604.02547v1)). Agents that spent more of their steps on validation tended to resolve more tasks. These are correlations, but a reference without verification steps scores that work as waste.
- Latency comes from one run. Across 15 models and 5 providers, latency for fixed-length requests "may differ by up to 69.21× based on the time they are issued" ([arXiv:2510.16276v1](https://arxiv.org/abs/2510.16276v1)). That is a worst case, but it can swamp a harness change. [Size the comparison by run variance](size-agent-comparisons-by-run-variance.md).
- Correctness is still unstable on a small eval set, so the shared-success set is too small to read.
- The team tunes toward the reference. Every eval you keep "applies pressure on the overall system over time" ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)), and a reference carries its author's guess about the right path.

## Example

LangChain's illustrative request is "What is the current time and weather where I live?" The ideal run takes 4 steps, 4 tool calls and about 8 seconds. It parallelizes the independent calls. A correct but slower run takes 6 steps, 5 tool calls and about 14 seconds ([LangChain, 2026](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents)).

| Metric | Calculation | Score |
|---|---|---|
| Correctness | task completed | 1 |
| Step ratio | 6 / 4 | 1.5 |
| Tool call ratio | 5 / 4 | 1.25 |
| Latency ratio | 14 / 8 | 1.75 |
| Solve rate | 4 / 14 | 0.29 expected steps per second |

The post notes that a REPL could solve the task faster still. Such a run could score below 1.0 against this reference.

## Key Takeaways

- Pick the model on correctness first. The ratios only separate the survivors.
- A ratio means nothing without its reference version and its task set, so publish both with the number.
- Skip the reference when you only need to rank candidates task by task.

## Related

- [Grade Agent Outcomes, Not Execution Paths](grade-agent-outcomes.md)
- [Behavioral Drivers of Coding Agent Success and Failure](../patterns/agent-design/behavioral-drivers-agent-success.md)
- [Valid Completion Rate as a Second Scoring Axis](valid-completion-rate-second-axis.md)
- [Cost per Correct Answer for Observability MCPs](cost-per-correct-answer-mcp-benchmark.md)
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md)
