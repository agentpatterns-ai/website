---
title: "SME-Defined, Engineer-Built Agent Evals"
term: "SME-Defined, Engineer-Built Evals"
description: "Subject-matter experts define good agent behavior and engineers build the evaluators. Capture feedback from review edits, trace signals, and annotation."
tags:
  - testing-verification
  - evals
  - tool-agnostic
  - human-factors
aliases:
  - Citizen Evaluator
  - subject-matter expert evals
last_reviewed: 2026-12-27
maturity: emerging
---

# SME-Defined, Engineer-Built Agent Evals

> Let subject-matter experts define good agent behavior, have engineers build the evaluators, and keep the experts grading.

Canonical web edition: https://agentpatterns.ai/verification/sme-defined-engineer-built-evals/ · CC BY 4.0

Use this split when the person who can judge an output is not on the engineering team and will keep grading after the first definition. LangChain calls that person the Citizen Evaluator. It writes that the best agent evals come from subject-matter experts (SMEs) who know what good looks like and "build them alongside engineers" ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)). LangChain sells annotation tooling, and its post gives no quality figures for the split.

## Who does what

LangChain asks for a clear split: "SMEs define what good looks like and engineers turn those definitions into evaluators and datasets" ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)).

| Role | Owns |
|------|------|
| Subject-matter expert | Documentation and boundaries showing good and bad behavior, then feedback on examples |
| Engineer | Evaluators (code, LLM judge, or classifier) and datasets |

The handoff is a loop. Shankar et al. asked nine industry practitioners with LLM experience to grade outputs while building evaluators, and found that criteria shift during grading: "it is impossible to completely determine evaluation criteria prior to human judging of LLM outputs" ([Shankar et al., v1](https://arxiv.org/abs/2404.12272v1)). The study did not test a split between domain experts and engineers. Plan for the expert's definition to change, and keep sending them real outputs to grade.

```mermaid
flowchart LR
    A[Expert defines<br>good and bad] --> B[Engineer builds<br>examples and evaluators]
    B --> C[Expert grades<br>examples]
    C --> A
```

Anthropic reports a related split from its own practice. Dedicated evals teams own the core infrastructure, while domain experts and product teams contribute most eval tasks and run the evaluations ([Anthropic, Demystifying evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

## Three feedback sources

Each source answers a different question, and each can mislead.

| Source | What it tells you | Where it falls short |
|--------|-------------------|----------------------|
| Edits at a review gate | What the reviewer changed in a real draft | A change can be taste rather than a fix |
| Trace signals | Which runs to open | A behavior is not a grade |
| Hand annotation | The expert's judgment where no review gate records it | Can be slow and inefficient |

### Edits at a review gate

LangChain's GTM Agent supports its sales team. Agent-written responses to prospects are gated by human review, and edits to a draft are captured as feedback "without introducing additional latency or steps for the rep" ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)).

Do not label every edit a failure. A user may edit to fit their own preferences as well as to correct the output. Gao et al. study that case and use a GPT-4 simulated user for evaluation ([Gao et al., v3](https://arxiv.org/abs/2404.15269v3)). Ask the expert which edits reflect a rule before an evaluator enforces them.

### Trace signals

LangChain offers three starting metrics: retention, drop-off in multi-step tasks, and users canceling generations mid-run. For its GTM Agent it asks whether drafts go unsent and whether users send follow-ups asking for rewrites, and it uses such signals "to identify traces to explore" ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)). Anthropic lists noisy signals and no ground truth for grading as limits of production monitoring ([Anthropic, Demystifying evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

Interruptions show the problem. In Claude Code, new users with around 10 sessions interrupt in 5% of turns, and more experienced users in around 9% ([Anthropic, Measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)). Anthropic reads this partly as experienced users letting the agent run and stepping in when needed, and notes they may also take on harder tasks. A higher [intervention rate](../human/intervention-rate-diagnostic-north-star.md) alone does not show a worse agent.

### Hand annotation

Without a natural review pause, experts often end up annotating by hand, which LangChain says "can be an inefficient process". It also rejects the thumbs-up button as a reliable substitute, because it is "neither specific nor high-volume" ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)). Budget the expert's time, and have engineers build an annotation view the expert can follow.

## Why it works

The knowledge needed to judge an output and the skill needed to automate that judgment often sit in different people. LangChain reports that turning expert insight into an evaluator "is often out of reach for a non-technical SME", while engineers are asked to write domain evals for subjects they are not experts in ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)). The split gives each side the part it can check. Capture at an existing review gate adds no step for the reviewer, who already makes the edit.

## When this backfires

- The builder is the expert. A developer writing a coding agent for their own repository gains a handoff and no new knowledge. Let them write the grader.
- The expert defines criteria once and leaves. Criteria shift with grading, so the evaluators can drift from what the expert would now accept.
- Nobody funds annotation time, and the workflow has no review gate. The definition never gets tested against real outputs.
- Meaning gets lost in the handoff. One person with domain judgment and tooling to edit the judge directly may do better than two roles.
- Reviewers edit for style, and their preferences become the evaluator.

None of the sources here reports a controlled comparison of split and single ownership.

## Example

LangChain describes Chime, a consumer fintech company, and its financial co-pilot Jade ([LangChain](https://www.langchain.com/blog/citizen-evaluator-developer)):

1. Engineers partnered with compliance and legal experts, who built ontologies and taxonomies and gathered resources.
2. Engineers generated examples and datasets for those experts to react to, in an annotation queue.
3. Experts could tag examples with feedback, scores, and free-form comments, which sharpened the definition of good.
4. From there the team could build skills, prompts, evaluators, and regression datasets, and run experiments to find which agent configurations matched the experts' guidance best.

## Key Takeaways

- Split the work only when the judge of quality and the builder are different people.
- Show experts real outputs early, because criteria change during grading.
- Treat trace signals as a queue of runs to read, and check an edit's reason before it becomes a rule.
- Price the expert's time before you promise an eval that depends on it.

## Related

- [CARE: Three-Party Stage-Gated Engineering of LLM Agents](../workflows/care-three-party-agent-engineering.md) — stage gates for experts, developers, and helper agents
- [Human-Review-Driven Curation of Golden Eval Datasets](human-review-golden-dataset-curation.md) — the expert review loop over production traces
- [Domain-Tuned Agent Metrics: Fixed Checks Calibrated on Caught Failures](domain-tuned-agent-metrics.md) — calibrating checks against expert labels
- [Federated Agent Evaluation with a Central Evaluator Contract](federated-agent-evaluation-ownership.md) — splitting ownership between agent teams and a central team
