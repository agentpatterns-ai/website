---
title: "Ticket Queues as Agent Work State Across Multiple Sessions"
term: "Ticket Queue as Agent Work State"
description: "A ticket queue suits agent work that outlives a session and has several readers. Exclusive claims and accurate status still need separate controls."
tags:
  - agent-design
  - memory
  - multi-agent
  - tool-agnostic
aliases:
  - ticketing system for agents
  - agent-managed ticket queue
last_reviewed: 2026-12-09
maturity: emerging
---

# Ticket Queues as Agent Work State Across Multiple Sessions

> Use a ticket queue when work outlives a session and several actors share it; exclusive claims and true status need separate controls.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/ticket-queue-agent-work-state/ · CC BY 4.0

A ticket queue keeps one record per work item, so agents and people can see what is open, held, blocked, or done. Use it when work outlives a session and more than one agent or person reads or writes it. No source cited here compares task outcomes for a ticket queue and a plain task file with real coding agents.

## Choose by who reads the state

| Who reads the state | Where to keep it |
|---|---|
| Teammates under one lead session | The session task list |
| A later session on one stream of work | A file in the repository |
| Separate agents, or people who unblock them | A ticket queue |

The table is our synthesis. A session task list can already act as a small queue. In Claude Code's experimental [agent teams](https://code.claude.com/docs/en/agent-teams), tasks can depend on other tasks. The list stays on disk after the session ends, under a session-derived name, for a configurable retention period. For later sessions, [Anthropic's long-running agent harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) used a [progress file](../../observability/trajectory-logging-progress-files.md), git history, and a JSON [feature list](../../instructions/feature-list-files.md).

A [LangChain post by Harrison Chase](https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents), which argues from examples and reports no measurements, sorts agent ticketing by who creates and who does the tickets:

| Direction | What the ticket communicates | Best for |
|---|---|---|
| Humans create, agents do | Task scope and "done" | Similar, verifiable tasks |
| Agents create, humans do | Blockers and approvals | Proactive agents needing approval |
| Agents create, agents do | Work breakdown | Long-horizon, autonomous goals |

The first row overlaps with [dispatching agents from an issue tracker](../../workflows/issue-tracker-agent-dispatch-surface.md). For the last, the post reports that agents in Factory's workstreams feature "create tickets for themselves - or for their subagents".

## Queue the work blocked on a person

The same post describes an agent LangChain built to help its sellers. It runs in the background and uses tickets to ask for help or approval. "Each rep has a dashboard where they can see all the tasks the agent is blocked on them for." OpenAI's [Symphony specification](https://github.com/openai/symphony/blob/be10a1b79df723d6d7612b5651c8522704dafb2e/SPEC.md) is a draft design for tracker-driven coding agents. In it, a successful run can end at a handoff state such as `Human Review`, not necessarily `Done`.

## What the record needs to hold

This list is our synthesis of the sources, offered as a starting point:

- a stable ID, the scope, and a done condition something can check
- a state, including blocked and awaiting review
- the claim holder, with an expiry or a release path
- the items that block this one
- a note of what changed, what was tested, and what is left

## What a ticket does not give you

### An exclusive claim

Something has to grant the claim to one agent. Agent teams use file locking. Symphony's orchestrator keeps claims apart from tracker states and "serializes state mutations through one authority to avoid duplicate dispatch". For a lease protocol on a tracker, see [labels as locks](../../workflows/labels-as-locks-pipeline.md).

A claim alone also leaves a gap. A [study of the grite coordination tool](https://arxiv.org/abs/2606.19616v1), written by its builder, compared three setups. The duplicate-work rate is the share of completions that redid a finished task. At 32 agents it was:

| Setup | Duplicate-work rate |
|---|---|
| No coordination | 0.78 |
| Advisory leases only | 0.64 |
| Leases plus shared task state | 0.00 |

A lease stops two agents working a task at once, but without a shared completion record an agent can redo finished work. These agents were not language models. The paper calls them "synthetic op-generators on an abstract task pool" and expects different magnitudes for real agents on real repositories.

### A true status

Status is a self-report until something checks it. The agent teams documentation names the stale case: "teammates sometimes fail to mark tasks as completed, which blocks dependent tasks." Anthropic's harness work saw the premature case, "Claude's tendency to mark a feature as complete without proper testing".

## Why it works

A ticket moves one item's state out of the context window into a record with its own identity. The next session can read it instead of rebuilding intent from the code. A [handoff study](https://arxiv.org/abs/2606.02875v2) measured that rebuilding cost on interrupted SWE-bench Verified tasks. In its main study a Qwen agent started each task, and Qwen, Gemma, or Devstral models took over. Summary notes and structured notes cut median agent events by 20% to 46% against a successor that got the task and repository but no history. The authors add that "Solved-rate effects are smaller and model-dependent". The study tested notes and raw traces, so applying it to tickets is an inference.

## When this backfires

- The work fits one session, so no later reader needs the record.
- One agent works a linear list. A repository file holds that state and is versioned with the code.
- You can hand over the raw trace. In the handoff study it cut median agent events by 57% to 59% against the same baseline. It also "often produces the strongest solved-rate improvements", especially for Devstral. Its median first prompt was 87k characters against about 10k for notes, and the authors call it "large, noisy, and unbounded".
- The tracker can drift from the repository, because either one can change without the other.
- Outsiders can file tickets that an agent with write access picks up. [Gate what starts an agent](trigger-level-agent-intake-gating.md) first.

## Example

The Symphony specification separates what the ticket says from who is working on it:

```text
Tracker states, for example:           Todo, In Progress, Human Review, Done
Claim states inside the orchestrator:  Unclaimed, Claimed, Running, RetryQueued, Released
```

It also filters the queue before dispatch. An issue needs an active state, a `dispatchable` flag from the tracker adapter, every required label, no existing claim, and a free concurrency slot.

The claim state lives in memory. After a restart the service does not restore running sessions or retry timers. It polls the tracker again, reuses preserved workspaces, and re-dispatches eligible work ([SPEC.md](https://github.com/openai/symphony/blob/be10a1b79df723d6d7612b5651c8522704dafb2e/SPEC.md)).

## Key Takeaways

- Name who has to read the state before you choose where it lives. A queue is for readers a file or session list does not reach.
- Budget for two controls on top of the queue: one that grants a claim and one that checks "done".

## Related

- [Handoff Skill: Structured Context Transfer Between Agent Sessions](handoff-skill-context-transfer.md) — a written handoff when one session passes work to the next
- [Labels as Locks](../../workflows/labels-as-locks-pipeline.md) — claim and lease protocol on an issue tracker
- [File-Based Agent Coordination](../multi-agent/file-based-agent-coordination.md) — lock files in a shared repository instead of a tracker
- [Code-Native Memory Substrates](code-native-memory-substrates.md) — Beads, a git-backed task graph for agents
- [Symphony Orchestration Spec](../../standards/symphony-orchestration-spec.md) — the tracker-driven agent service in the example
