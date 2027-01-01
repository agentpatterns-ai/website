---
title: "Claude Code Model Availability Fallback on Cloud Providers"
description: "Claude Code can move to an older model when your cloud account lacks the planned one. Where that happens, how to make it fail, and how to check which model ran."
tags:
  - claude
  - cost-performance
  - reliability
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-24
status: current
---

# Claude Code Model Availability Fallback on Cloud Providers

> When your cloud account can't use the planned model, Claude Code can answer on another one instead of failing the request.

Canonical web edition: https://agentpatterns.ai/tools/claude/model-availability-fallback/ · CC BY 4.0

Model availability fallback is Claude Code running a session on a model other than the one it planned, because the provider doesn't offer that model to your account. The troubleshooting page says "Claude Code doesn't silently change model versions" ([error reference](https://code.claude.com/docs/en/errors.md#responses-seem-lower-quality-than-usual)). The provider pages describe the notice or message for the startup and mid-session cases, cited in the table below. A notice does not stop an unattended run. An eval or a cost report can then name a model the session did not use.

## Where it happens

| Provider and trigger | What Claude Code does |
|---|---|
| Amazon Bedrock or Google Cloud's Agent Platform: no pin, default model unavailable at startup | Shows a notice and uses an earlier version for that session, or Sonnet if no Opus version is available ([Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#startup-model-checks), [Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#startup-model-checks)) |
| The same two providers reject the session's model mid-session | Switches and shows `Switched to <fallback> because <model> is not available`. With no fallback chain it fails instead in cases such as a pinned model, a specific Sonnet or Opus version you started the session on and are still using (such as with `--model`), or a specific non-default Sonnet or Opus version you last set with `/model` in this session ([Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-model-is-disabled-mid-session), [Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#when-a-model-is-disabled-mid-session)) |
| Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed) refuses the model | Can switch, from v2.1.354 ([model configuration](https://code.claude.com/docs/en/model-config.md#when-a-model-is-not-available-to-your-account)) |
| Bedrock Mantle endpoint, account lacks the new Opus or Sonnet | Switches to an older one, from v2.1.354 ([changelog](https://code.claude.com/docs/en/changelog#2-1-354)) |
| Bedrock Invoke API with an EU or Asia Pacific prefix | Keeps Opus 5.5 and Sonnet 4.5 as defaults until your account lists the 5.6 version under a regional prefix ([Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region)) |
| Microsoft Foundry: default unavailable | Switches to an older model, or the request fails ([model configuration](https://code.claude.com/docs/en/model-config.md#pin-models-for-third-party-deployments)) |

Missing quota behaves differently. If you didn't pin and you have no quota for the default model on Bedrock or Agent Platform, requests can fail until you raise the quota or pin a version ([Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#startup-model-checks)). The v2.1.354 entry says requests "fail or hang" ([changelog](https://code.claude.com/docs/en/changelog#2-1-354)), so put a timeout on unattended jobs.

## Make a run fail instead

On Bedrock and Agent Platform, the startup path and the mid-session path have separate controls. A pin with no fallback chain covers both for the pinned model. The variable below covers only the refusal, not the startup check.

- Pin full model IDs in `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL`. The documented startup fallback applies to sessions you didn't pin.
- Set `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1` (v2.1.285 or later) to stop Claude Code picking a replacement when the provider refuses the model. It does not stop the Bedrock and Agent Platform startup checks ([environment variables](https://code.claude.com/docs/en/env-vars.md)).
- Remove any `fallbackModel` setting or `--fallback-model` flag. A configured chain still switches with that variable set ([Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#when-a-model-is-disabled-mid-session)).

## Check which model ran

In an interactive session, `/status` and a configured status line show the current model ([model configuration](https://code.claude.com/docs/en/model-config.md#checking-your-current-model)). For scripted runs, record what served the requests:

- The result message of `claude -p --output-format json` or `stream-json` has a `modelUsage` field keyed by model. It covers subagents and internal calls such as compaction, so it can hold more than one key ([Agent SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript.md), [model configuration](https://code.claude.com/docs/en/model-config.md#warnings-for-retiring-models)).
- With OpenTelemetry on, each `claude_code.api_request` event carries a `model` attribute ([monitoring](https://code.claude.com/docs/en/monitoring-usage.md)).

In an eval harness, compare those keys with the models you meant to test, and discard runs that differ.

## Why it works

Two things change on separate schedules. Without a pin, an alias resolves to a default built into Claude Code, and that model "may not yet be enabled in a user's account". A pin moves the choice of version from the release to your configuration ([model configuration](https://code.claude.com/docs/en/model-config.md#pin-models-for-third-party-deployments)).

## When this backfires

- Interactive work where any capable model will do. Failing stops the request until the developer picks an available model with `/model` or someone grants access, while the fallback keeps the session going ([Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-model-is-disabled-mid-session)).
- Pins nobody owns. They hold your team on an old version. Claude Code skips the update prompt for pins in managed settings and, from v2.1.354, in project, local, or `--settings` files ([Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#startup-model-checks)).
- Access you fixed a few minutes ago. On Bedrock and Agent Platform a machine can remember a refusal for up to a day. If your administrator re-enables a current default model, start Claude Code at least ten minutes after the last check to use it again. From v2.1.285, `CLAUDE_CODE_SKIP_MODEL_ACCESS_MEMORY=1` turns the memory off ([Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#startup-model-checks), [environment variables](https://code.claude.com/docs/en/env-vars.md)).

## Example

A CI eval job on Bedrock in a `us-*` region, configured against substitution. The IDs are the ones the [Bedrock page](https://code.claude.com/docs/en/amazon-bedrock.md#4-pin-model-versions) gives for that region:

```json
{
  "env": {
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-5-6",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-5-6",
    "CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK": "1"
  }
}
```

Leave `fallbackModel` out of every settings file the job reads.

## Key Takeaways

- Split configuration by run type: unpinned defaults for people at a terminal, pins and no chain for runs you compare.
- Test the failure you want. Point a scratch job at a model your account lacks and confirm that it fails.
- The pages cited here do not say whether a pin alone stops the switch on Claude Platform on AWS or the Anthropic-managed Google Cloud service. Set the variable there too.
- The Agent SDK message list has messages for safety-refusal fallbacks and none named for availability. Read `modelUsage` rather than waiting for an event.

## Related

- [Claude Code Flagged-Message Model Switch](flagged-message-model-switch.md): the fallback a safety classifier triggers
- [Claude Code Subagent Model Fallback](subagent-fallback-carry-over.md): how a fallback chain reaches subagents
- [Re-Test and Roll Back a Model Upgrade](../../workflows/model-upgrade-retest-and-rollback.md): what to run before you move a pin
- [Model Deprecation Migration Protocol](../../workflows/model-deprecation-migration-protocol.md): stale model variables when a model retires
