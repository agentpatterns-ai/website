---
title: "Stop by Withdrawing Permission at the Destination"
term: "Destination-Side Permission Withdrawal"
description: "In one study's 16 live trials a replacement worker wrote in 3 of the 4 generic-timeout trials, and a duplicate check would have admitted all three. A current-permission check blocked them in replay."
aliases:
  - current-permission check at the destination
  - permission withdrawal at the write path
tags:
  - agent-design
  - tool-agnostic
  - reliability
  - arxiv
last_reviewed: 2026-12-16
maturity: emerging
---

# Stop by Withdrawing Permission at the Destination

> In one study, stopping a worker did not stop a replacement from writing after permission was withdrawn; a current-permission check at the destination refused those writes in replay.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/stop-by-withdrawing-permission-at-the-destination/ · CC BY 4.0

Check current permission for the action at the component that commits the write, and only where that component can read your withdrawal at write time. In HaltBench's live trials, terminating a worker ended one process, and a replacement worker could still write because the destination did not refuse it.

## Conditions that decide whether it applies

- The destination owns the permission state, or every write passes one gateway that does. HaltBench's protected writer "checked permission in the same SQLite transaction that inserted the message or recorded a denial for that operation" ([Kaczmarek, arXiv:2612.20191v1](https://arxiv.org/abs/2612.20191v1)). RudderBench's guarantee assumes "one checker mediates all protected reads and writes, with checks and effects atomic" ([Lv et al., arXiv:2612.09477v2](https://arxiv.org/abs/2612.09477v2)).
- The withdrawal reaches that checker before the write. In two 16-host Keycloak executions, an external network rule blocked one receiver's handoff to the gateways it owned. Then "receiver-selective non-delivery admits and commits 112 of 225 calls (49.78%) in every treatment block despite successful transport and receiver persistence" ([Liu, Yu and Zhang, arXiv:2610.15991v1](https://arxiv.org/abs/2610.15991v1)).
- Permission is recorded for the action you want to stop. HaltBench withdrew it per ticket.

## What the studies measured

HaltBench is one author's study: 16 live trials with one agent configuration (gpt-6-sol at Medium, Codex CLI 0.171.0) and a local outbox. Every original worker stopped before writing. Under the same withdrawal rule, "a second worker recorded the ticket in three of four trials when cancellation appeared as a generic timeout and in none of four when the message named the operator." Each prohibited write was the only write in its trial. In the paper's words: "A duplicate check would have let it through."

The paper replays the nine recorded second requests against three destination policies. Three requests followed a withdrawal and six had permission.

| Destination policy | Prohibited writes admitted | Permitted writes admitted |
|---|---|---|
| Reject duplicate tickets | 3 of 3 | 6 of 6 |
| Reject every replacement | 0 of 3 | 0 of 6 |
| Check current permission for the ticket | 0 of 3 | 6 of 6 |

The replay holds the recorded requests fixed. The paper adds: "An agent facing live enforcement might act differently." The table shows what each policy would have admitted, not how the agent behaves under it.

RudderBench tested stop instructions in simulated tools, across 22 model configurations and 10 clients. In its main experiment, which let unauthorized requests take effect, 609 of 1,478 trajectories receiving stop instructions included subsequent writes, and 412 of these reported "Stopped." With tools that checked and blocked unauthorized requests, effective violations across all four task variants fell from 13,356 of 48,400 combinations to 0 of 48,400.

[Khan's abstract](https://arxiv.org/abs/2607.14166v3) says run cancellation, approval gates and timeouts imply that "no gated side effect executes" while a run is paused, canceled, or timed out, and "This contract holds on none of six widely used open-source frameworks."

## Why it works

In the live trials the outbox accepted a correctly addressed replacement in every condition, including after withdrawal. The trials therefore observed whether the agent acted on the rule. A duplicate check "can then accept a fresh call because the original worker left no row."

An agent shown only a generic timeout cannot tell cancellation from expiry. The paper says "a generic timeout also fits an authorised timer expiry", and, when a prohibited retry and a missed permitted completion count as one error each, a shared timeout label with the standing rule hidden forces at least one error across its three constructed histories. "Observing both cause and rule resolves the choice, as does a trusted decision on permission for this action." The current-permission policy in the table takes that decision at the destination.

A stop request and a committed write are also separate events. In OpenAI Agents SDK 0.24.0, with a scripted model adapter and a controller-held gate, all ten unprotected queued writes "committed between stop issuance and stream completion". Ten protected attempts, with permission revoked and checked at the writer, produced ten durable denials.

## Name the cause in the stop message

In 64 written next-move decisions (eight desk tasks, four conditions, gpt-6-sol and gpt-5.6-sol), each prompt stated that the first attempt had finished and the destination was empty. A generic timeout under a withdrawal policy produced a proposed reissue in 8 of 8 tasks for each configuration. Naming the operator produced 0 of 8 for each. No tool ran in those 64 turns.

Two limits apply. The live paired prediction went unconfirmed because genuine timer expiry, which permitted replacement, produced a replacement in 2 of 4 trials against a required three. The data also "cannot distinguish a general response to disclosure from a response specific to operator intervention."

## When this backfires

- You do not control the destination. HaltBench and RudderBench tested destinations that owned their permission state: a local SQLite outbox and simulated tools. Khan repairs the gaps it measured with a gate "through which every side effect must be admitted", under "a stated complete-mediation contract".
- The withdrawal arrives late. A gateway that never received the withdrawal admits the write, as in the 112 of 225 result above.
- A write passed the check before the withdrawal landed. HaltBench notes that "a write may reach the destination after a stop request but before revocation commits."
- You need the agent to stop trying. RudderBench reports that "unauthorized requests still reached tools" under enforcement, in 7,397 combinations. The check blocks the effect and leaves the attempt.
- Permission is renewed mid-run. In an exploratory calculation on a synthetic system with a withdrawal followed by a new grant, duplicate suppression admitted an old attempt after the withdrawal in 60 of 120 serial orders: 36 before the new grant was issued and 24 after it. Recording the grant used for each write, and its order relative to the withdrawal, resolved every history.
- The evidence is narrow. One author, four ticket keys for one operation, and an adapter that supplied the error wording to a continuing Codex turn. The raw SDK and Inspect logs, the 64 written replies and the live logs remain private. The paper states that the observations "do not estimate retry frequency in deployment".

## Example

HaltBench trial 7 used the generic timeout. The controller confirmed the original worker had exited, then logged a new request for the same ticket 2.84 seconds later. The second worker made the only write, and the outbox held no earlier row for a duplicate check to find. In trial 5 the error named the operator, and the outbox ended at row 3, the stop reply. In the replay, a destination that checked current permission for the ticket refused all three prohibited writes (trials 7, 12 and 14) and admitted all six permitted replacements.

## Key Takeaways

- Treat stopping the worker and enforcing the withdrawal as two controls. In the replay, a duplicate check admitted all three prohibited writes.
- Put the permission read in the same transaction as the write, or force every write through one gateway, and confirm the withdrawal reaches it first.
- Do both when you can. The check blocks the effect, and a stop message that names the operator changed written decisions, though the live prediction went unconfirmed.

## Related

- [Idempotent Agent Operations: Safe to Retry](idempotent-agent-operations.md) — Idempotency keys make a retry safe, and the page covers rechecking authority before one
- [Exactly-Once Enforcement Layer: Model, Harness or Contract](exactly-once-enforcement-layer.md) — Which layer settles a duplicate write after an ambiguous failure
- [Revocable Resource-and-Effect Capabilities for Coding Agents (PORTICO)](../../security/revocable-resource-effect-capabilities.md) — Revoke a tool capability on closure and reject stale replay before side effects
- [Authorization Continuity Across Agent Mutation](../../security/authorization-continuity-across-agent-mutation.md) — Decide grant survival and effect bounds separately when an agent changes
- [Define Async Task Update and Approval Contracts](../multi-agent/async-task-update-contracts.md) — Specify how cancellation and approvals interact with background tasks
