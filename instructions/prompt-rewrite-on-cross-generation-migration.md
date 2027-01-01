---
title: "Migrating Prompts Across Model Generations (Prompt-Rewrite Discipline)"
description: "For model migration, OpenAI advises a fresh GPT-5.5 baseline while Anthropic's Claude 5.6 guides start from existing prompts; tune on representative examples."
term: "Prompt-Rewrite Discipline on Cross-Generation Model Migration"
tags:
  - instructions
  - workflows
  - tool-agnostic
  - migration
aliases:
  - cross-generation prompt rewrite
  - fresh-baseline prompt migration
last_reviewed: 2026-12-23
maturity: established
---

# Migrating Prompts Across Model Generations (Prompt-Rewrite Discipline)

> OpenAI advises a fresh baseline for GPT-5.5 model migration, while Anthropic's Claude 5.6 guides start from existing prompts; test either way.

Canonical web edition: https://agentpatterns.ai/instructions/prompt-rewrite-on-cross-generation-migration/ · CC BY 4.0

## When to rewrite prompts

OpenAI's GPT-5.5 guide makes this an explicit recommendation for moving to GPT-5.5 from `gpt-5.2` or `gpt-5.4`. The guide states it verbatim:

> To get the most out of GPT-5.5, treat it as a new model family to tune for, not a drop-in replacement for `gpt-5.2` or `gpt-5.4`. Begin migration with a fresh baseline instead of carrying over every instruction from an older prompt stack. Start with the smallest prompt that preserves the product contract, then tune reasoning effort, verbosity, tool descriptions, and output format against representative examples ([OpenAI: Using GPT-5.5](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.5)).

Anthropic's Claude Sonnet 5.6 and Opus 5.6 prompting guides start from the other end. [Prompting Claude Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) says: "Run your existing prompts first. Then, add text from this guide only where you see the behavior it describes." [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) says to keep your Claude Opus 5.5 prompts and change them only for behaviors it describes. Prompts written for a model before Opus 5.5 should be checked against [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) first. Rewrite from a fresh baseline where the target model's vendor advises it or your evals show the old prompts failing, not on every model-ID swap.

## Rewrite versus patch-forward

OpenAI's `openai-docs` skill classifies upgrades into three buckets ([OpenAI skills upgrade-guide.md](https://raw.githubusercontent.com/openai/skills/724cd511c96593f642bddf13187217aa155d2554/skills/.curated/openai-docs/references/upgrade-guide.md)):

| Class | Choose when | Action |
|-------|-------------|--------|
| `model string only` | Minor-version successor, prompts already short and task-bounded, no strict output-shape dependency | Replace the model string, keep prompts unchanged, run the regression eval |
| `model string + light prompt rewrite` | Strict output shape, scaffolded prompts, observed verbosity or density change, tool-heavy or multi-agent flow | Replace the string, rewrite prompts tied to the workflow risk, leave the rest |
| `blocked` | Upgrade requires API-surface changes, parameter rewrites, or tool-handler rewiring | Report the blocker; do not improvise |

In this scheme, cross-generation hops sit in the middle bucket by default and minor-version successors in the first. Anthropic's advice for Claude Opus 5.6 matches the light end: "Keep the prompts you run on Claude Opus 5.5, and change them only where you see a behavior that this guide describes" ([Anthropic: Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)). For a hop inside one family, see [point-release re-test and rollback](../workflows/model-upgrade-retest-and-rollback.md).

Which way the drift runs depends on the model family, so a rewrite rule inherited from another vendor's models will point the wrong way. Rudyk et al. scored 19,620 generations across three version pairs under five prompting techniques and found the effect splits by family: newer GPT models show "diminishing or even negative marginal gains from structured prompting", while Qwen models "continue to benefit substantially from Few-Shot and CCoT" ([arXiv:2608.24641v1](https://arxiv.org/abs/2608.24641v1)). A scaffold a newer GPT model has internalized is dead weight in its prompt; the same scaffold still earns its place on a Qwen hop.

## Smallest prompt for the product contract

The product contract is the externally observable behavior the agent owes the user: input domain, output shape, tool-call discipline, refusal posture, latency envelope. The smallest prompt produces it without inherited compensation layers.

