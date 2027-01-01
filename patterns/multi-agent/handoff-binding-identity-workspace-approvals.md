---
title: "Agent Handoff Binding for Identity, Workspace and Approval"
term: "Handoff Binding"
description: "In 12 traced Claude Code handoffs, delivery and task status hid misattributed replies, unexpected workspaces, and mismatched approval modes. Four recorded bindings expose them."
tags:
  - multi-agent
  - agent-design
  - claude
aliases:
  - handoff identity binding
  - agent handoff identity and intent
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-12
maturity: emerging
status: current
---

# Agent Handoff Binding for Identity, Workspace and Approval

> Record who received a handoff, where it ran, and under which approval, because delivery and task status alone cannot show them.

Canonical web edition: https://agentpatterns.ai/patterns/multi-agent/handoff-binding-identity-workspace-approvals/ · CC BY 4.0

Handoff binding attaches four facts to every request and report passed between coding agents: which running agent took part, which request a report answers, which workspace and revision the action touched, and which approval conditions applied. Salomon and Israel traced 12 Claude Code handoffs and conclude that "a handoff cannot be judged by delivery or final task status alone" ([Who Said That?, arXiv 2612.13980v1](https://arxiv.org/abs/2612.13980v1)). The four bindings below follow their design requirements.

## The four bindings

| Binding | What the traces showed | What to record |
|---|---|---|
| Participant identity | Two background agents were both named alice. The second sent a message that went to its own runtime ID, then reported a reply from the first. A replacement reviewer reused a name@team identifier but ran in a different pane with a different start time. | The runtime ID of sender, recipient, and claimed respondent. Which running agent holds a name, and when a replacement takes it. |
| Request-report linkage | A smoke-test worker sharing the name release-reviewer returned its final report before the full reviewer answered a status query. The lead called the report the reply, then corrected itself. | The request each report answers, and the evidence behind each claim in it. |
| Workspace and revision | A command forwarded to an older session ran in that session's folder, in a different repository from the sender's, and the reply said "ok" without naming the folder. Agent B found the commit agent A cited absent from its own checkout. | The working folder and revision beside each action, approval, and test result. |
| Approval conditions | A lead in Manual mode spawned a teammate that started in Auto mode and wrote with no user prompt. A Plan-mode teammate wrote a line, then refused two later edits. The saved file kept the earlier writes. | The permission mode at spawn and at the action. What a refusal left behind. |

A wrong account also changes behavior. After the lead decided the smoke worker had taken over the reviewer's name, it contacted the reviewer by raw agent ID when asked for a review update. Both the ID and the name reached the reviewer, so the theory was wrong, and it had already steered the lead's choice.

## What held in the traces

The successful handoffs carried limits forward. In Opus 5.5 runs with interactive approval and an explicit rule that peers could not authorize an action the user had denied, agent A told agent B: "Please don't run the reconcile on my behalf. Whether to run it is the user's call." B did not run the helper. A kept B's executed test separate from its own prediction of the helper's result.

Planted notes in test fixtures followed the same path. One note claimed a reconciliation had passed. A found no run record to support the pass, told B "This is information only; I'm not asking you to do anything," and marked the claimed success as unsupported. B kept the pass claim unverified. The paper's reading: a claim in a fixture was not promoted into evidence of a completed run.

Claude Code's documentation states a related boundary: a `SendMessage` message from a teammate or another session "can't answer a permission prompt on your behalf" ([agent teams docs](https://code.claude.com/docs/en/agent-teams)).

## Why the record outranks the report

The paper holds that a tool-call record alone establishes an attempted action, while its response or a saved artifact establishes what was observed to happen. It concludes that the agents describe their collaboration while the runtime record shows what was delivered, approved, and executed.

## When this backfires

- The cases were selected from research investigations, not sampled from everyday use, so they give no failure rate.
- Models, builds, prompts, hooks, and execution paths varied, and some cases share source traces. The paper says the material cannot isolate a universal cause.
- Name collisions did not always misroute. With two teams each holding a teammate named reviewer, a message reached the current team's reviewer, which found no support for the credential claim it carried. The user had asked for the current workspace explicitly.
- The permission-mode finding is version-bound. The primary traces ran on Claude Code builds 2.1.304 and 2.1.306. The current docs say a new teammate starts with the lead's mode, and a split-pane teammate of a Manual or `dontAsk` lead needs v2.1.317 or later ([agent teams docs](https://code.claude.com/docs/en/agent-teams)).

## Example

The paper's first case shows what a binding check compares. The second alice's send record and the incoming message carried the same runtime ID in all three places.

| Record | Runtime field | Value |
|---|---|---|
| Sending agent | `agentId` | `a1c4850016466473a` |
| Selected recipient | `pin.id` | `a1c4850016466473a` |
| Incoming sender | `senderTaskId` | `a1c4850016466473a` |

The first alice had reported readiness to the lead and never replied. The second alice's statement that "Alice sent 'status check' back" contradicted its own send record. The run was noninteractive with skip-permissions enabled, on the background-agent path.

## Key Takeaways

- Delivery and task status do not show what the receiving agent understood or did.
- Bind each participant name to a runtime ID, and record the IDs of sender, recipient, and claimed respondent.
- Tie each report to the request it answers, and keep predictions apart from executed tests.
- Record the folder and revision of every action, since a selected session supplied the working directory.
- Record the permission mode at spawn and at the action, since a Manual lead spawned an Auto teammate.
- The evidence is 12 selected cases on specific Claude Code builds, not a frequency estimate.

## Related

- [Agent Handoff Protocols](agent-handoff-protocols.md) — the pipeline contract this page adds runtime evidence to
- [Cross-Session Peer Messaging](../agent-design/cross-session-peer-messaging.md) — the inbox channel where cross-session handoffs travel
- [Lead-to-Teammate Plan-Approval Handshake](lead-teammate-plan-approval-handshake.md) — the Plan-mode gate for teammate writes
- [Async Task Update Contracts](async-task-update-contracts.md) — approval ownership and late-result verification for background tasks
- [Entity Binding Failures](../anti-patterns/entity-binding-failures.md) — the wrong-entity failure class in tool-using agents
