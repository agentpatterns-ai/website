---
title: "Runtime Workflow Selection Across Models (Project HydraFusion)"
term: "Runtime Workflow Selection"
description: "Pick the orchestration shape per request (single call, cascade, or cross-family critique) instead of pinning one model. GitHub reports a 1-point index lead for one configuration."
tags:
  - multi-agent
  - agent-design
  - cost-performance
  - copilot
  - model-routing
aliases:
  - runtime orchestration shape selection
  - per-request workflow routing
  - compound model workflow selection
last_reviewed: 2027-01-01
maturity: emerging
---

# Runtime Workflow Selection Across Models (Project HydraFusion)

> Runtime workflow selection picks the orchestration shape for each request: one model, a cheap-first cascade, or a cross-family critique.

Canonical web edition: https://agentpatterns.ai/patterns/multi-agent/runtime-workflow-selection-hydrafusion/ · CC BY 4.0

Runtime workflow selection moves a hand-made decision into the harness: draft with one model, ask a second to review, escalate the hard cases ([GitHub Blog, 2026-09-04](https://github.blog/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/)). GitHub reports that multi-model workflows pay off on long, verifiable tasks. On multi-turn conversational tasks, it reports that no workflow beat the best single model ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)).

GitHub's Project HydraFusion began as a research preview in Copilot CLI on 4 September 2026 ([GitHub Blog, 2026-09-04](https://github.blog/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/)). It reached Visual Studio Code and the GitHub Copilot app on 30 September ([GitHub Changelog, 2026-09-30](https://github.blog/changelog/2026-09-30-hydrafusion-in-vs-code-and-the-github-copilot-app)). On 28 October GitHub announced that "GitHub Copilot Fusion is generally available". The release "brings together Project HydraFusion's multi-model orchestration" with Copilot auto model selection ([GitHub Changelog, 2026-10-28](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion)). [Per-surface routing visibility](../agent-design/per-surface-routing-visibility.md) covers what each preview client showed of a routing decision.

## The three shapes

Copilot Fusion picks one of three shapes for each turn ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)):

- Single: one model handles the turn. Most turns end here.
- Cascade: an efficient model attempts the task, and a read-only judge scores the result from 1 to 5. A score of 3 or more accepts the draft. Anything lower goes to a stronger model for repair.
- Critique: one model drafts, up to three critics from a different model family review the draft, and the original model revises.

The September preview described one independent read-only critic, and the drafting model revised once. GitHub built that preview's routing policy with beam search against a frozen baseline. Review steps ran in tool-less contexts, so a critic could not modify the repository ([GitHub Blog, 2026-09-04](https://github.blog/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/)). For the Critique shape, GitHub's Copilot Day Q&A says "The reviewers point out problems and never edit the draft." ([GitHub Blog, Copilot Day Q&A](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/))

Each shape already has a name in practice. The selection layer is the new part. Fusion "scores the turn's requirements and walks an ordered decision table to pick the plan", including a model and a reasoning effort for each role ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)). The Copilot Day Q&A adds that Fusion "checks each model's real-time health and availability before routing" ([GitHub Blog, Copilot Day Q&A](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)).

## What changed at general availability

You select a system in the model picker, then an effort level ([GitHub Changelog, 2026-10-28](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion)):

- Fusion Standard: "Prioritizes versatile models for everyday coding."
- Fusion High: "Prioritizes capable models for challenging tasks and deeper reasoning."
- Fusion Max: "Prioritizes the most capable models for the most demanding tasks and complex reasoning."

The [Copilot Fusion docs](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) say Standard "selects one model for each task". Fusion is on all Copilot plans, but High and Max are not included in Free, Student, or Pro. The docs list it as generally available in Visual Studio Code, Visual Studio, Copilot CLI, the Copilot app, JetBrains IDEs, Copilot in the cloud on GitHub.com, and GitHub Mobile. The Copilot Day Q&A says you can also add local models, after turning on experimental features: "In public preview, the Standard effort level can route to MAI Code 1.1 Flash on Windows, or to Qwen3.8 Flash Next running through a provider such as Ollama in GitHub Copilot CLI" ([GitHub Blog, Copilot Day Q&A](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)).

Preview users of HydraFusion or HydraFusion Max move to the matching effort level. Administrators bound the choice: "Copilot Fusion only uses the models that are enabled in your enterprise and organization model policies" ([GitHub Changelog, 2026-10-28](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion)). If Max is missing from your picker, a model it requires may be disabled ([Copilot Fusion docs](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)).

