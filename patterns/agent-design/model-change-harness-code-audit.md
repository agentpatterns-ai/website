---
title: "Auditing Agent Harness Code When the Model Changes"
term: "Model-Change Harness Code Audit"
description: "When an agent's model changes, re-test its harness code one component at a time on the new model. Some parts go, some narrow to hard tasks, some get added."
tags:
  - agent-design
  - tool-agnostic
  - harness-engineering
aliases:
  - model upgrade harness audit
  - harness re-audit after a model change
last_reviewed: 2026-12-27
maturity: emerging
---

# Auditing Agent Harness Code When the Model Changes

> A model-change harness audit re-tests harness code one component at a time on the new model, and each finding deletes, narrows, or adds a part.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/model-change-harness-code-audit/ · CC BY 4.0

Run the audit when a harness's model changes. Three conditions apply: a graded eval on the new model, one component removed per run, and one model per harness or a check per model. Anthropic gives the reason: "every component in a harness encodes an assumption about what the model can't do on its own, and those assumptions are worth stress testing, both because they may be incorrect, and because they can quickly go stale as models improve" ([Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)).

## What the audit reads

Claude Code 2.1.335, released December 3, 2026, "Added `/claude-api harness-audit` to find agent harness code written for older models (loop limits, sub-agents, context management, injected reminders, session-start code) and propose fixes as a diff" ([Claude Code changelog](https://code.claude.com/docs/en/changelog#2-1-335)). Neither the changelog nor the [skills reference](https://code.claude.com/docs/en/skills#work-on-claude-api-projects) says how it decides what to change, so test each change before you accept it. For prompt text, see [re-auditing context engineering across model generations](../../context-engineering/generation-scoped-context-engineering.md).

## Three kinds of finding

Anthropic's long-running harness work spans two model changes, Sonnet 4.5 to Opus 4.5 and then Opus 4.5 to Opus 4.6. Its components moved in different directions ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)):

| Finding | Component | What the post reports |
|---|---|---|
| Delete | Context resets | An earlier harness on Sonnet 4.5 needed them for "context anxiety"; "Opus 4.5 largely removed that behavior on its own" |
| Delete | Sprint decomposition | With Opus 4.6, "I started by removing the sprint construct entirely." |
| Narrow | Evaluator agent | Kept, but moved "to a single pass at the end of the run rather than grading per sprint". On 4.6 it was overhead on tasks the generator handled well alone and still gave "real lift" at the edge of the generator's capabilities. |
| Add | New components | General recommendation: "adding new pieces to achieve greater capability that may not have been possible before" |

A removal-only audit has no outcome for the evaluator. The post concludes it "is worth the cost when the task sits beyond what the current model does reliably solo."

OpenAI reports both directions in instructions. GPT-6 Astra runs tests on its own, "so the same instructions can lead to unnecessary testing", yet "Sometimes it needs a little push to keep going" ([OpenAI: Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)). That post covers prompts, skills, and `AGENTS.md`, not harness code.

## Remove one component per run

Anthropic's first simplification was a radical cut, and the author "wasn't able to replicate the performance of the original." The fix was "removing one component at a time and reviewing what impact it had on the final result" ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). Apply an audit diff the same way: score the unchanged harness on the new model, then keep a change only if its rerun holds. [Isometric harness ablation](isometric-harness-ablation.md) gives the measurement method, and [temporary compensatory mechanisms](temporary-compensatory-mechanisms.md) separates compensatory parts from structural ones before you cut.

Moving a whole harness to a new model does not show which parts earned the gain. A [review of 35 studies](https://arxiv.org/abs/2612.33451v2) (Liu et al., a preprint) reports two coding-agent studies that moved a complete harness unchanged across model families. Task success rose 3.4 to 10.1 percentage points over each initial harness, on Terminal-Bench 2 and SWE-bench Verified. The Terminal-Bench 2 study tested on the same tasks used in development. Neither study isolated what individual tools or middleware contributed on the new models. The authors conclude that choosing which of those to retain "requires component ablations on the receiving model".

## Why it works

A component's value depends on where the task sits against what the model does reliably alone. A new model moves that limit: "On 4.6, the model's raw capability increased, so the boundary moved outward" ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)). Tasks past the new limit still need the component, so the finding can be to narrow it instead of deleting it. The same shift can make new parts possible, and those are the add findings.

## When this backfires

- Several models share the harness. A removal tuned to the newest model reaches every model served. OpenAI's prompt-side warning: "consider which models will use the instructions you leave behind" ([OpenAI](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)). Scope changes per model with [per-model harness tuning](per-model-harness-tuning.md).
- The component is structural. Sandboxing and permission gates stay valuable regardless of model capability ([Temporary Compensatory Mechanisms](temporary-compensatory-mechanisms.md)), so cutting them removes a control.
- No graded eval runs on the new model. Anthropic judged each removal by its effect on the final result. Without that run, a diff line is a guess.
- The diff removes many parts at once. That repeats Anthropic's failed radical cut.
- Tasks get harder after the upgrade. Deleting the evaluator on evidence from easy tasks loses its lift on hard ones.
- An automated search proposes the removals. [Deletion and cost rules](harness-deletion-and-cost-rules.md) reports a loop that encouraged removals and still barely shrank its harness.

## Key Takeaways

- Before deleting a component, check whether it still pays on the hardest tasks. If it does, narrow it to those tasks instead of deleting it.
- Ask what the new model makes possible as well as what it makes redundant. A newer model can need a push the old one did not.
- Apply an audit diff one change per eval run on the new model.
- Treat `/claude-api harness-audit` output as proposals. The changelog and skills reference name the code it targets and give no decision rules.

## Related

- [Temporary Compensatory Mechanisms](temporary-compensatory-mechanisms.md) — classify a component as compensatory or structural before the audit touches it
- [Isometric Harness Ablation](isometric-harness-ablation.md) — measure each component's contribution at a pinned model
- [Harness Impermanence](harness-impermanence.md) — write scaffolding so the deletions this audit finds stay cheap
- [Deletion and Cost Rules for an Evolving Agent Harness](harness-deletion-and-cost-rules.md) — deletion rules for a harness that an automated search evolves
- [Re-Auditing Context Engineering Across Model Generations](../../context-engineering/generation-scoped-context-engineering.md) — the same model-change trigger applied to prompts and instruction files
