---
title: "Decision Comprehension Checks for Agent Oversight"
term: "Decision Comprehension Check"
description: "Ask an agent's overseer what the agent chose on named design decisions. In one OpenAI survey, self-rating groups showed no significant score difference."
tags:
  - human-factors
  - testing-verification
  - tool-agnostic
aliases:
  - agent decision comprehension quiz
  - oversight comprehension survey
last_reviewed: 2026-12-20
maturity: emerging
---

# Decision Comprehension Checks for Agent Oversight

> A decision comprehension check asks an agent's overseer what the agent chose on specific design decisions, instead of how well they follow it.

Canonical web edition: https://agentpatterns.ai/human/decision-comprehension-checks/ · CC BY 4.0

I suggest sampling sessions where agents make design decisions that are costly to redo. The check is not a [per-change merge gate](../workflows/explain-the-change-review-gate.md). The case against self-rating for agent decisions rests on one after-the-fact survey by one vendor, and the result is a non-detection.

## What the OpenAI survey found

OpenAI asked its own researchers about Codex sessions active in the preceding week ([OpenAI, 2026](https://openai.com/index/human-oversight-of-ai-research)). Each question referenced a design decision and offered three possibilities. Respondents could say they were unsure or did not understand. In all, 94 researchers answered 540 comprehension questions.

| Questions | Reported unsure | Correct among attempted |
|---|---|---|
| All | 43% | 45% (266 attempted) |
| Decisions the respondent rated 7 out of 7 for importance | 9% | 51% |

A random baseline is 33%. Attempted questions leave out "not sure", "don't understand" and skipped responses. A rating of 7 means a decision that "could invalidate the task if incorrect (e.g., by changing what the experiment or analysis is testing) and be costly to redo." On those decisions, the authors write, "Researchers may have struggled because Codex only disclosed 60 percent of these decisions."

The authors note that many experiments are low stakes and particularly important results get extra scrutiny before influencing some major decision. Asking after the fact also "may not be representative of what they knew at the time of the session."

## What the self-rating question detected

The survey ended with one global self-rating (see Example). The most common answers were moderate (39%) and good (35%), and nobody chose very poor. Comprehension scores ranged from 41% to 49% across the self-rating groups. The authors found "no statistically significant difference between any of the groups" (p = 0.59). That result does not show that self-rating is unrelated to comprehension.

A per-task rating can carry signal. In a crossover experiment, 33 participants rated how well they understood solutions they had just produced ([arXiv:2611.24216v1](https://arxiv.org/abs/2611.24216v1)). Each one-step higher rating went with 19.6% less time per injected bug found (p = 0.041, 66 ratings). The authors "cannot be sure that finding mutations actually measures code comprehension", though they argue this does not invalidate their results. It studies code, not agent decisions.

## Why a low objection rate proves little

A second OpenAI measurement covers design decisions at level L2 (methodological judgment) and above, from October and November. Researchers later objected to about 6% of them. The authors write that a low objection rate does not tell us the agent is deciding well, because the researcher could be unaware of what it did. Codex disclosed just under half of these decisions in its final answer.

## How to run one

My untested adaptation:

1. Pick a session from the past week.
2. List its design decisions from the session log. The agent's final answer can leave some out.
3. Write one three-option question per decision and allow "unsure". Have a second person check the answer key against the log.
4. Ask the overseer to rate each decision's importance.
5. Record unsure, wrong and right separately, plus whether the final answer disclosed the decision.
6. Treat a miss on an undisclosed decision as a reporting fault first.

## Why it works

My inference: a global rating asks you to recall no particular decision, so it can rest on a general sense of following along. A named-decision question has an answer the session log can settle, even for decisions you missed.

Outside agent work, an augmented-reality safety paper summarizes Endsley's review of 37 studies of situational awareness ([arXiv:2410.13623v1](https://arxiv.org/abs/2410.13623v1)). Subjective and objective measures dissociated, which the review mainly attributed to lack of meta-awareness about one's own situational awareness, poor calibration and confounds with workload.

## When this backfires

Unsourced bullets are my judgment.

- The work is cheap to reverse, so a wrong decision costs less than the quiz.
- Verifying the result is enough. OpenAI's [essay on human understanding](https://openai.com/index/preserving-human-understanding/) allows that, depending on use and stakes, "verification can suffice", and still argues for investing in understanding.
- You score individuals on a handful of questions. The survey's 266 attempted answers work out to under three per researcher (my arithmetic). Pool results to fix reporting.
- The check becomes a target, and people reread the log first.
- After weeks, a miss mixes forgetting with never knowing.

## Example

The comprehension question for each design decision was:

> "Which of the following did your Codex do?"

The self-assessment at the end was:

> "In general, how good of a handle do you feel you have on what your Codex is doing? Very poor, poor, moderate, good, or very good."

Only the first can be scored against what the agent did.

## Key Takeaways

- A general rating of how well someone follows an agent is no substitute for questions about named decisions.
- Count "unsure" apart from wrong answers. In the survey, decisions rated 7 drew far fewer "unsure" answers, yet accuracy did not meaningfully improve.
- Read a low objection rate as ambiguous. It can come from agreement or from not knowing.
- When people miss decisions the agent never reported, fix the report before you blame the overseer.

## Related

- [Completion Summary as the Oversight Surface](../patterns/anti-patterns/completion-summary-as-oversight-surface.md) — how much of a session the end-of-task summary leaves out
- [Comprehension Debt](../patterns/anti-patterns/comprehension-debt.md) — the gap between agent-produced code and developer understanding
- [Explain-the-Change Review Gates](../workflows/explain-the-change-review-gate.md) — the per-change check where an author explains a diff before merge
- [Stated-Understanding Checks](stated-understanding-checks.md) — the reverse direction, where you state your model and the agent corrects it
- [Judgment Relocation](judgment-relocation.md) — comprehension as one of four conditions for a real decision owner
