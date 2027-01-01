---
title: "Price Auto-Skipped Approvals in False Negatives"
term: "Approval Savings Versus False Negatives"
description: "On one production log, the strongest of nine LLM guardrails skipped 33.2% of approvals and let through 13.1% of declined requests. Measure that curve on your own log."
tags:
  - agent-design
  - human-factors
  - tool-agnostic
  - arxiv
aliases:
  - approval savings trade-off
  - guardrail approval-skipping curve
  - false negative budget for approvals
last_reviewed: 2026-12-16
maturity: emerging
---

# Price Auto-Skipped Approvals in False Negatives

> On one production log, LLM guardrails saved almost no approvals unless they let declined requests through; measure that trade on your own log.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/approval-savings-false-negative-tradeoff/ · CC BY 4.0

One study replayed 1,540 human approval decisions from a single organization's agent platform through nine LLM guardrails. Asked to block or allow, Claude Sonnet 4.6 skipped 33.2% of approvals and let through 13.1% of the requests that humans had declined ([How Many Human Approvals Can an LLM Guardrail Save?](https://arxiv.org/abs/2612.21585v1)). On this log, at the threshold that let through no declined request, every model held at least 98.8% of requests ([arXiv 2612.21585v1](https://arxiv.org/abs/2612.21585v1)).

## Conditions on the result

- One organization and one business domain: ad delivery, product settings, and client reports. The log covers 85 days, 13 users, and 24 task types. The authors do not know whether other organizations or domains would show the same results ([arXiv 2612.21585v1](https://arxiv.org/abs/2612.21585v1)).
- The labels are human decisions, not safety ground truth. A request where the human approved only some operations counts as executed, which the authors say favors the guardrail.
- A false negative holds by assumption: the study assumes a request the guardrail lets through would run without approval.
- All nine models received one prompt per answer format. It asked the guardrail to block changes that are hard to undo, communication with people outside the system, and operations beyond the task.

## What the curve looks like

These rows are Claude Sonnet 4.6 on the full log ([arXiv 2612.21585v1](https://arxiv.org/abs/2612.21585v1)).

| Setting | Approvals saved | False negative rate |
|---|---|---|
| Risk score, threshold with no false negatives | 0% | 0% |
| Risk score, threshold 3 | 11.9% | 3.0% |
| Block or allow answer (same curve) | 33.2% | 13.1% |
| Risk score, threshold 8 | 58.3% | 26.6% |

Across the nine models, block or allow false negative rates ran from 0.6% to 27.5%, and Gemma 3 12B reached 0.6% while holding 98.8% of requests. On risk scores, four of nine models had an AUC below 0.5, and only Sonnet 4.6 (0.73) and Opus 4.6 (0.67) clearly beat chance.

## How to price it on your own log

1. Log every approval request with its task type and the human decision. The study counts a revision request as declined.
2. Replay the log through the guardrail with the prompt you plan to deploy. Count each request it lets through as a saved approval, and each declined one among them as a false negative.
3. Ask for a risk score and sweep the threshold, as the study does from 0 to 11. Plot saved approvals against false negative rate and pick the point. The authors call that choice an operational decision, so name its owner.
4. Split the results by task type. Read the largest group of approved requests the guardrail held.
5. Sample read-only calls and report how many it holds.

## Example

Apply the Sonnet 4.6 block or allow point to the study's log. The 33.2% of 1,540 requests is about 511 skipped approvals. The 13.1% of 335 declined requests is about 44 that the guardrail lets run unreviewed. The paper reports the rates, not these counts. The decision is whether 511 saved reviews justify 44 unreviewed declines, given what one costs you.

## Why it works

The share of declined requests ranged from 2% to 89% across tasks: humans executed 96.8% of daily client reports and declined 88.6% of ad-copy improvement proposals. The prompt told Sonnet 4.6 to block communication with people outside the system. Under block or allow it held 84.2% of the 417 daily reports that humans sent, and those reports made up 47.6% of the approved requests it held. Under the risk score their mean was 7.3, against 7.6 for rejected requests ([arXiv 2612.21585v1](https://arxiv.org/abs/2612.21585v1)). The authors say their logs cannot identify the causes of divergence, so this reading is untested.

## When this backfires

- A declined request can be costly or irreversible. Even 11.9% saved at a 3.0% false negative rate lets some declined requests run, and the study cannot say what one costs.
- Routine external communication dominates your volume. Sonnet 4.6 held 84.2% of the daily reports that humans sent.
- You use a weak ranker. A model with an AUC below 0.5 ranks declined requests worse than chance.
- You tune a risk score to zero false negatives. Three models then held 96% or more of read-only calls, which can cost reviewers more effort than the side-effect policy ([arXiv 2612.21585v1](https://arxiv.org/abs/2612.21585v1)).
- Test a standing allow rule for tasks that humans nearly always approve against the guardrail on your own log. Humans executed 96.8% of the daily client reports.

## Key Takeaways

- Quote the price as a pair, approvals saved and false negative rate, and name the model, prompt, and log behind it.
- Do not reuse 33.2% and 13.1% as your numbers. They come from one organization's task mix and one prompt.
- A low false negative rate proves little alone. Read the share of requests held beside it.
- The largest approved-but-held group on your log is the first candidate for a task-level rule.
- Track read-only false positives, or a low false negative setting can add review load.

## Related

- [Classifier-Gated Auto-Permission for Cloud-IDE Coding Agents](classifier-gated-auto-permission.md) — vendor classifier rates on real and adversarial traffic, and the design choices behind the gate
- [Approval Gate Granularity in Agent Pipelines](approval-gate-granularity.md) — bundling approvals removes decisions, where batching the queue does not
- [Ask-Everything Permission Policies Protect Less than Per-Action Approval](../anti-patterns/ask-everything-permission-policies.md) — standing allow, ask, and never rules compared with per-action approval
- [Calibrated Deciders for In-Loop Agent Decisions](calibrated-deciders-in-loop-decisions.md) — when a small model's score can carry a threshold
- [Managing Cognitive Load and AI Fatigue for Sustainable Agent Use](../../human/cognitive-load-ai-fatigue.md) — the reviewer load that skipped approvals aim to cut
