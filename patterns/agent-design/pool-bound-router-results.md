---
title: "Pool-Bound Router Results: Test Routers on Your Pool"
term: "Pool-Bound Router Result"
description: "A router's rank in agentic coding changed with the model pool and hardly with the task set, so re-test any published router score on your own pool."
tags:
  - agent-design
  - cost-performance
  - tool-agnostic
  - model-routing
  - arxiv
aliases:
  - router result belongs to its model pool
  - model-pool-specific router ranking
  - router pool dependence
last_reviewed: 2026-12-10
maturity: emerging
---

# Pool-Bound Router Results: Test Routers on Your Pool

> A router's published score belongs to the model pool it was tested on, so re-measure it on your own pool.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/pool-bound-router-results/ · CC BY 4.0

RouteMatrix scored 28 routers on 19 model pools using real agent runs on SWE-bench Verified and Terminal-Bench 2. Its first finding is that "a router's rank changes from one model pool to another but hardly from one task pool to another" ([Yan et al., arXiv 2612.09311v1](https://arxiv.org/abs/2612.09311v1)). It is one preprint, dated 6 December 2026, so treat it as a reason to measure on your own pool.

## Conditions that scope the finding

- Agentic coding, where a wrong pick wastes a whole run.
- One decision per task, with the agent solving "the whole task with that model".
- Pools of frontier, open-weight, or local models. One vendor's tiers behave differently, as the backfire list shows.

## Same benchmark, three pools

Table 2 of the paper ranks all 28 routers by SWE-bench Verified test tasks solved, as means over 10 random splits of 120 tasks. Below is the top router per pool. The switching result in the checks describes the mean router.

| Pool | Best single model | Top router |
|---|---|---|
| OpenAI | GPT-6.1 Sol, 78% at $0.21 per task | RouteFM, 79% at $0.25 |
| Open-weight | DeepSeek V4 Pro, 77% at $0.59 | EloRouter, 78% at $0.30 |
| Local | Qwen3.5-122B, 48% at $0.77 | RouteFM, 51% at $1.00 |

RouteFM leads two of these pools and ranks 16th in the third, and "RouteLLM-MF climbs from 27th to 5th" between two model pools ([Yan et al.](https://arxiv.org/abs/2612.09311v1)).

## Checks before you adopt a router number

1. Name the pool behind the number. Across model pools "the rank correlation drops to 0.1–0.2".
2. Compare against your pool's best single model. The mean router "moves about half of the tasks away from the best model; per 100 tasks, these switches lose 9 tasks and win back at most 4".
3. Shuffle the router's picks across tasks and score them again. A router that reads the task should beat its shuffled picks.
4. Add a model only when it beats every current member. That lifts the router's solve rate by up to 8 points, while "adding any other model lowers it by about 2 points".
5. Size the evaluation set for noise. Rerunning five SWE models and six Terminal-Bench 2 models changed 23% (SWE) and 19% (TB2) of their task outcomes. In simulated rerun noise, router pairs within one task of each other "swap order in about a third of the draws", so the authors "do not rank close routers inside one pool".

## Why it works

The paper's account is that "Routers learn how often to use each model, not which task needs which model." Almost none of the 28 routers beat their own shuffled picks. In the DeepSeek pair pool, kNN and its shuffled picks "solve the same SWE tasks at the same cost, and both fall below DeepSeek V4 Pro alone" ([Yan et al.](https://arxiv.org/abs/2612.09311v1)).

RouteLLM-MF's rank moved between those two pools "because the cheap model it favors is weak in the first pool and the best model in the second." A task's signal exists, since "a model's result on a task repeats in about four out of five reruns", but routers cannot read it from the task text. This is the authors' explanation, and it does not prove the same for every router.

## Fit with task-mix routing

[Task-Distribution Router Fit](task-distribution-router-fit.md) says tier criteria must match your task mix. This page adds the pool as a second input. RouteMatrix defines a task pool as "a subset of the tasks, such as the hard ones", so a stable rank across task pools says nothing about a different traffic mix. That page's 64% cost cut came from one three-model pool, so expect a different result on another.

## When this backfires

- Your pool is fixed and you already test routers on it.
- Your pool is one vendor's three tiers, where routers "fall on a line between the cheapest model and the best one".
- Your traffic is chat or single-turn. RouteLLM's routers choose between a stronger and a weaker LLM, cut costs "by over 2 times in certain cases" without "compromising the quality of responses" on "widely-recognized benchmarks", and keep performance "even when the strong and weak models are changed at test time" ([RouteLLM, arXiv 2406.18665v4](https://arxiv.org/abs/2406.18665v4)). RouteMatrix runs two released RouteLLM scorers on coding pools, which is a different setting.
- You route mid-run. RouteMatrix routes once per task, so its numbers do not transfer to [trajectory-conditioned escalation](trajectory-conditioned-model-escalation.md).
- Your evaluation set is smaller than the paper's. The authors rank no close routers even on 120 SWE and 69 Terminal-Bench 2 tasks, so a few dozen tasks separate fewer.

## Key Takeaways

- Record the model pool next to every router result you store.
- A router that cannot beat its own shuffled picks has learned a usage share. Pick the best single model instead, or fix the router.
- Re-run the router test when the pool changes, because an added model that is not the strongest lowers the router's result.

## Related

- [Task-Distribution Router Fit: Where the Decision Belongs](task-distribution-router-fit.md)
- [Routing Break-Even: When a Cheaper Model Actually Pays](routing-break-even.md)
- [Trajectory-Conditioned Model Escalation](trajectory-conditioned-model-escalation.md)
- [Router-Imposed Quality Ceiling: Committing Before Output](router-imposed-quality-ceiling.md)
- [Cost-Driven Model Routing Without Quality Monitoring](../anti-patterns/cost-routing-without-quality-monitoring.md)
