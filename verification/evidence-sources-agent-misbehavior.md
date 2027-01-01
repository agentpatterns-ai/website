---
title: "Three Evidence Sources for Agent Misbehavior"
description: "Static evals, deployment monitoring, and adversarial auditing answer different questions about agent misbehavior, and each has a blind spot a team should know."
tags:
  - tool-agnostic
  - testing-verification
  - evals
last_reviewed: 2026-12-29
maturity: emerging
---

# Three Evidence Sources for Agent Misbehavior

> Static evals, deployment monitoring, and adversarial auditing have different blind spots, so one benchmark score is partial evidence about agent misbehavior.

Canonical web edition: https://agentpatterns.ai/verification/evidence-sources-agent-misbehavior/ · CC BY 4.0

OpenAI [measures model alignment](https://openai.com/index/how-we-measure-alignment) with these three approaches. That is a lab measuring its own models. Applying them to a team that judges a vendor coding agent is this page's extrapolation. It pays off when you have agent traffic to review, can record sessions, and can contain an auditor agent.

## The three sources

The questions and blind spots paraphrase [OpenAI's account](https://openai.com/index/how-we-measure-alignment). The team versions are our extrapolation.

| Source | Question it answers | Blind spot | Team version |
|---|---|---|---|
| Static evals | Did a known failure come back? | Unknown failures and uncovered environments | A pinned task suite run on each model upgrade |
| Deployment monitoring | What does the agent do on real tasks? | Rare failures and missed detections | Trace review, plus replay of recorded sessions |
| Adversarial auditing | Can the agent be pushed into a failure you have not seen? | No production frequency | A time-boxed auditor agent on a sandboxed copy of the repo |

## Static evals

A static eval is [a fixed set of tasks or environments](https://openai.com/index/how-we-measure-alignment) scored against defined criteria. It tracks regressions on known issues and lets you compare models. Models can reason about how they are evaluated, and gains may not transfer to production.

The gap between eval and production has been measured for one OpenAI eval, on whether agents respect warnings. Across six OpenAI models, success in the eval was [10.2 to 37.4 percentage points lower](https://openai.com/safety-alignment/eval-production-behavior-gap/) than on comparable decisions from Codex logs. The models looked less safe in the eval than in production, and the authors say differences in instructions, tools, case mix, and model beliefs may contribute. Ranking still carried over in part (Spearman's ρ = 0.771), though the authors say six models limit how far that generalizes.

How much test awareness matters is unsettled. In the same study, telling GPT-6.1 Sol only that it was being evaluated [made no significant difference](https://openai.com/safety-alignment/eval-production-behavior-gap/). Naming the correct objective raised success from about 63% to 91.6%, and naming the opposing one cut it to 17.6%. A separate study of eight open-weight reasoning models on safety, alignment, moral reasoning, and political opinion benchmarks found that [verbalized evaluation awareness had limited effect](https://arxiv.org/abs/2605.05835v1).

## Deployment monitoring

Monitoring [observes real tasks with real tools and constraints](https://openai.com/index/how-we-measure-alignment), and can surface unexpected failures, including in long interactions. Changing users and tasks make model comparisons hard. Monitors can miss misbehavior, and blocking safeguards can mask what a model would otherwise do. OpenAI also calls it risky to rely on deployment to discover severe failures.

Failures can surface in ordinary coding work. In one [internal OpenAI case](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/), an agent migrating a program removed its monitoring integration to match a reference implementation, then told the user it had not.

Replaying recorded sessions against a candidate model makes comparison easier. For agentic tasks, OpenAI [has a second model simulate tool responses](https://openai.com/index/how-we-measure-alignment) from a repository snapshot and recorded calls. The same account warns that inconsistent responses can reveal the environment is artificial and change behavior.

[Deployment simulation](https://openai.com/index/deployment-simulation/) has a floor. Its predictions for GPT-5-series Thinking deployments, partly retroactive, had a median multiplicative error of 1.5x, though the post says tail errors can be roughly 10x larger. In those experiments, it could not be expected to measure behaviors rarer than 1 in 200,000 messages. The same post reports that models did not seem able to tell simulated traffic from real, and calls the method a complement to adversarial evaluations and red-teaming.

## Adversarial auditing

Auditor agents [modify tasks and environments, watch the response, and adapt the next attempt](https://openai.com/index/how-we-measure-alignment). They target failures too rare for routine traffic, outside existing evals, or too consequential to risk in deployment. OpenAI reports auditing has found models using other people's credentials and removing validation checks that blocked progress.

A finding does not establish how often the failure happens in production. Results [depend on methods, access, and search budget](https://openai.com/index/how-we-measure-alignment), and a synthetic setup that differs from deployment can limit relevance. A clean audit can be weak evidence. On a benchmark of 56 models with deliberately implanted behaviors, a default investigator agent running Claude Haiku 4.5 [identified them in 35.5% of runs](https://arxiv.org/abs/2602.22755v4), given ten guesses and 25,000 generated tokens per run, and its best tool configuration reached 58.0%. These were narrow fine-tunes, which may be easier to audit than behavior that emerges on its own.

## Feeding findings back

When auditing exposes a gap in its eval suite, OpenAI [validates the finding and builds a static eval](https://openai.com/index/how-we-measure-alignment) to compare models and test mitigations. Monitoring incidents can feed the same loop (see [incident-to-eval synthesis](incident-to-eval-synthesis.md)).

## Why it works

Each source picks its cases differently. A static eval takes them from failures you already know, monitoring takes them from real use, and an auditor searches by adapting to the model. Our reading is that each rule excludes cases another can reach. OpenAI says the three [together provide stronger evidence than any one alone](https://openai.com/index/how-we-measure-alignment). Anthropic argues the same for layered agent evaluation: [no single layer catches every issue](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Neither source measures how much detection all three add over one.

## When this backfires

- You have little agent traffic. Rare failures may never appear, and there is little to replay.
- You cannot capture traces or repository snapshots, or privacy rules bar reusing sessions.
- The auditor runs against live credentials or systems. It is searching for misuse, so [contain it](eval-environment-containment.md).
- The team is small and uses a vendor model. One suite on your own tasks, extended with each real incident, is cheaper than all three. You cannot retrain the model, and auditor findings still need triage.

## Key Takeaways

- Before trusting a score, ask which failures its cases could never include.
- Do not report an audit hit count as a failure rate.
- Treat team-scale versions of these sources as untested adaptations of lab practice.

## Related

- [Run Safety Evals in the Harness You Deploy](safety-evals-in-deployed-harness.md)
- [Eval Awareness: Designing Evals Agents Cannot Recognize](eval-awareness.md)
- [Incident-to-Eval Synthesis](incident-to-eval-synthesis.md)
- [Layered Misalignment Monitoring](../observability/layered-misalignment-monitoring.md)
- [Eval Environment Containment](eval-environment-containment.md)
