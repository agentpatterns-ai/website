---
title: "Point-Release Model Re-Test and Rollback for Coding Agents"
term: "Point-Release Re-Test and Rollback"
description: "When a vendor ships a same-family point release, keep the prompt, re-test effort, testing instructions and token budgets on your own tasks, and switch in a way you can revert."
tags:
  - workflows
  - agent-design
  - claude
  - migration
  - cost-performance
  - instructions
aliases:
  - point-release model upgrade
  - model upgrade rollback
last_reviewed: 2026-12-23
maturity: emerging
---

# Point-Release Model Re-Test and Rollback for Coding Agents

> On a point release, keep your prompt, re-test effort and token budgets on your own tasks, and make the switch one you can revert.

Canonical web edition: https://agentpatterns.ai/workflows/model-upgrade-retest-and-rollback/ · CC BY 4.0

Use this when you own the prompt, the effort setting and the model ID, and you have tasks you can run again. A jump across model generations needs a [fresh prompt baseline](../instructions/prompt-rewrite-on-cross-generation-migration.md) instead. The worked case is Claude Opus 5.5 to Claude Opus 5.6.

## Why a point release still needs a re-test

The same setting name can mean something different on the new model. For Claude Opus 5.6, Anthropic says "A level doesn't produce the same amount of thinking as on Claude Opus 5.5" ([Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort)). Defaults move too. The Opus 5.6 default is `medium`, one level lower than on Claude Opus 5 and earlier Opus models ([Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort)). A request moved from one of those models that omits effort [runs one level lower](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) with no edit on your side.

## Two implementation layers

### Layer 1: Re-test

Start from the prompt you have. Anthropic's advice for Opus 5.6 is to keep your Opus 5.5 prompts and "change them only where you see a behavior that this guide describes" ([Anthropic: Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)). OpenAI gives the same shape of advice for GPT-6.3: start with your existing prompt, then "Compare each change on the same tasks with the reasoning settings you use in production" ([OpenAI: latest model guide](https://developers.openai.com/api/docs/guides/latest-model)).

Run the old and new model on the same tasks and compare quality, time and cost. Anthropic's playbook says to compare time and cost before you switch a prompt that already works on Opus 5.5 ([Osmani, claude.dev](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)). Then check these settings. The last column separates the check from the numbers, which belong to one model.

