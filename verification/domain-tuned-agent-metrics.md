---
title: "Domain-Tuned Agent Metrics: Fixed Checks Calibrated on Caught Failures"
term: "Domain-Tuned Agent Metrics"
description: "Pair a generic rater with fixed checks for your agent's own rules, and calibrate each check on failures caught and passes kept. One vendor tutorial backs the figures."
tags:
  - evals
  - testing-verification
  - tool-agnostic
aliases:
  - domain-specific eval metrics
  - custom agent graders
  - caught and kept calibration
last_reviewed: 2026-12-16
maturity: emerging
---

# Domain-Tuned Agent Metrics: Fixed Checks Calibrated on Caught Failures

> Pair a generic rater with fixed checks written for your agent's own rules, and calibrate each check on failures caught and passes kept.

Canonical web edition: https://agentpatterns.ai/verification/domain-tuned-agent-metrics/ · CC BY 4.0

A generic rater is useful for triage. Add domain-tuned checks when you need a score change to mean the agent changed.

The evidence is thin, so read every figure below as an illustration. All of them come from one vendor tutorial on one sample agent (travel-concierge, from the Agent Development Kit samples). The grading and calibration figures use 24 simulated sessions. The before-and-after pass rates use separate simulated runs over 13 scenarios. The payment rubric was calibrated on 2 true failures among 19 dev sessions, and the authors labeled the sessions themselves. The post calls its own hill-climb sample small. [Source: [Google, Tuning evaluation metrics to your agent's domain](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)]

## What a generic rater misses

Google's built-in rater writes a new checklist from each conversation and the agent's instructions. With no setup, three runs caught 13 to 18 of the 19 broken sessions, including all 8 mid-booking crashes. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)] That is useful triage. The same sessions showed four gaps.

| Gap | What happened |
|-----|---------------|
| Task rule | The prompt says to combine a round trip into one reservation. In 7 of the 20 sessions that booked flights, the agent split them. Across 21 gradings the rater flagged the split once. |
| Business constraint | The agent refused "reserve now, pay later" although its tool allows it. In one of three runs, the rater's own rubric accepted the refusal. |
| Valid edge case | Every charge was declined and the agent reported it plainly. Nothing was booked, so the rater failed the session in all three runs. |
| Run-to-run variance | The rater wrote new rubrics every run. Across three identical runs, 7 of the 24 sessions changed verdict. |

[Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)]

## Pick the simplest grader for each check

Google's second principle is to use the simplest grader that fits each check. Python covers rules you can read from the trace. Fixed yes/no rubrics cover judgment rules that hold in every session. A two-step judge, which writes a checklist for the conversation first, fits conversations that each have their own goal. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)] Anthropic recommends: "deterministic graders where possible, LLM graders where necessary or for additional flexibility, and using human graders judiciously for additional validation." [Source: [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Calibrate on failures caught and passes kept

Overall agreement hides the cost of rare failures. Google's arithmetic: "if only 2 of 20 sessions fail, a judge that passes all 20 still agrees with your labels 90% of the time while missing both failures." It adds that labels should come from a domain or subject-matter expert, not another model. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)] Anthropic's related advice is to build balanced problem sets, because "One-sided evals create one-sided optimization." [Source: [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

Rerun the metric unchanged before you edit it. Google's rerun "missed the exact same session, so the gap was in the rubric, not the judge." [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)] Its three versions of one payment rubric, on 19 dev sessions with 2 true failures:

| Version | Failures caught | Passes kept |
|---------|-----------------|-------------|
| v1 | 1 of 2 | 17 of 17 |
| v2 | 2 of 2 | 15 of 17 |
| v3 | 2 of 2 | 17 of 17 |

[Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)]

v1 agreed on 18 of 19 sessions while missing a failure. After v3, Google graded 5 held-back sessions once with the final rubrics (4 broken, 1 clean), and all 20 grades across the four metrics matched its labels. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)] Five sessions from the same simulated trip are a weak guard against fitting the dev set.

## Keep the checks separate