Each model is billed at its standard rate. Until 31 December 2026, paid plans get 30% off those model costs ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)).

## What the published numbers support

GitHub reports that Fusion Max ranks first on two agent leaderboards. On the Artificial Analysis index, the lead over the next agent is 1 point.

### December 2026 results

The [December post](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) cites the Artificial Analysis Coding Agent Index v2.1 as of 4 December 2026. The index scores complete agents (model plus harness) and weights Terminal-Bench 4.1, FrontierCode-AA 2.0, and SWE-Atlas-QnA-AA equally. These are the top five of 17 agents:

| Agent | Index | Cost per task | Time per task |
|---|---|---|---|
| GitHub Copilot Fusion Max | 60 | $4.13 | 30 min |
| Antigravity CLI, Gemini 4 Neon (xhigh) | 59 | $6.86 | 31 min |
| Claude Code, Claude Fable 5.2 (xhigh) | 58 | $15.47 | 53 min |
| Devin Fusion, Claude Opus 5.5 (max) + GPT-6 Luna (high) | 58 | $8.75 | 55 min |
| Claude Code, Claude Opus 5.5 (max) | 58 | $12.61 | 66 min |

The post's "about a third of the cost per task" is against Claude Code with Claude Opus 5.5 (max). Against second-placed Antigravity, Fusion Max costs about 40% less ($4.13 against $6.86). GitHub also reports first place on the Terminal-Bench 4.1 leaderboard at 71.2%. That is 5.4 points ahead of Claude Code with Opus 5.5 (max) or Fable 5.2 (max), for $2.0k in total evaluation cost against $4.7k and $16.5k. GitHub says Fusion Max's edge "comes from terminal work".

Read these limits with the figures:

- They are GitHub's reports of third-party leaderboards, for Fusion Max. The index run used Copilot CLI.
- Costs are list API prices, without promotional discounts or subscription plans.
- Each rival named is a different agent product, so the gap mixes harness, model choice, and orchestration.
- The post's text gives no error bars and no separate scores for the other two index benchmarks.

The GA entry carries its own index result and names no version. It says Fusion Max "scored 60, within two points of Claude Code with Opus 5.5 Max", at about half the average API cost per task ([GitHub Changelog, 2026-10-28](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion)).

### September preview

GitHub's best tuned preview configuration compared with Claude Opus 5 as follows ([GitHub Blog, 2026-09-04](https://github.blog/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/)):

| Benchmark | Cost vs Opus 5 | Quality vs Opus 5 |
|---|---|---|
| TerminalBench 2.1 | 67% lower | +4.9 points |
| DeepSWE | 36% lower | -1.5 points |
| CheckpointBench | 65% lower | -0.1 points |

Each policy used the same task inputs, tools, and execution limits. Two of the three benchmarks came in below Opus 5 on quality. The post notes that TerminalBench 2.1's "relative saturation makes broader validation important". These were offline runs tied to fixed benchmark revisions, workflow configurations, model pool, and pricing assumptions, with every model at medium reasoning.

## Estimated energy per attempt

GitHub's analysis with Microsoft's AI for Good Lab puts Fusion Max at an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1 ([GitHub Blog, 2026-12-15](https://github.blog/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)). The runner-up at the time was Claude Code with Claude Opus 5.5 (max). Each configuration ran five times on the same 66 tasks, and each configuration's figures average all 330 attempts, including unsuccessful ones.

| Configuration | Successful attempts | Cost per attempt | Estimated energy per attempt |
|---|---|---|---|
| Copilot Fusion Max | 235 (71.2%) | $6.02 | 471 Wh |
| Claude Code, Claude Opus 5.5 (max) | 217 (65.8%) | $14.30 | 800 Wh |

The energy figures are estimated from token usage and not measured from telemetry. The authors count output, fresh input, and cached input tokens for each model, apply per-token energy rates, and add data center overhead. For closed models they borrow rates from open-weight counterparts, a modeling assumption. The 800 Wh in particular is "based on estimation matching to open-source models of comparable performance".

With the runner-up held at 800 Wh, the interquartile range of the simulations (the middle half of the draws) puts the estimated saving at 36% to 46%. The range reflects uncertainty in relative token energy and data center overhead. Hardware, model specifications, and serving concurrency could move results outside it.

The authors also priced every Fusion Max token at the runner-up's energy cost. In that comparison, about two-thirds of the estimated saving came from Fusion Max's mix of models. The rest came from how many tokens the agents read, reused, and wrote. Fusion Max was not the lowest-energy entry. Claude Code with Kimi K3.1 Pro, the highest-scoring open-weight entry, used an estimated 258 Wh and resolved 59.7% of attempts. For energy metered on self-hosted models, see [the energy cost of each agent escalation step](../agent-design/agent-escalation-ladder-energy.md).

## Why it works

The cost mechanism is selective spending. In a cascade, the stronger model runs only when the judge scores the draft below 3, and most turns run as Single ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)). FrugalGPT's learned cascade matched the best individual LLM with up to 98% lower cost in its experiments ([arxiv 2305.05176v1](https://arxiv.org/abs/2305.05176v1)). The wider design space is mapped in [Dynamic Model Routing and Cascading for Efficient LLM Inference (arxiv 2603.04445v3)](https://arxiv.org/abs/2603.04445v3).

