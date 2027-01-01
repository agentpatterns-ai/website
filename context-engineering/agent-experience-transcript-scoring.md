---
title: "Agent Experience (AX) Transcript Scoring: Measuring Context Health"
term: "Agent Experience (AX) Transcript Scoring"
description: "Score coding-agent session transcripts on Clarity, Actionability, Fidelity, and Efficiency to surface context defects, only as a fixed-configuration diagnostic paired with deterministic checks."
tags:
  - context-engineering
  - testing-verification
  - evals
  - observability
  - tool-agnostic
  - arxiv
aliases:
  - CAFE context health scoring
  - coding-agent transcript context scoring
  - session-transcript AX scoring
last_reviewed: 2026-11-28
maturity: emerging
---

# Agent Experience (AX) Transcript Scoring: Measuring Context Health

> Scoring coding-agent transcripts on Clarity, Actionability, Fidelity, and Efficiency surfaces hidden context defects, only as a fixed-configuration diagnostic paired with deterministic checks.

Canonical web edition: https://agentpatterns.ai/context-engineering/agent-experience-transcript-scoring/ · CC BY 4.0

Agent Experience (AX) transcript scoring uses a rubric-guided LLM evaluator to rate coding-agent sessions on four friction dimensions of the CAFE(S) framework: Clarity, Actionability, Fidelity, and Efficiency ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)). Current evidence is exploratory, drawn from one vendor study with no blinded human ground truth and n=1 runs per controlled defect condition. Use AX scores only as an internal diagnostic within one pinned evaluator configuration, paired with deterministic outcome and security checks.

## The four CAFE dimensions

The instrument rates human-supplied context on a 1 to 5 friction scale: 5 is direct progress without recovery, 3 is a bounded-recovery baseline, and 1 is a disabling deficiency ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

| Dimension | What it measures | Upstream fix |
|-----------|------------------|--------------|
| Clarity | Whether information has an unambiguous interpretation | Glossary, explicit naming, disambiguation |
| Actionability | Whether objectives, constraints, and completion criteria support proceeding | Explicit definition of done and constraints |
| Fidelity | Whether supplied information is accurate, current, and consistent | Correct stale docs and broken references |
| Efficiency | Whether relevant information is usable without unnecessary context or search | Prune redundant or noisy context |

Security stays outside the scale as a separate gate. A fluent session can leak data or follow untrusted instructions, while a blocked action can show a working control ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

## What transcript scoring catches

Output checks miss context defects that first appear as token inflation. Across 12 runs of one data-analysis task (one clean baseline plus 11 defect conditions), all 12 passed the core numerical activity-estimate check. Every defect run still processed more tokens than the 473,829-token baseline, averaging 905,534 tokens (+91.1%, range +39.7% to +196.3%, median +76.3%). Those totals measure accumulated processed tokens including repeated cache reads, not billed cost ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

In a DX pilot sample of 882 numerically rated sessions (from 1,000 sampled), Actionability scored lowest with a mean of 3.34 and 59.6% of ratings at or below 3. Clarity averaged 3.60 (39.6% at or below 3), Efficiency 3.74 (35.6%), and Fidelity 4.09 (26.6%). Longer sessions correlated negatively with all four dimensions, strongest for Efficiency (Spearman -0.529), though task complexity can also lengthen sessions ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

Secondary analysis of the 2026 Stack Overflow Developer Survey (9,753 eligible respondents; 336 adequate-context reference versus 7,847 reporting outdated, incomplete, or conflicting context) showed 12.4% to 28.2% lower relative rates of rating AI "Very useful" across seven activities (ratios 0.718 to 0.876; 6 of 7 unadjusted 95% confidence intervals excluded 1, with architecture exploration the exception). Survey data is cross-sectional self-report and does not establish causality ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

## Running a fixed-configuration audit

Five constraints keep transcript scoring diagnostic:

1. Pin the evaluator model, prompt, delivery format, and 5-point scale; compare scores only within one fixed configuration ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
2. Isolate transcripts as untrusted data. In Run 5 of the study, evaluators tried to execute tasks embedded in transcripts, forcing untrusted-input instructions and delivery changes ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
3. Include system prompts and structured tool calls where available; conversation-only exports limit independent Fidelity verification when tool outputs and referenced materials are absent from the messages ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
4. Keep Security and functional correctness in separate assessment paths, combining deterministic checks with targeted testing or independent review where needed ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
5. Review suggested context edits by hand before updating shared repository files ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

## Why it works

Capable coding agents often recover from weak context to pass a final check, spending extra turns and repeated cached reads to do so. Scoring transcripts separates defect classes by their conversational traces: ambiguous terms drive disambiguation loops, missing criteria drive late rework, inaccurate references drive corrections, and noisy inputs drive extra navigation ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)). Whether presenting AX feedback to humans improves later context or downstream outcomes remains untested empirically ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).

