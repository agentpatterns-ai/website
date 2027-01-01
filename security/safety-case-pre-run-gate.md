---
title: "Written Safety Case as a Pre-Run Gate for Agent Workloads"
description: "Require an approved safety case before an agent job runs, enforce it in the job system, and budget for slower experiments. One lab's account and a checklist."
tags:
  - security
  - agent-design
  - tool-agnostic
term: "Safety Case Pre-Run Gate"
maturity: emerging
last_reviewed: 2026-12-26
---

# Written Safety Case as a Pre-Run Gate for Agent Workloads

> A safety case is a reviewed argument that a workload's safeguards suffice; as a pre-run gate, the job system requires approval before running.

Canonical web edition: https://agentpatterns.ai/security/safety-case-pre-run-gate/ · CC BY 4.0

A safety case pre-run gate makes approval a condition of execution. The team that owns a workload writes down why its safeguards can handle the risk, with evidence. Reviewers approve or send it back. The system that launches jobs checks for that approval.

The source here is OpenAI's [account of its own research practice](https://openai.com/index/openai-safety-cases-update) (December 2026). It is one frontier lab describing itself, and it gives no comparison with a setup that lacks the gate. OpenAI writes: "Today, every research job at OpenAI involving inference must be covered by an approved safety case before it can run." A central system called Control Room enforces the requirement automatically.

## What a case answers

At OpenAI, [each case answers three questions](https://openai.com/index/openai-safety-cases-update):

- How aligned are the model checkpoints used in the workload?
- Is the workload's perimeter protected well enough to limit model egress?
- Can the team monitor the model during the workload to detect undesired behavior?

Workload owners back the answers with [red-teaming, evaluations, and other due diligence](https://openai.com/index/openai-safety-cases-update). Research and safety leads review every case, and other governance bodies join as required.

## What the gate enforces

The written case is advice until something refuses a job. [Enforced controls are evaluated by the runtime](enforced-versus-advisory-controls.md), outside the model's context. OpenAI [describes these mechanics](https://openai.com/index/openai-safety-cases-update):

- Researchers check whether an existing case covers a proposed workload. Work outside its scope needs an amendment or a new case.
- Control Room links research jobs to their approved cases and can stop model output across the research infrastructure.
- Experiments are checked against approvals. Those checks have caught models generating output without the required monitoring.

Scale can change what needs approval. While still rolling out safety cases, OpenAI used on the order of 10,000 collaborating agents to obtain a math result. It concluded that this use warranted [a dedicated case](https://openai.com/index/openai-safety-cases-update). In September 2026 it paused further research with fleets of that model until such a case was approved.

## A team-sized checklist

The sizing below is this page's suggestion, built on OpenAI's three questions. OpenAI does not offer a version for small teams.

| Item | What to write down before the job runs |
|------|----------------------------------------|
| Scope | Model version, tools, agent count, data, and the changes that void approval |
| Alignment | Evaluation results for this model version, and the behaviors that would block the run |
| Containment | What the job can reach ([egress list](agent-network-egress-policy.md), [credentials](blast-radius-containment.md)) and who tried to break out |
| Monitoring | What watches the run, the stop conditions, and what happens if the monitor fails |
| Sign-off | A workload owner, plus a reviewer who did not write the case |

To enforce it, have the CI pipeline or scheduler refuse any agent job that names no approved case.

Re-open the case when the model changes. OpenAI notes that [a stronger model may undermine assumptions](https://openai.com/index/openai-safety-cases-update) that were well supported for its predecessors, including assumptions about monitoring.

## What it costs

OpenAI reports that the rollout came [at a significant cost to the speed of its research](https://openai.com/index/openai-safety-cases-update). Early on, researchers sometimes waited for several approvals before running a single experiment. Reviewing a new case can take weeks, depending on the complexity of the workload. The fleet pause lasted from September 10 to October 20, and OpenAI says the temporary restrictions may have been more conservative than strictly necessary.

This page suggests skipping the gate where the review queue costs more than the worst run could, for example a read-only agent with no network access. Narrow [blast-radius limits](blast-radius-containment.md) may cover that case without a document.

## Example

OpenAI's case for one frontier reinforcement learning training run, on an unreleased model it calls Internal Model 2, set [rules for the run in advance](https://openai.com/index/openai-safety-cases-update):

- An unresolved alert of the highest severity had to pause model output automatically within 30 minutes, unless an authorized reviewer determined in that time that continuing was safe.
- Model output also had to stop if the monitoring system could not confirm that it was working.
- A checkpoint that clearly beat the earlier models used to test containment, on cybersecurity evaluations, required repeating those tests, once it passed alignment evaluations and the test setup was approved.

The 30-minute window belongs to that run. Across its main frontier reinforcement learning and post-training runs, OpenAI documented [at least 41 pauses in model output](https://openai.com/index/openai-safety-cases-update) from September through November 2026. Failures of monitoring or other controls caused 33, and seven investigations into model behavior accounted for the other eight.

## Key Takeaways

- Wire the approval check into whatever launches agent jobs, so an uncovered job fails at submission.
- List the changes that void an approval, such as a new model, a new tool, or a much larger agent count.
- Write stop conditions before the run, including what happens when the monitor itself is down.
- Budget review time in the schedule; at OpenAI, reviewing a complex new case can take weeks.

## Related

- [Enforced Versus Advisory Controls in LLM-Native IDEs](enforced-versus-advisory-controls.md) — why the check belongs in the runtime
- [Enterprise Agent Hardening: Governance, Observability, and Reproducibility](enterprise-agent-hardening.md) — production gates that a safety case can sit in front of
- [Fail-Closed Remote Settings Enforcement](fail-closed-remote-settings-enforcement.md) — the same refuse-to-start rule applied to agent policy
- [Blast Radius Containment: Least Privilege for AI Agents](blast-radius-containment.md) — the permissions a case's containment answer rests on
- [Agent Network Egress Policy](agent-network-egress-policy.md) — the reachable-domain list behind the containment row