| Re-test | What Anthropic reports for Opus 5.6 | Applies beyond this release |
|---------|-------------------------------------|-----------------------------|
| Effort level | Set it explicitly and test other levels, including `low` ([Effort](https://platform.claude.com/docs/en/build-with-claude/effort), [Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)) | The sweep does; the chosen level does not |
| Testing instructions | It does more self-checking than Opus 5.5 ([Osmani](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)) | Re-read them; the direction can differ |
| Old style rules | If its writing is hard to follow, remove outdated rules, such as ones that drop grammar for brevity ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)) | Re-read them |
| Output limit | For agentic coding, set `max_tokens` to 128,000 and stream, because thinking counts toward it ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)) | The check does; the number does not |
| Compaction summaries (beta) | At a 4,096 limit it often returned no summary for a long conversation; set at least 16,000, or 64,000 with streaming at `xhigh` or `max` effort ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)) | The check does; the number does not |
| Context editing (beta) | No warning before tool results are cleared, unlike Claude 5.5 and earlier models ([Migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)) | Check that your agent saves the results it needs in time |
| Prompt cache | It can be more likely to run long commands; use the 1-hour cache if they exceed 5 minutes, and weigh the higher write price ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)) | Check your command times |
| Edits to earlier turns | A Messages API request that fails the check on earlier turns returns a 400 error by default, and might succeed on Opus 5.5 ([What's new](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6)) | Check whether your code edits earlier turns |

Test any line you add to fix a behavior. In Anthropic's testing, its sample text against unneeded check-ins also made the model less likely to follow some system prompt and tool instructions ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)). Include tasks where the model should stop.

The prompting page targets applications that call the API directly. It says Claude Code builds its own requests and prompts, so you do not need to add the page's prompts to Claude Code ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)).

### Layer 2: Rollback

Changing the model ID back does not undo everything. Plan these before the switch.

1. Pin the full model ID. Claude Code aliases update over time, so an alias is not a fixed rollback target ([Claude Code: model configuration](https://code.claude.com/docs/en/model-config)).
2. Put the model ID, effort level, prompt and instruction-file edits in one revertible change. This is this page's recommendation, so a revert restores the combination you tested.
3. Apply and revert system prompt edits in new conversations only. An edit mid-conversation can fail the check on earlier turns and return a 400 error ([Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)).
4. Expect the old model to work without the new model's reasoning. Opus 5.6 reasoning "doesn't carry over to any other model, even in a rollback or a refusal fallback" ([Migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)). Keep sending the full history: the API drops thinking blocks the model cannot read and does not bill them.
5. Check the old model's retirement date. Anthropic gives at least 60 days of notice for publicly released models. It lists `claude-opus-5-5` as not retiring sooner than September 22, 2027 on Anthropic-operated platforms ([Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)).

Set the rollback trigger yourself before the switch, such as a failed task count or a cost per task you will not accept.

## Triggers and constraints

Run both layers when your vendor ships a point release, before you move an alias or a pin. For a forced move, where the old model is being retired, follow [the deprecation lifecycle](model-deprecation-lifecycle.md).

## Multi-tool coverage

Keeping the prompt and comparing on the same tasks is tool-agnostic. The table and the rollback details are for the Claude API and Claude Code. For another tool, check its own documentation for how effort, history and model pins behave.

## Why it works

Claude Opus 5.6 has the same effort levels as Claude Opus 5.5, but a level does not mean the same amount of thinking on each ([What's new](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6)). The working style differs too ([What's new](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6)). Settings tuned against the old model are untested on the new one until you run them. Rollback loses something because Opus 5.6 reasoning cannot be read by other models ([Migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)).

## When this backfires

- You have no repeatable tasks. One run per side on a non-deterministic model can favor either. Ma and colleagues argue that regression testing LLMs needs changes to traditional testing, partly because of prompt brittleness and non-determinism ([arXiv:2311.11123v2](https://arxiv.org/abs/2311.11123v2)).
- Your setup is interactive and low-stakes. Anthropic reports that Opus 5.6 at default effort outperforms Opus 5.5 at a similar or lower cost per task on the benchmarks its announcement charts ([announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)). Switching, watching and switching back can cost less than a sweep.
- One instruction file serves several models. A testing limit tuned for Opus 5.6 also reaches Sonnet 5.6, which already [checks its work less at `low` effort](https://platform.claude.com/docs/en/build-with-claude/effort).
- Long conversations are in flight. Rolling back mid-conversation loses the new model's reasoning, so move at a session boundary.
- The old model is close to retirement. Rollback then lasts only until that date.

## Example

A Claude Code project that commits its settings can switch and revert in one commit. A top-level `effortLevel` in project settings sets a default level for every model ([Claude Code: model configuration](https://code.claude.com/docs/en/model-config)). Project settings outrank user settings, while local and managed settings outrank both ([settings precedence](https://code.claude.com/docs/en/settings#settings-precedence)). The effort values here stand for whatever your sweep picks.

```diff
 // .claude/settings.json
 {
-  "model": "claude-opus-5-5",
-  "effortLevel": "high"
+  "model": "claude-opus-5-6",
+  "effortLevel": "medium"
 }
```

Reverting the commit restores both values for new sessions that nothing overrides. `ANTHROPIC_MODEL`, `--model`, `--effort` and `CLAUDE_CODE_EFFORT_LEVEL` still win over the file ([Claude Code: model configuration](https://code.claude.com/docs/en/model-config)). Claude Code saves a level you set as your default per model, in your user settings, so that saved level does not travel with the change.

If the new model tests more than you want, the playbook offers `CLAUDE.md` lines you can commit with the switch. They include "Run the tests for what you changed, once. Run the full suite once at the end." ([Osmani](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)).

## Key Takeaways

- Separate the check from the number: the effort sweep carries to the next release, the level and the token limits may not.
- A rollback restores your settings, and Opus 5.6 reasoning stays behind.
- Write the rollback trigger down before the switch, or the decision rests on impressions.

## Related

- [Model Deprecation Lifecycle for Agent Workloads](model-deprecation-lifecycle.md): canary and regression eval for forced model moves
- [Prompt-Rewrite Discipline on Cross-Generation Model Migration](../instructions/prompt-rewrite-on-cross-generation-migration.md): when keeping the prompt is the wrong call
- [Re-Auditing Context Engineering Across Model Generations](../context-engineering/generation-scoped-context-engineering.md): which instructions to delete after a capability jump
- [Auditing Agent Harness Code When the Model Changes](../patterns/agent-design/model-change-harness-code-audit.md): the code side of the re-test
- [Stale Thinking Triggers in Saved Instructions](../patterns/anti-patterns/stale-thinking-triggers.md): saved thinking nudges that keep asking for more reasoning