Old prompts encode workarounds for prior-generation defaults, such as length controls and status-message scaffolding. The [Claude Fable 5.2 prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#review-instructions-written-for-earlier-models) reports that "some instructions and interventions designed for earlier models raised cost, caused side effects, or no longer had an effect". For a move from Claude Opus 4.6 or earlier to Opus 5.6, the [migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) gives a case: "If you force status messages on a schedule, such as after every three tool calls, prompt for progress updates instead." Strip those workarounds first, then add back what your evals show you need.

## Four-axis tuning order

OpenAI's GPT-5.5 guide names the order: reasoning effort, then verbosity, then tool descriptions, then output format ([OpenAI: Using GPT-5.5](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.5)). The order is not arbitrary.

```mermaid
graph TD
    B[Smallest prompt + product contract] --> E[1. Reasoning effort]
    E --> V[2. Verbosity]
    V --> T[3. Tool descriptions]
    T --> O[4. Output format]
    O --> R[Representative-example eval]
    R -->|Regression| E
```

1. Reasoning effort sets computation depth before anything downstream is observable. For Claude Opus 5.6, Anthropic says "Start with `medium`, the default." Then set it explicitly and test other levels on your own tasks ([Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort#recommended-effort-levels)). Recommendations differ by model: Claude Fable 5.2 starts at `high`. See [Reasoning Budget Allocation](../patterns/agent-design/reasoning-budget-allocation.md).
2. Verbosity shapes length and density, and a new model can move it. "Claude Opus 5.6 writes more concisely than Claude Opus 5.5" ([Anthropic: Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#full-detail-in-written-work)). On Claude Fable 5.2, "Effort barely changes how long the model's replies are, so use your prompt to change reply length and tone" ([Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort#recommended-effort-levels)).
3. Tool descriptions calibrate to how readily the new model calls each tool. For Claude Fable 5.2, Anthropic says: "Change your subagent tool's description only if Claude Fable 5.2 starts more subagents than your tasks need" ([Anthropic: Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#set-expectations-for-subagents)).
4. Output format is fixed last. Constraints surface most clearly once the stack below is stable, and re-tuning against an unstable lower stack locks in transient artifacts.

## Representative example evals

A rewrite without an eval set degenerates into vibes. OpenAI's guide tunes against representative examples. Anthropic's steps for moving a Claude Managed Agent to a new model say to test on a copy: "Run your typical tasks on both agents, and compare the results, cost, and latency" ([Anthropic: Managed Agents migration](https://platform.claude.com/docs/en/managed-agents/migration#prepare-for-the-new-model)). The eval set must predate the rewrite, or a team cannot tell whether drift came from the new model, the rewrite, or their interaction. Pair it with [Golden Query Pairs Regression](../verification/golden-query-pairs-regression.md) and the operational wrapper in [Model Deprecation Lifecycle](../workflows/model-deprecation-lifecycle.md).

## When rewriting backfires

- Minor-version successor with no eval drift: where the regression eval shows no behavioral change, rewriting from a fresh baseline discards working prompt-eval coupling for no measured gain. OpenAI's upgrade-guide recommends `model string only` here ([OpenAI skills upgrade-guide](https://raw.githubusercontent.com/openai/skills/724cd511c96593f642bddf13187217aa155d2554/skills/.curated/openai-docs/references/upgrade-guide.md)).
- No representative example set: without evals, the four-axis tuning has no signal to optimize against and the rewrite produces unmeasured prompt churn.
- Audited or change-controlled prompts: prompts pinned by a regulatory regime, security review, or external sign-off cannot be rewritten on every cross-generation hop without re-running the audit. The certification cost dominates the tuning gain.

## Example

The [Claude Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide#recommended-changes) covers moves from earlier Sonnet models and from Haiku. Two of its recommended changes, verbatim:

```text
Test several effort levels: Compare quality and cost on your own tasks,
because a level might not produce the same amount of thinking as on
other models.

Review your prompts: Instructions that you wrote for another model can
work differently on this one.
```

Both vendors ship migration tooling. Anthropic's [`/claude-api migrate` skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/claude-api-skill#migrating-to-a-newer-claude-model) "finishes with a checklist of what to verify yourself, typically integration tests, prompts that control length, and new cost and rate limit baselines". OpenAI's guide says Codex can apply its recommended changes with `$openai-docs migrate this project to gpt-5.5` ([OpenAI: Using GPT-5.5](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.5)). Review prompt changes against representative examples either way.

## Key Takeaways

- OpenAI advises a fresh baseline for GPT-5.5. Anthropic's Claude Opus 5.6 and Sonnet 5.6 prompting guides start from your existing prompts. Read the guide for your target model before you rewrite.
- When you rewrite, target the smallest prompt that preserves the product contract. Strip inherited compensation layers first, re-tune second.
- OpenAI's four-axis order is [reasoning effort](../patterns/agent-design/reasoning-budget-allocation.md) → verbosity → tool descriptions → output format. Tuning out of order locks in transient artifacts from unstable lower stages.
- A representative example set must predate the rewrite. Without it, the team cannot tell whether output drift is from the model, the rewrite, or their interaction.
- Migration tooling handles mechanical edits. Anthropic's skill ends with items to verify yourself, typically including prompts that control length.
- Change-controlled prompts and stable-eval minor-version successors favor patch-forward over rewrite.

## Related

- [Model Deprecation Lifecycle for Agent Workloads](../workflows/model-deprecation-lifecycle.md) — operational wrapper around the migration; the prompt rewrite slots into the regression-eval and canary stages
- [Golden Query Pairs Regression](../verification/golden-query-pairs-regression.md) — representative-example structure required to make the four-axis tuning measurable
- [Reasoning Budget Allocation](../patterns/agent-design/reasoning-budget-allocation.md) — effort-level mechanics underlying axis 1 of the tuning order
- [Harness Engineering](../patterns/agent-design/harness-engineering.md) — the harness review that pairs with the prompt review, which Anthropic's Claude Fable 5.2 prompting guide asks for
- [Production System Prompt Architecture](production-system-prompt-architecture.md) — XML-sectioned prompt structure that makes axis-by-axis re-tuning tractable
- [System Prompt Altitude: Specific Without Being Brittle](system-prompt-altitude.md) — altitude calibration interacts with shifts in how the successor model reads instructions
- [Re-Auditing Context Engineering Across Model Generations](../context-engineering/generation-scoped-context-engineering.md) — which specific best practices expire on the capability jump this rewrite responds to
- [Specification Portability Across Coding Agents](specification-portability-across-agents.md) — the same rewrite-and-measure question when the hop is between agents rather than model generations