Google edited the agent's prompt four times and ran 13 simulated-user scenarios three times each before and after. Runs passing every check rose from 8 of 38 to 28 of 39 (21% to 72%). The post reads the overall jump as evidence the edits helped and the per-bug bars as directional.

Separate checks showed what a blended score would hide. On the reserve-now-pay-later scenario, the old agent passed the flight-combining check only because it mostly refused to reserve anything. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)]

## Keep the checks current

Metrics calibrated on 24 sessions are "v1 of your checkout spec, not the whole suite," in Google's words. In one clean session, the traveler said "no need to check with me" and the agent skipped a confirmation its prompt requires. The four tuned checks passed it and the built-in rater flagged it in all three runs, so Google advises running a built-in rater alongside the fixed checks. Re-run the workflow when a grade is disputed, capabilities expand, or live traffic shows a new failure. Re-grade labeled traces before switching judge models, so a judge change does not read as an agent regression. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)]

## Why it works

Google's built-in rater writes new rubrics on every run, so no session got the same set of rubrics twice. A fixed rubric or a Python check gives every session the same test. Google measured verdict flips falling from 7 sessions to 1 on the same 24 once fixed checks replaced regenerated ones. Two of the four checks were Python, and the two judge-based checks took a three-sample majority vote. [Source: [Google](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)] That is an observed result, not a controlled experiment. Anthropic's guidance that LLM judges "should be closely calibrated with human experts" supports the labeling step. [Source: [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## When this backfires

- Few failures. With 2 payment failures in 19 sessions, one rubric edit moves the catch rate by 50 points, so the calibration says little.
- No domain expert. Labels must come from one, not another model.
- Labeling cost. Google's flow has a human mark every dev-set grade, and the post gives no labeling-effort figure. Anthropic writes: "Once the system is robust, it's sufficient to use human review only occasionally." [Source: [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]
- A different goal in every conversation. Fixed rubrics fit rules that hold in every session, and the post recommends a two-step judge that writes a checklist for each conversation.
- Tuning to the dev set. A rubric revised twice against 19 sessions can fit those sessions.
- Optimizing against the check. An agent can pass by avoiding the behavior the check tests, as the old agent did by mostly refusing to reserve anything.
- A repeatable judge can still be wrong. Low run-to-run variance does not prove the metric is valid. See [Judge Agreement Is Not Correctness](judge-agreement-is-not-correctness.md).

## Key Takeaways

- Use a generic rater to triage and fixed checks to hill-climb. Keep both running.
- Use the simplest grader that fits each check: Python for rules in the trace, a fixed yes/no rubric for judgment rules that hold in every session, a two-step judge when each conversation has its own goal.
- Report failures caught and passes kept as two numbers, and rerun unchanged before editing a rubric.
- Hold back labeled sessions, and treat a handful of them as weak evidence.
- Re-grade labeled traces before switching judge models.

## Related

- [Agent-Driven Eval Flywheel: Prove a Fix Generalizes](agent-driven-eval-flywheel.md) — the improvement loop that runs on metrics like these
- [Evaluator Templates: Portable Primitives for Agent Eval Suites](evaluator-templates.md) — which judge questions carry across domains and which need custom checks
- [Meta-Evaluate the LLM Judge Before Trusting Rubric Verdicts](meta-evaluate-llm-judge-rubric-verification.md) — measuring a judge's error rate against human labels
- [Judge Agreement Is Not Correctness in AI Agent Evals](judge-agreement-is-not-correctness.md) — why a self-consistent judge can still be wrong
- [Human-Review-Driven Curation of Golden Eval Datasets](human-review-golden-dataset-curation.md) — the human labeling loop behind a golden set
- [SME-Defined, Engineer-Built Agent Evals](sme-defined-engineer-built-evals.md) — who defines good behavior and who builds the evaluator
- [Deciding an Agent Upgrade on a Frozen Judge's Verdict](../patterns/anti-patterns/frozen-judge-release-decisions.md) — why a calibration may not carry across agent versions
