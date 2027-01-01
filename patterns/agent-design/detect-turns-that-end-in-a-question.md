---
title: "Detecting Finished Agent Turns That Still Wait on a Question"
term: "Plain-Text Question"
description: "An agent that asks in prose can look finished while it waits. Use a question tool where one exists, and check the final message as a backstop."
tags:
  - agent-design
  - human-factors
  - tool-agnostic
last_reviewed: 2026-12-11
maturity: emerging
---

# Detecting Finished Agent Turns That Still Wait on a Question

> An agent that asks a blocking question in prose can look finished while it waits. Route it through a question tool or check the message.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/detect-turns-that-end-in-a-question/ · CC BY 4.0

This matters when you pick sessions by status and run more than you read. If you read every reply, you already see the question. The VS Code 1.150 release notes say agents sometimes ask a question such as "Should I also update the tests?" in plain text instead of using a question prompt. "This can make a session look finished and go unnoticed even though it still needs your response" ([VS Code 1.150](https://code.visualstudio.com/updates/v1_150)).

## Why it works

In the Claude Agent SDK, outside configurations such as `dontAsk` mode, a permission request or an `AskUserQuestion` call triggers your `canUseTool` callback, which "pauses execution until you return a response". The page contrasts this with "normal conversation turns where Claude finishes and waits for your next message" ([Agent SDK user input](https://code.claude.com/docs/en/agent-sdk/user-input)). A harness can record the first as a wait. A question written in prose arrives as the second, so the difference between done and blocked sits in the message text.

## Ask through the question tool

Where your harness has a question tool, instruct the agent to ask blocking questions through it. Then check where it is missing or overruled:

- Agent SDK subagents: "`AskUserQuestion` is not currently available in subagents spawned via the Agent tool" ([Agent SDK user input](https://code.claude.com/docs/en/agent-sdk/user-input)).
- `claude -p`: the run offers `AskUserQuestion` "only when it has a permission host" ([Claude Code hooks](https://code.claude.com/docs/en/hooks)).
- Codex Default mode: the [mode prompt at commit 55616cb](https://github.com/openai/codex/blob/55616cb8eac4e7e05162eed041442bc3e6854fba/codex-rs/collaboration-mode-templates/templates/default.md) keeps `request_user_input` for optional questions and bars it for permission requests. When explicit input is required for another reason "before progress can safely continue", it says to "Ask the user directly with one concise plain-text question instead."

That mode instructs plain text for such questions, so catch them from the message.

## Check the final message

VS Code ships a Preview of this check. Enable `sessions.list.needsYou.enabled` and "a Copilot decision model checks the last message of finished sessions and flags those that need your response" ([VS Code 1.150](https://code.visualstudio.com/updates/v1_150)). A flagged session shows the same icon as one waiting for input. Administrators can control the feature with the `ChatSessionsDecisionModels` policy.

Claude Code has the parts to build your own. A `Stop` hook receives `last_assistant_message`, which "contains the text content of Claude's final response". A prompt hook (`type: "prompt"`) has a Claude model judge the hook input. When it returns `ok: false` on `Stop` without `impossible: true`, "the reason is fed back to Claude and the turn continues" ([Claude Code hooks](https://code.claude.com/docs/en/hooks)). So a hook can ask whether the final message is a question that blocks the task, then send Claude back to ask it with `AskUserQuestion` in a session that offers the tool. This combination is untested.

In Claude Code, check what each signal documents. `claude agents --json` reports `state` for background sessions only:

| Signal | Documented meaning |
|---|---|
| `idle_prompt` notification | "Claude finished responding about 60 seconds ago and you haven't typed since" ([hooks](https://code.claude.com/docs/en/hooks)) |
| `claude agents --json` state `blocked` | "The session is waiting on you", for reasons that include "a question it asked" ([agent view](https://code.claude.com/docs/en/agent-view)) |
| `claude agents --json` state `done` | A session that finished its turn and is waiting for your next instruction ([agent view](https://code.claude.com/docs/en/agent-view)) |

The `idle_prompt` trigger is elapsed time, so it does not separate a finished task from a question. When it stops idle processes, the [agent view](../../tools/claude/agent-view.md) supervisor treats "A session that ended its turn by asking you a question" as "waiting for your next message" ([docs](https://code.claude.com/docs/en/agent-view)). That passage does not say whether the session reads `blocked` or `done`.

## When this backfires

- You watch one or two sessions. A flag adds little, and the VS Code check still "sends session titles and the last agent message to the decision model with your Copilot account" ([VS Code 1.150](https://code.visualstudio.com/updates/v1_150)).
- Your agent closes replies with optional offers. The check has to tell a blocking question from "want me to also do this?". The VS Code release note gives no accuracy or false-positive figure, so count wrong flags on your sessions.
- The question sits in an earlier message. A check that reads the last message does not see it.
- The run is unattended and could proceed on an assumption. A question Claude asks in a background session, in screen reader mode, or under Remote Control "waits until you answer it" ([Claude Code tools reference](https://code.claude.com/docs/en/tools-reference)). For that work, tell the agent to state its assumption and continue.

## Key Takeaways

- Before you triage by status, find out where each of your harnesses puts a blocking question.
- Keep the message check even where you instruct the agent to use the tool. The instruction cannot help in a session where the tool is absent.
- Decide per workload whether the agent should ask or assume. Unattended runs and attended ones need different instructions.

## Related

- [Agent Status Signals as Inference](agent-status-signals-as-inference.md) — what a status signal can claim from its own inputs
- [Calibrated Deciders for In-Loop Agent Decisions](calibrated-deciders-in-loop-decisions.md) — conditions for trusting a small model's verdict
- [Interactive Clarification for Underspecified Tasks](interactive-clarification-underspecified-tasks.md) — asking targeted questions when a task is underspecified
- [Agent View: Dispatch-Attach-Monitor Surface for Parallel Sessions](../../tools/claude/agent-view.md) — session states and row summaries in Claude Code
- [Developer as CPU Scheduler](../../human/attention-management-parallel-agents.md) — attention as the scarce resource with parallel agents
