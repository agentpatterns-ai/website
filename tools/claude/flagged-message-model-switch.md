---
title: "Claude Code Flagged-Message Model Switch: What Changes and How to Control It"
description: "When a safeguard flags a message, Claude Code re-runs it on a fallback model. Routing by model, the controls, and what the docs leave open."
tags:
  - claude
  - agent-design
  - cost-performance
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-13
status: current
---

# Claude Code Flagged-Message Model Switch: What Changes and How to Control It

> A flagged message re-runs on a fallback model, and in the main conversation the session stays there until you run `/model`.

Canonical web edition: https://agentpatterns.ai/tools/claude/flagged-message-model-switch/ · CC BY 4.0

Category-based fallback needs Claude Code v2.1.219 or later ([model configuration](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)). Two points on this page rest on thinner evidence than the rest. The cryptanalysis route appears only in the v2.1.345 changelog entry (December 10, 2026), and the model configuration page does not mention cryptanalysis as of December 13, 2026. The v2.1.314 changelog entry on provider pins reads against that page's text, so the page quotes both below.

## Where a flagged request goes

Fable models, Opus 5.5, Sonnet 5.5, and Opus 5 run safety classifiers that most often flag cybersecurity and biology content. The fallback depends on which model refused ([model configuration](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)):

| Model that flags | Cybersecurity flag re-runs on | Biology flag |
|---|---|---|
| Fable models, Opus 5.5 | Opus 4.8 | Re-runs on Opus 5 |
| Sonnet 5.5 | Sonnet 5 | Ends with a refusal |
| Opus 5 | Opus 4.8 | Ends with a refusal |

