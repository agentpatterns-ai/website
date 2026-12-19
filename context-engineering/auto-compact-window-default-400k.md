---
title: "Auto-Compact Window Defaults on 1M-Context Claude Models"
description: "Claude Code 2.1.334 changed auto-compact's per-model auto setting to near 400K on most current 1M models (rolling out). With auto at 400K, compaction runs at about 367K tokens. Learn who gets it, the controls, and when to change it."
aliases:
  - auto-compact window default
  - 400K auto-compact window
  - autocompact 400K default
tags:
  - context-engineering
  - cost-performance
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-02
maturity: emerging
status: current
---

# Auto-Compact Window Defaults on 1M-Context Claude Models

> On current native-1M Claude models, compaction runs at about 367K tokens when `auto` uses a 400K window.

A session on a current native 1M model compacts at about 367K tokens by default, with exceptions such as those listed below. The model configuration page says: "On auto at 400K, compaction runs at about 367K tokens." A window set to the full 1M compacts at about 967K ([Model configuration](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)). The changelog dates the change to 2.1.334 (December 1, 2026): "Changed auto-compact's per-model auto setting to near 400K on most current 1M models, -p and SDK runs too (rolling out; on now with third-party providers or telemetry off); see /autocompact" ([changelog 2.1.334](https://code.claude.com/docs/en/changelog#2-1-334)). Among the Anthropic pages cited here, only the changelog ties this change to `-p` runs, SDK runs, and a rollout, so this page quotes it and does not interpret the rollout condition.

## Window versus trigger point

The window is the size you set. Compaction fires below it, so plan around the trigger.

| Setting | Window | Compaction runs at |
|---|---|---|
| `auto` at 400K on a native 1M model | 400K | about 367K tokens |
| `/autocompact 1M` | 1M | about 967K tokens |

In a local session, the status line's `used_percentage` counts input tokens against the auto-compact window, or against `context_window_size` when auto-compact is off. The docs add: "Before v2.1.336, `used_percentage` was a percentage of `context_window_size`" ([Status line](https://code.claude.com/docs/en/statusline#context-window-fields)).

The model configuration page lists no 95% trigger for these models: "Current models with a native 1M window compact near 400K tokens by default or later in some cases" ([Model configuration](https://code.claude.com/docs/en/model-config#default-auto-compact-thresholds)). Pages that give about 95% of the window as the trigger, such as [Context Window Management](context-window-dumb-zone.md), do not describe a 1M model on this default.

## Who gets 400K and who does not

The docs name the models: "These models include the Fable models, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later" ([Model configuration](https://code.claude.com/docs/en/model-config#default-auto-compact-thresholds)). Sonnet 4.6 and Opus 4.6 without extended context "compact at the 200K boundary". So do native 1M models when `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` is set.

Cases such as these four let a session run past 400K ([Model configuration](https://code.claude.com/docs/en/model-config#sessions-that-run-past-400k-on-auto)):

| Case | Window the session uses |
|---|---|
| More than about 180K tokens of system prompt, tools, and instruction files per request | Raised for that conversation |
| Resuming a conversation already past 400K tokens, such as with `claude --resume` | 1M until the conversation compacts |
| A Desktop scheduled task, a cloud scheduled task, or a session in a self-hosted environment | 1M |
| Claude Code before v2.1.334 | 1M |

The changelog and the docs table name different kinds of sessions. The docs table keeps Desktop scheduled tasks, cloud scheduled tasks, and self-hosted sessions at 1M, and the page never mentions `-p` for this default. The changelog lists `-p` and SDK runs among the sessions the change covers, with the same rollout note.

## Controls and precedence

[Model configuration](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window) states ordering rules, and the rows below follow them from strongest control down. Settings scopes rank, highest first, as managed settings, `--settings`, project local, shared project, and user ([Settings precedence](https://code.claude.com/docs/en/settings#settings-precedence)), and a window set in a higher scope beats one you save with `/autocompact`.

| Control | Scope | What the docs say |
|---|---|---|
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` | Scripts and cloud environments | "Unless Claude Code ignores the value, the variable takes precedence over the command, the flag, and the autoCompactWindow setting." |
| `claude --autocompact 500k` | One launch | The flag "overrides a window set in any settings scope, including managed settings" |
| `modelSettings` entry in managed settings | One model version, organization-wide | "The managed entry replaces the size a developer saved for that model." |
| `/autocompact 500k` | Current model, this and later sessions | Saves to user settings under the model in `modelSettings`. A higher-priority scope such as managed settings can still win. |
| `autoCompactWindow` in a settings file | Every model | A window saved with `/autocompact` "takes precedence over this key in the same file for that model" |

`/autocompact auto` returns to the tuned window, and `/autocompact` with no value shows the current one. The command and the flag accept 100K tokens or more as a plain count, a `k` or `M` suffix, or a bare number from 100 to 1000 meaning thousands.

The units differ between controls. The [model configuration page](https://code.claude.com/docs/en/model-config) warns: "A number with no suffix is read as that many tokens, so CLAUDE_CODE_AUTO_COMPACT_WINDOW=200 means 200 tokens even though /autocompact 200 means 200,000." A value that small draws a warning that it "reads as <N> tokens, so Claude Code treats it as the 100k minimum". Suffixed values such as `200k` in the variable need v2.1.304 or later ([Environment variables](https://code.claude.com/docs/en/env-vars)).

A size you save with `/autocompact` belongs to a model version: on your own machine, `/autocompact 1M` saves the size "for later sessions on that model version", and the docs advise: "Check again after you switch to a newer model, because Anthropic continues to evaluate auto for future models and can set a different window." A one-time prompt, "Autocompact now defaults to 400k tokens", offers Apply (all models), Apply for the current model only, or Keep. "If you close the prompt, no setting changes, so models on auto compact near 400K" ([Model configuration](https://code.claude.com/docs/en/model-config#answer-the-one-time-400k-prompt)).

## How it differs from the percentage override

`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` picks a point inside a window, while the controls above set the size of that window. The variable sets "the percentage (1-100) of the auto-compact window at which auto-compaction triggers". The docs add: "On native 1M models outside cloud sessions, it makes the default window 1M" ([Environment variables](https://code.claude.com/docs/en/env-vars)). So on those models, if you set no window of your own, the percentage applies inside a 1M window, not the 400K one.

## What a compaction keeps

Right after compaction, Claude Code "re-reads up to five of the files Claude has read or edited in the session, choosing the ones modified most recently. A file over 5,000 tokens comes back as a path reference without its content" ([Explore the context window](https://code.claude.com/docs/en/context-window#what-survives-compaction)). Idle compaction can also fire below your window: "A conversation you leave idle can still compact below the size you set" ([Model configuration](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)). See [Compact Before Cache Expiry](compact-before-cache-expiry.md) and [Per-Type Retention Policy for Agent Compaction](per-type-retention-under-compaction.md).

## Why it works

The reasoning is Anthropic's, and the sources cited here hold no evaluation behind it. The docs call `auto` "an auto-compact window that Anthropic tunes per model for the best cost and performance", and give one mechanism: "Your later requests are smaller when compaction runs sooner, so long sessions use fewer tokens." The notice the docs show for a session on auto at 400K says the session "now autocompacts near 400k tokens instead of 1m to lower the cost of long sessions". The docs give no measurement of task success at 400K against 1M, and they say "auto is the recommended setting, so you can keep working as you are" ([Model configuration](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)).

## When this backfires

- The working set is raw material. Compaction "summarizes the conversation history to fit the context window" ([Explore the context window](https://code.claude.com/docs/en/context-window#what-survives-compaction)), and Anthropic's own guidance warns that "overly aggressive compaction can result in the loss of subtle but critical context whose importance only becomes apparent later" ([Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)). Check any task that needs earlier tool output, such as a repo-wide migration or a log analysis.
- The prompt cache is hot. One paper notes that "A policy that frequently rewrites the trajectory can remove tokens while invalidating much of the reusable prefix", so a session may "process fewer tokens but charge more of them at the fresh-input rate". Its cost figures assume a cache discount, and its models are open-weight. The same paper's sweep found "Delaying compression generally helps in these sweeps", for Qwen on SWE-bench with thresholds of 10K to 20K tokens ([arXiv:2609.32961v1](https://arxiv.org/abs/2609.32961v1)). That is not Claude Code and not 400K against 1M, so it argues for measuring.
- The fixed prompt is large. Past about 180K tokens of system prompt, tools, and instructions the window is raised, and the docs advise "use fewer tools or shorter instruction files instead, because a smaller window can refill right after each compaction" ([Model configuration](https://code.claude.com/docs/en/model-config#sessions-that-run-past-400k-on-auto)).
- A size saved with `/autocompact` is per model version, so check it again after a model switch.
- Some sessions run past 400K. A user on 2.1.334 wrote in [anthropics/claude-code#113413](https://github.com/anthropics/claude-code/issues/113413): "my long agent sessions regularly reach 700–800K tokens". That is one report from one environment, not a measurement.
- A fleet that already sets `CLAUDE_CODE_AUTO_COMPACT_WINDOW` uses the size it sets, because the variable takes precedence over the command, the flag, and the `autoCompactWindow` setting, unless Claude Code ignores the value.

## Measure before choosing

Run `/autocompact` with no value to read the window ([Model configuration](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)). Then record the context size at each compaction in your own long sessions; [Per-Agent Compaction Windows for Orchestrator and Worker](per-agent-compaction-window.md) shows how to read `preTokens` from `compact_boundary` events. If your sessions end before 367K, the default changes nothing for you. If they cross it, run comparable tasks at 400K and at 1M and compare the outcome and the bill.

## Example

```text
/autocompact              # show the current window
/autocompact 1M           # full 1M on this model; compaction at about 967K
/autocompact auto         # return to the window tuned for the model
claude --autocompact 500k # one launch, any settings scope overridden
```

The first line checks the window, the second sets the full 1M for the current model version, and the third returns to the tuned window.

## Key Takeaways

- Plan around 367K when `auto` uses a 400K window and 967K on a pinned 1M, not around the window size.
- Check whether a case such as the four listed applies before you blame the default for a compaction you did not expect.
- A bare 200 means 200 tokens in `CLAUDE_CODE_AUTO_COMPACT_WINDOW` and 200,000 in `/autocompact`.
- Anthropic gives a cost reason for 400K and the cited sources give no evaluation, so decide with your own `preTokens` data.

## Related

- [Per-Agent Compaction Windows for Orchestrator and Worker](per-agent-compaction-window.md) — the subagent version of this control, and the `preTokens` check
- [Scoring a Compaction Policy on Latency and Billed Cost](compaction-policy-latency-and-cost.md) — the sweep behind the threshold and cache-cost numbers above
- [Compact Before Cache Expiry, Not at Context Pressure](compact-before-cache-expiry.md) — idle compaction, which can fire below your window
- [Manual Compaction as Dumb Zone Mitigation](manual-compaction-dumb-zone-mitigation.md) — compacting by hand before the automatic trigger
- [Compaction Re-Read Loop](compaction-re-read-loop.md) — what happens when the files a step needs cannot all sit below the trigger
- [Per-Type Retention Policy for Agent Compaction (Knowledge Triage)](per-type-retention-under-compaction.md) — what to protect when a compaction does run