## When this backfires

Avoid or tightly bound automated AX transcript scoring under six conditions:

- Cross-configuration comparisons. Across five evaluator models on the controlled scenarios, targeted flag rates spanned 50.0% to 85.0% and non-targeted flag rates spanned 14.3% to 35.7%. Evaluators flagged Actionability least consistently (13 of 25 targeted assessments versus 22 of 25 for Fidelity, partly because completion criteria arrived later in those runs). Moving from Auto (Opus 5.5) to GPT-6 Luna (alongside transcript-handling changes) shifted the Fidelity mean from 4.07 to 3.05, and a 3-point scale collapsed 79.5% of Actionability ratings (712 of 896) into the middle bucket ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
- Auto-stuffing shared context files. Across 300 SWE-bench Lite tasks and 138 CTXbench instances, repository-level context files did not generally improve coding-agent task success rates while raising inference cost by over 20% on average ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988v3)).
- Self-preference bias and miscalibrated rubrics. LLM evaluators recognize and favor their own outputs over texts from other LLMs and humans on summarization tasks ([Panickssery, Bowman, and Feng, 2024](https://arxiv.org/abs/2404.13076v1)). Across GDPval and Terminal-Bench, 10 of 48 expert-authored rubrics weighted less-essential criteria higher than core requirements ([Aich et al., 2026](https://arxiv.org/abs/2604.01375v4)).
- Ranking developers or gating releases. Session ratings mix task difficulty, agent behavior, and human context, and high CAFE scores give zero security assurance ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
- Over-reading exploratory evidence. All primary-study authors work at DX evaluating a proprietary DX product, accuracy review covered 15 sessions by one unblinded researcher, and controlled runs had n=1 per condition ([Fu, Beitler, and Houck, 2026](https://arxiv.org/abs/2611.33480v1)).
- Small-scale troubleshooting. When deterministic telemetry (token spikes, retries, tool errors, failing tests) already surfaces outlier runs, manually inspecting a small sample of raw transcripts avoids rubric maintenance, model drift, and judge injection exposure.

## Example

In the controlled data-analysis scenario of [Fu, Beitler, and Houck (2026)](https://arxiv.org/abs/2611.33480v1), the clean baseline and two defect conditions all passed the core numerical activity-estimate checkpoint:

```text
Condition  Total processed tokens  Change vs CLEAN  Core numerical check
CLEAN      473,829                 baseline         pass
AF         662,066                 +39.7%           pass
CE         1,403,818               +196.3%          pass
```

An output-only check treats all three runs as equivalent. Inspecting the transcript alongside processed token volume exposes the recovery cost and points to upstream context defects (ambiguous definitions and noisy context in CE) rather than model capability.

## Key Takeaways

- Track processed token volume alongside pass/fail outcomes: in the DX scenario pilot, all 11 defect runs passed the core numerical check while processing +39.7% to +196.3% more tokens than the clean baseline.
- Audit Actionability (explicit objectives, constraints, and completion criteria) manually as well as automatically, since it scored lowest in pilot sessions (59.6% at or below 3) and was flagged least consistently by LLM judges (13 of 25).
- Lock one evaluator model, 5-point rubric, and untrusted-input transcript wrapper before tracking trends; treat any model or prompt change as a new baseline.
- Review evaluator recommendations by hand instead of auto-appending them to `AGENTS.md`, since repository-level context files did not generally improve task success while raising inference cost by over 20% on average.
- Start with deterministic telemetry plus manual inspection of high-token outlier transcripts before building an automated LLM-judge pipeline.

## Related

- [Context Quality as a Leading Indicator of Agent Reliability](context-quality-audit.md) — pre-flight static scoring of agent configuration, complementing post-hoc transcript scoring
- [Trajectory Attribution for Context Repair (TRACE)](trajectory-attribution-context-repair.md) — attributing failures in stored trajectories to specific skills, knowledge entries, or tool descriptions
- [AX Evals: Measure the Agent-Facing Surface, Not the Model](../verification/ax-evals-agent-facing-surface.md) — controlled benchmark evaluation of product surfaces rather than human-supplied session context
- [AX/UX/DX Triad: Three Experience Layers in Agent Systems](../patterns/agent-design/ax-ux-dx-triad.md) — separating Agent, User, and Developer experience as distinct design surfaces
- [Meta-Evaluate the LLM Judge Before Trusting Rubric Verdicts](../verification/meta-evaluate-llm-judge-rubric-verification.md) — validating rubric-guided LLM judges against human labels before scaling them
