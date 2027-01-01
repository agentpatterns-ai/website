---
title: "Precedent-Backed Assumption Review for Coding Agents"
term: "Precedent-Backed Assumption Review"
description: "Have a coding agent list the consequential choices it took from existing code, then confirm them. In one study, agents asked less about such choices."
tags:
  - agent-design
  - human-factors
  - arxiv
  - tool-agnostic
last_reviewed: 2027-01-02
maturity: emerging
status: current
---

# Precedent-Backed Assumption Review for Coding Agents

> Coding agents in a three-model study asked less when the repository settled a choice, so review consequential assumptions they draw from precedent.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/precedent-backed-assumption-review/ · CC BY 4.0

Precedent-backed assumption review has the agent name the choices it resolved from existing code, with the file behind each. You then confirm the ones where a wrong answer is costly. It applies when a task may depart from repository convention and someone can answer before the change ships.

## What the study found

[Li et al. (2026)](https://arxiv.org/abs/2612.46079v1) ran GPT-5.5, DeepSeek-V4-Flash, and GLM-5.3-Flash in the OpenHands harness. The benchmark holds 95 open behavior decisions across 50 feature tasks. Every agent was told to ask when unclear points would affect the implementation.

Annotators marked a decision as repository-determinate when repository evidence supported one answer within a limited search. Pooled over three models and two requirement wordings, agents asked about 22.0% of determinate opportunities and 44.8% of the others.

Higher stakes did not reliably raise the asking rate. Within each group, every comparison between severity levels had a 95% interval that included zero. For the top level (interface contracts, access rules, data integrity and the like), agents asked in 22.2% of determinate opportunities and 47.0% of the rest.

## Why it works

One reading is that a determinate repository hands the agent an answer that looks complete, though the study did not observe agent reasoning. That answer may be a lasting convention, or [a legacy precedent the new task is meant to revise](https://arxiv.org/abs/2612.46079v1). Existing code [rarely explains why](https://arxiv.org/abs/2610.38244v1) a past choice was made.

Implementation was the stronger step. DeepSeek-V4-Flash built 98.1% of asked decisions as intended and 66.4% of unasked ones. GLM-5.3-Flash built 94.2% and 60.6%. A GPT-5.5 evaluator judged the patches. GPT-5.5 was not run at this stage as a coding agent, and answers came from a simulated stakeholder. Agents chose what to ask, so the [gap is a correlation](https://arxiv.org/abs/2612.46079v1) and does not measure the effect of asking.

## Run the review

Li et al. [suggest an assumption ledger and confirmation gates](https://arxiv.org/abs/2612.46079v1) but do not test either. The steps below adapt that suggestion:

1. Ask for the list before the agent edits, and again if implementation turns up new choices.
2. Require each entry to name the behavior chosen and the repository evidence for it.
3. Confirm entries that touch access control, data integrity, or interface contracts. Let cheap, reversible conventions pass.
4. Do not read a missing entry as safety. A silent agent may [never have seen the choice](https://arxiv.org/abs/2612.46079v1), so check high-risk behavior yourself.

When you already know the task breaks with convention, [write the priority rule](../../instructions/written-priority-rules-for-migrations.md) into the task instead of waiting for a question.

## When this backfires

- The task extends consistent code. For unasked decisions where precedent matched intent, DeepSeek-V4-Flash was [right in 93.5% of cases and GLM-5.3-Flash in 81.0%](https://arxiv.org/abs/2612.46079v1). Most confirmations there would approve what the agent already got right. Where precedent conflicted, the figures were 8.3% and 12.5%, from only 12 and 8 observations.
- Nobody can answer. A confirmation gate stalls an unattended run, so record the assumption in the pull request for the reviewer instead.
- The list grows long. Each confirmation interrupts someone, so confirm by consequence and let the rest stand.
- A better asking setup may serve you more. On an underspecified version of SWE-bench Verified with a simulated user, a [two-agent setup that separates detecting missing information from writing code](https://arxiv.org/abs/2603.26233v3) resolved 69.40% of tasks with Claude Sonnet 4.5. A single uncertainty-aware agent resolved 61.20%.

The findings come from one harness, feature tasks, and a single round of questions. The authors say it is [unclear whether they generalize](https://arxiv.org/abs/2612.46079v1).

## Example

The [paper's opening case](https://arxiv.org/abs/2612.46079v1) is the request "Add support for retrieving user profiles". It does not say what happens when the user does not exist. An empty result, a not-found error, and an exception are all coherent.

If neighboring lookups return an empty result, an agent can copy them without asking. This instruction, written for this page, brings the choice into view:

```text
Before editing, list each behavior you are taking from existing code.
For each one, give the choice and the file that shows it.
Wait for my answer on access control, data integrity, and API contracts.
```

## Key Takeaways

- A quiet agent has not shown that the repository answer is the one you want.
- Review by consequence, because the study found no reliable sign that agents ask by consequence.
- Score asking and implementing separately. Final code alone [cannot tell a lucky precedent match from sound handling of an open choice](https://arxiv.org/abs/2612.46079v1).

## Related

- [Interactive Clarification for Underspecified Tasks](interactive-clarification-underspecified-tasks.md) — getting the agent to explore first and ask about what code cannot reveal
- [Decision Question Ledger](decision-question-ledger.md) — recording open choices with defaults while work continues
- [Written Priority Rules for Migrations](../../instructions/written-priority-rules-for-migrations.md) — stating that a new convention overrides existing code
- [Assumption Propagation](../anti-patterns/assumption-propagation.md) — how an early wrong assumption spreads through later work
- [Unstated-Constraint Probes](../../verification/unstated-constraint-probes.md) — testing for requirements the task never wrote down
