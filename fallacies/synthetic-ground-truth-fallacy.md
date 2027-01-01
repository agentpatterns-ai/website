---
title: "The Synthetic Ground Truth Fallacy in Agent Evaluation"
term: "Synthetic Ground Truth Fallacy"
description: "AI-generated artifacts reflect model priors, not ground truth. Using them for verification or training creates feedback loops that compound errors."
tags:
  - testing-verification
  - evals
  - human-factors
  - tool-agnostic
  - fallacies
aliases:
  - "model collapse from synthetic data"
  - "synthetic data feedback loop"
last_reviewed: 2026-06-13
maturity: established
---

# The Synthetic Ground Truth Fallacy

> AI-generated artifacts reflect the model's statistical priors, not ground truth. Treating them as equivalent to human-verified artifacts introduces feedback loops that compound errors.

Canonical web edition: https://agentpatterns.ai/fallacies/synthetic-ground-truth-fallacy/ · CC BY 4.0

## The fallacy

Teams use AI to generate tests, evals, documentation, or training examples and [treat the outputs as interchangeable](../patterns/anti-patterns/trust-without-verify.md) with human-verified artifacts. The reasoning: AI is fast and the outputs look correct, so accepting them as ground truth saves time.

But the outputs look correct because the model generates plausible outputs, not verified ones. They measure what the model finds likely, not what is true.

## Why it fails

### Feedback loops degrade over generations

When AI-generated artifacts feed back into training, evaluation, or quality gates, distributional shift compounds across each cycle. "The Curse of Recursion" documented this in OPT-125m: by generation 9, outputs degraded from coherent English to fragmented, repetitive text — the model's distribution had drifted far from the original. [Source: [The Curse of Recursion: Training on Generated Data Makes Models Forget](https://arxiv.org/abs/2305.17493)]

Smaller-scale versions of this loop appear in daily coding agent workflows:

- AI-generated test suites pass when the implementation matches the model's expectations, not when it is correct
- AI-generated evals score plausibility, not actual quality
- Fine-tuning datasets from AI completions amplify existing biases without introducing corrective signal

### Eval scores are not self-validating

Anthropic's multi-agent research documentation notes that "people testing agents find edge cases that evals miss" and recommends you "[c]alibrate against humans: Frequently compare LLM judge outputs against expert human judgment." [Source: [Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system)]

Broken graders compound the problem. In the CORE-Bench case, rigid string-match grading penalized correct answers — "96.12" failed against the expected "96.124991" — and scores jumped from 42% to 95% after the graders were fixed. Treating unvalidated evaluation infrastructure as ground truth produces a pass rate that reflects a broken grader, not agent capability. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

### Environmental feedback is the correct ground truth

Anthropic's agent design guidance recommends that agents gain "ground truth from the environment at each step (such as tool call results or code execution)" rather than from AI-generated assessments. [Source: [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)]

The agentic handbook anchors reflection loops to "objective signals: tests, lints, schema validation, compilation, eval rubric" and notes explicitly that "self-critique without objective checks is also brittle — models can rationalize." [Source: [The Agentic AI Handbook](https://www.nibzard.com/agentic-handbook)]

## The scope of the problem

| Artifact | Synthetic ground truth risk |
|----------|----------------------------|
| Test suite | Tests pass when code matches model priors, not when code is correct |
| Eval rubric | Scores plausibility; misses edge cases humans catch |
| Documentation | Reflects what the model predicts the docs say, not what the system does |
| Training data | Amplifies distributional biases; degrades model over generations |
| PR description | Summarizes what the model finds salient, not the actual review criteria |

## Example

A team building a coding agent uses Claude to generate an eval suite covering 50 representative tasks. The evals look thorough. The team ships based on a 90% pass rate.

Six months later, users report failures on tasks that the evals do not cover. Post-mortem reveals the 50 eval tasks reflected the model's idea of "representative coding problems" — skewed toward patterns common in its training data, under-representing the team's actual workload.

The evals measured what the model found plausible. They never measured what the users needed.

The fix: seed evals from real production failures and user-reported bugs, then calibrate LLM judge scores against human expert review before using them as a quality gate.

## When this backfires

The fallacy is over-applying the rule. Synthetic and AI-generated artifacts are legitimate inputs when used as starting points feeding [incremental verification](../verification/incremental-verification.md), not ground truth.

- Bootstrapping test coverage: AI-generated test stubs seeded from real code paths help — the risk is trusting pass/fail rates before humans verify the stubs reflect correct behavior
- Data augmentation: synthetic examples improve coverage of rare cases when added to a dataset with real-world grounding — the fallacy fires only when synthetic data replaces real data
- Eval templating: LLM-generated rubrics reduce scaffolding work; see [LLM-as-Judge Evaluation](../workflows/llm-as-judge-evaluation.md) for calibrating them against human judgment before treating them as validated artifacts
- Short feedback loops: an agent checking its output against a compiler or test runner uses environmental ground truth — the fallacy is AI-on-AI assessment, not a deterministic-signal loop

The pattern to avoid: AI generates an artifact, AI judges it, and the score is accepted without external grounding. Human review, test execution, or real user behavior each breaks that circularity.

## Key Takeaways

- AI-generated artifacts measure model priors, not correctness — using them as ground truth introduces feedback loops
- LLM-as-judge eval scores require regular calibration against human judgment to remain valid
- Broken graders produce misleading scores that look authoritative — validate evaluation infrastructure before trusting its output
- Ground truth comes from the environment: test execution, user behavior, deterministic validators — not model self-assessment
- The fallacy generates multiple downstream anti-patterns: reward hacking, documentation drift, training data contamination

## Related

- [Anti-Reward-Hacking: Rubrics That Resist Gaming](../verification/anti-reward-hacking.md)
- [Incremental Verification](../verification/incremental-verification.md)
- [LLM-as-Judge Evaluation](../workflows/llm-as-judge-evaluation.md)
- [Trust Without Verify](../patterns/anti-patterns/trust-without-verify.md)
- [The AI Knowledge Generation Fallacy](ai-knowledge-generation-fallacy.md)
- [Chain-of-Thought Reasoning Fallacy](chain-of-thought-reasoning-fallacy.md)
- [The Consistent Capability Fallacy](consistent-capability-fallacy.md)
- [LLM Comprehension Fallacy](llm-comprehension-fallacy.md)