The prompt cache is a second cost factor. Providers bill cached reads at about a tenth of the fresh price, and moving a long session to another model re-bills its history. Fusion therefore lets one root model own the conversation, while judges and critics return feedback to it. On a follow-up turn it prefers the closest plan that keeps the current root model and workflow shape, and it re-routes when the task has changed ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)).

The quality mechanism is outside feedback. In reasoning tasks, LLMs "struggle to self-correct their responses without external feedback, and at times, their performance even degrades after self-correction" ([arxiv 2310.01798v2](https://arxiv.org/abs/2310.01798v2)). The same paper counts input from other models as external feedback, which is what a cross-family critic supplies. GitHub saves cascade and critique for "work where a check changes the outcome" ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)).

## When this backfires

- Your sessions are conversational. GitHub's "no workflow beat the best single model" result covers multi-turn conversational tasks, and the post gives no figures for it ([GitHub Blog, 2026-12-07](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)).
- Quality on repository work is the binding constraint. On DeepSWE, the preview traded 1.5 points of verified task quality against Opus 5 for 36% lower estimated cost ([GitHub Blog, 2026-09-04](https://github.blog/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/)). The December post's text reports no DeepSWE result.
- The loop is interactive. "Cascade and critique take longer because they include model calls for review", and you can follow each step but see only the final response ([Copilot Fusion docs](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)).
- A discarded draft touched your files. Its workspace changes, such as file edits, "aren't undone automatically" ([Copilot Fusion docs](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)).
- The drafter accepts a wrong objection. Multi-agent debate "can lead to a decrease in accuracy over time", with models shifting "from correct to incorrect answers in response to peer reasoning, favoring agreement over challenging flawed reasoning" ([arxiv 2509.05396v2](https://arxiv.org/abs/2509.05396v2)). That study covers debate, so treat its bearing on a revise step as a risk to test.
- You cannot measure quality per request. A cost dashboard can look healthy while routing quality regresses, the failure documented in [Cost-Driven Model Routing Without Quality Monitoring](../anti-patterns/cost-routing-without-quality-monitoring.md).

## Key Takeaways

- Before you credit the router with a quality gain, run it against a pinned model in the same client on your own tasks. The December comparisons do not hold the harness fixed.
- Log which shape ran and grade quality per shape. Aggregate cost tells you nothing about whether the gate is accepting bad drafts.
- Read the 41% energy figure as a token-based estimate for Fusion Max on one benchmark. The post gives no energy figure for Standard or High.
- Keep a pinned model available for conversational sessions and for repository work where a missed fix is expensive.
- If you build the critique shape yourself, take the critic from a different model family and give it no tools.

## Related

- [Within-Task Model Cascade: Designing the Escalation Gate](../../loop-engineering/within-task-model-cascade.md) — how to build the acceptance gate the cascade shape depends on.
- [Adversarial Multi-Model Development Pipeline (VSDD)](adversarial-multi-model-pipeline.md) — the critique shape run to convergence.
- [Auto Model Selection](../agent-design/auto-model-selection.md) — the earlier Copilot layer that picks a model per request rather than a workflow.
- [Routing Break-Even: When a Cheaper Model Actually Pays](../agent-design/routing-break-even.md) — the arithmetic deciding whether the gate's own cost is affordable.
- [The Agent Escalation Ladder Priced in Energy and Latency](../agent-design/agent-escalation-ladder-energy.md) — energy metered per added agent on self-hosted open-weight models.
- [Cost-Driven Model Routing Without Quality Monitoring](../anti-patterns/cost-routing-without-quality-monitoring.md) — what happens when the cost win is measured and the quality cost is not.
