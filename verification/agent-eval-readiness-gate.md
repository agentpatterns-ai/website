---
title: "Agent Eval Readiness: Checks Before Datasets and Graders"
term: "Eval Readiness Gate"
description: "Read real agent traces, rule out pipeline and grader faults, and name who settles disputed verdicts before you build eval datasets and graders."
tags:
  - testing-verification
  - evals
  - tool-agnostic
last_reviewed: 2026-12-26
maturity: adopted
---

# Agent Eval Readiness: Checks Before Datasets and Graders

> An eval readiness gate reads real agent traces and clears pipeline and grader faults before you build datasets and graders.

Canonical web edition: https://agentpatterns.ai/verification/agent-eval-readiness-gate/ · CC BY 4.0

The gate applies when your agent already produces traces and something sits between the task and the score: tools, parsers, a harness, a grader. With no traces yet, write tasks from manual checks and follow [eval-driven development](../workflows/eval-driven-development.md).

## The pre-build checklist

LangChain's [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist), a vendor post that also promotes LangSmith, lists six checks under "Before you build evals":

1. Manually review 20-50 real agent traces. The post gives no derivation for the count.
2. Define unambiguous success criteria for a single task.
3. Separate [capability evals from regression evals](../patterns/anti-patterns/perceived-model-degradation.md#separate-capability-evals-from-regression-evals).
4. Make sure you can say why each failure happens. "If you can't articulate why something failed, you need more error analysis before building automated evals."
5. Assign eval ownership to a single domain expert.
6. Rule out infrastructure and data pipeline issues before blaming the agent.

The post suggests 30 minutes of trace reading before any infrastructure. It expands item 4 into an error analysis that repeats until no new failure categories appear; [Incident-to-Eval Synthesis](incident-to-eval-synthesis.md#error-analysis-from-traces-to-failure-taxonomy) covers that method.

## Triage a failure before you blame the agent

Read the trace and answer these before you change a prompt or swap a model.

| Question | Failure it catches |
|---|---|
| Did the run reach the grader? | An ungraded episode stored as a failure |
| Did each tool and parser return correct data? | Sound reasoning over corrupted input |
| Did the run hit a resource or time limit? | A killed container or timed-out call |
| Is the task clear enough to pass? | Two experts disagree on the verdict |
| Would an expert accept the output? | A grader that rejects a valid answer |

Report the graded fraction next to the pass rate. An [arXiv preprint by Yangze Liu](https://arxiv.org/abs/2611.04399v1) recommends that every leaderboard cell state how many episodes reached the grader, and count the rest separately as ungraded.

Data faults can look like confusion. [Witan Labs](https://github.com/witanlabs/research-log) found that "a one-character bug in our extraction code — a wrong function argument — was silently corrupting data for a large fraction of tasks". LangChain's post names timeouts, malformed API responses and stale caches as infrastructure faults that often pass for reasoning failures.

Anthropic [ran Terminal-Bench 2.0](https://www.anthropic.com/engineering/infrastructure-noise) with the same model, harness and task set across six resource configurations. Its infrastructure error rates fell from 5.8% at strict enforcement to 0.5% uncapped.

Anthropic also reports that [Opus 4.5 first scored 42% on CORE-Bench](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). An Anthropic researcher found rigid grading, ambiguous task specs and stochastic tasks that could not be reproduced exactly. After bug fixes and a less constrained scaffold, the score was 95%. See [common grading bugs](grade-agent-outcomes.md#common-grading-bugs) and [oracle-integrity checks](oracle-integrity-checks-eval-harness.md) for the grader side.

## Name who settles disputed verdicts

LangChain's post asks for an owner who maintains datasets, recalibrates judges, triages new failure modes and decides what "good enough" means. For ambiguous cases, it prefers one domain expert as arbiter over design by committee. The post offers no comparison to support it.

One arbiter may lack the expertise when a product spans domains, such as legal and clinical. Split ownership by domain then. Anthropic [reports a shared model](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents): dedicated evals teams own the core infrastructure, while domain experts and product teams contribute most tasks and run the evaluations. For several agent teams, see [federated evaluation ownership](federated-agent-evaluation-ownership.md).

## Why it works

A failing score leaves the cause open. Anthropic notes that a good agent can still score low because of [grading bugs, harness constraints or ambiguity](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). The trace separates these: "the transcript tells you whether the agent made a genuine mistake or whether your graders rejected a valid solution". Doing that reading first keeps pipeline and task faults out of your dataset and baseline.

## When this backfires

- No users or prototype runs: there are no traces to review, so the gate blocks everything. Anthropic advises [starting with manual checks](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) and 20-50 simple tasks drawn from real failures, and warns that "Evals get harder to build the longer you wait." That count is tasks; the one above is traces.
- Treating the gate as a reason to delay: LangChain's own post says a few end-to-end evals give you a baseline even while the architecture is still changing.
- Fast-changing tools or prompts: a single trace review soon describes an agent that no longer exists. Repeat it after large changes.
- A solo developer or a throwaway spike: a named owner adds nothing when one person judges the output, and the pre-work can cost more than the spike.

## Example

Liu's audit of public leaderboards found a general-purpose agent trailing a purpose-built scaffold by 13 points on the database tasks of an airline customer-service benchmark ([arXiv:2611.04399v1](https://arxiv.org/abs/2611.04399v1)). A reader could conclude that generality costs accuracy. The general agent often ended conversations in a way that never triggered grading. Only about half of its episodes were scored, and the rest were stored as failures. Grading the ungraded half under the benchmark's own rule closed the pooled gap without rerunning any agent.

A graded-fraction column would show the problem before anyone compared the two scores.

## Key Takeaways

- Give the eval record a separate ungraded state, so a missing grade never counts as a fail.
- After you fix a grader or data fault, rescore before you change the agent.
- Neither the 20-50 trace count nor the single owner comes with a measurement. Treat both as starting points.

## Related

- [Eval-Driven Development: Write Evals Before Building Agent Features](../workflows/eval-driven-development.md) — tasks, success criteria and graders once the gate is clear
- [Incident-to-Eval Synthesis: Production Failures as Evals](incident-to-eval-synthesis.md) — the fuller error analysis on production traces
- [Grade Agent Outcomes, Not Execution Paths](grade-agent-outcomes.md) — grader design that avoids false failures
- [State-Integrity Checks for an Eval Oracle](oracle-integrity-checks-eval-harness.md) — assertions on what grading does to the state
- [Using the Agent to Analyze Its Own Evaluation Transcripts](agent-transcript-analysis.md) — trace reading at higher volume