The v2.1.345 entry adds a third category: "Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5" ([changelog](https://code.claude.com/docs/en/changelog#2-1-345)). The API defines the `cryptanalysis` category and says these refusals can carry the `cyber` category instead. It also says "The Cyber Verification Program doesn't lift them" ([refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#refusal-response)). Neither the changelog entry nor the model configuration page says which route a cryptography flag takes when it arrives as `cyber`.

## What the session keeps

After a fallback, "the session continues on the fallback model" until you run `/model`. The main conversation shows a notice in the transcript ([model configuration](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)). From v2.1.332 a footer line stays while a flagged message has the session on a different model ([changelog](https://code.claude.com/docs/en/changelog#2-1-332)).

The switch keeps the effort level the flagged request ran at. An Opus 5.5 session at `medium` that falls back to Opus 4.8 stays at `medium`, although Opus 4.8 defaults to `high`. Run `/effort status` to see the level ([model configuration](https://code.claude.com/docs/en/model-config.md#effort-level-after-a-fallback)).

The first request of a session can trip the classifier, because it carries CLAUDE.md content and git status. `claude --safe-mode` shows whether your customizations are the trigger ([model configuration](https://code.claude.com/docs/en/model-config.md#check-what-triggered-fallback)).

## Controls by run type

The "Switch models when a message is flagged" choice in `/config` and the `switchModelsOnFlag` setting are one control. `true` is "Switch automatically" and `false` is "Ask each time". Unset, Claude Code switches automatically, though it may ask first in an interactive session ([settings reference](https://code.claude.com/docs/en/settings-reference#switchmodelsonflag)).

| Run | Switch automatically, or unset | Ask each time, or `false` |
|---|---|---|
| Interactive main conversation | Re-runs on the fallback, session moves | Pauses for your choice |
| `-p` run or SDK host with no prompt | Re-runs on the fallback, session moves | The turn ends with a refusal |
| [Subagent](sub-agents.md) from the Agent tool | Re-runs on the fallback, session model unchanged | Fails with `Agent terminated early due to an API error` |

Sources: [Ask before switching](https://code.claude.com/docs/en/model-config.md#ask-before-switching) and [Subagents switch or fail without asking](https://code.claude.com/docs/en/model-config.md#subagents-switch-or-fail-without-asking). To let subagents switch, choose "Switch automatically"; the main conversation then switches without asking too. A subagent also fails when no fallback model is available, whichever choice you made.

`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` turns off the automatic model switch ([environment variables](https://code.claude.com/docs/en/env-vars.md)). From v2.1.312 the switch also covers model names Claude Code does not recognize, such as custom deployment names, and that variable turns those off ([changelog](https://code.claude.com/docs/en/changelog#2-1-312)).

## Provider deployments

On Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry, the model configuration page says "An Opus target must resolve in your deployment, whichever model refused" and "Without one, fallback stays off for every source model, including Sonnet 5.5, and flagged requests end with a refusal". A fallback with a smaller context window than the session's also means no switch ([model configuration](https://code.claude.com/docs/en/model-config.md#enable-fallback-on-bedrock-agent-platform-and-foundry)). On any provider, a fallback target that `availableModels` blocks means no fallback, and the refusal shows as a normal error ([model configuration](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)).

The v2.1.314 entry (October 30, 2026) reads: "Changed flagged requests to retry on another model, not end in a refusal, when `ANTHROPIC_DEFAULT_OPUS_MODEL`, `availableModels` or `deniedModels` leaves only an older Opus model, or none" ([changelog](https://code.claude.com/docs/en/changelog#2-1-314)). The entry does not state its scope, so the docs do not settle what a deployment with no Opus target does. Test yours.

## Detect a switch

A `PostModelSwitch` hook runs after an automatic fallback, with `source` set to `"auto"` and `requested_model` null. Claude Code does not run `PreModelSwitch` for switches it makes on its own, so a hook can log a fallback and cannot veto one ([hooks reference](https://code.claude.com/docs/en/hooks#postmodelswitch)). To prevent a switch, use the setting or the variable above, and see [Model-Switch Lifecycle Hooks](../../tool-engineering/model-switch-lifecycle-hooks.md) for the payloads.

## Not documented

- What a flagged turn does when `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` is set. The variable's entry says only that it turns the switch off.
- Whether that variable also removes the "Ask each time" pause.
- Whether `PostModelSwitch` fires for a subagent's re-run. The hooks page ties the event to a fallback "which changes the session's model", and a subagent re-run leaves it unchanged.
- A price or prompt-cache effect of a fallback. The automatic-fallback section of the model configuration page, fetched December 13, 2026, mentions neither.

## Why it works

The API returns a normal response with `stop_reason: "refusal"`, and `stop_details.category` names the policy area ([refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)). The fallback is a lookup on the category and the model that refused. Opus 5 has no biology fallback because it "runs its own biology classifiers with no fallback model" ([model configuration](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)). The docs give no further reason why the fallback model passes what the first model flagged.

## When this backfires

- An eval or benchmark that reports one model. The session continues on the fallback until someone runs `/model`. v2.1.285 fixed `/cost` and SDK `modelUsage` reporting a turn under the wrong model when the server answered a refusal with a different fallback than the client expected ([changelog](https://code.claude.com/docs/en/changelog#2-1-285)). Setting `false` keeps the model, but in an unattended run it ends the turn on each flagged request that would switch.
- Biology work on Opus 5 or Sonnet 5.5. No fallback exists, so neither setting changes the refusal. On a Fable model or Opus 5.5, the first biology flag moves the session to Opus 5, and later ones end in refusals there ([model configuration](https://code.claude.com/docs/en/model-config.md#security-research-and-biology-workloads)).
- Penetration testing, Capture the Flag exercises, and biology-adjacent codebases trigger fallback frequently, often on the first request. The model configuration page calls this "expected routing for these domains, not an account flag".
- Cryptanalysis work. The Cyber Verification Program does not lift these flags.

## Key Takeaways

- Decide per run type whether a model change or a failed turn is the better failure, then set `switchModelsOnFlag` to match.
- "Ask each time" also stops subagents from switching.
- The cryptanalysis route is a single changelog line, and the provider-pin entry may conflict with the model configuration page. Treat both as unsettled.
- Log fallbacks with `PostModelSwitch`. A hook cannot prevent one. The setting or the variable can.

## Related

- [Claude Code Subagent Model Fallback: What Carries Down](subagent-fallback-carry-over.md)
- [Model-Switch Lifecycle Hooks](../../tool-engineering/model-switch-lifecycle-hooks.md)
- [Claude Code Sub-Agents for Delegating Complex Tasks](sub-agents.md)
- [Deny-Fallback Permissions for Unattended Agent Runs](../../patterns/agent-design/deny-fallback-unattended-permissions.md)
- [Reading a Harness Comparison Run at One Fixed Model](../../verification/fixed-model-harness-comparison.md)
