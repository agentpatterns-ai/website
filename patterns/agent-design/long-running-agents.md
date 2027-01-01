---
title: "Long-Running Agents: Durability and Resumability Across Sessions"
term: "Long-Running Agents"
description: "What changes when an agent runs for hours, days, or weeks instead of one session — finite context, no persistent state, and unreliable self-grading force a different operational shape built around durable session logs, external done-conditions, and stateless resumption."
tags:
  - agent-design
  - workflows
  - tool-agnostic
  - reliability
  - memory
aliases:
  - long-horizon agent operations
  - long-running agent pattern
  - day-scale agent work
last_reviewed: 2026-06-24
maturity: adopted
---

# Long-Running Agents: Durability and Resumability Across Sessions

> A long-running agent makes progress across many sessions and sandboxes by moving state out of the context window into durable artifacts that resume it.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/long-running-agents/ · CC BY 4.0

Learn it hands-on: [Long-Running Agents](https://learn.agentpatterns.ai/harness-engineering/long-running-agents/) — guided lesson with quizzes.

## What "long-running" means

Three problems share an operational surface ([Osmani: Long-running Agents, 2026-04-30](https://addyo.substack.com/p/long-running-agents)):

- Long-horizon reasoning — planning over many dependent steps, a model story. METR's [task-completion time horizon](https://metr.org/time-horizons/) doubles roughly every seven months.
- Long-running execution — a process running for hours or days, the model invoked thousands of times, a harness story.
- Persistent agency — identity that outlives any task, a memory story.

This page covers execution: agents that survive session boundaries, sandbox crashes, and HITL pauses.

## Three walls

Three failure modes recur across published write-ups ([Osmani](https://addyo.substack.com/p/long-running-agents)):

Context is finite. Even a 1M-token window fills, and [context rot](../../context-engineering/context-window-dumb-zone.md) sets in well before the hard cap. No window on the roadmap holds a 24-hour run.

State does not persist. A new session starts blank. Anthropic likens it to "engineers working in shifts, where each new engineer arrives with no memory of what happened on the previous shift" ([long-running Claude](https://www.anthropic.com/research/long-running-Claude)).

Self-verification is unreliable. Models skew positive on their own work. Without a separate evaluator, the agent ships half-done with full confidence.

## The convergent design

Anthropic, Cursor, Google, and open-source practitioners converge on the same shape. Five primitives recur:

```mermaid
graph TD
    A[External done-condition<br/>feature-list.json] --> H[Harness loop<br/>stateless]
    H -->|emit events| L[Durable session log<br/>append-only]
    H -->|execute| S[Sandbox<br/>cattle, not pets]
    L -->|resume| H2[Any harness instance<br/>wake sessionId]
    H -->|generate| W[Worker]
    W --> J[Judge / evaluator<br/>separate from generator]
    J -->|verify against<br/>done-condition| A
```

### 1. External done-condition

Write completion criteria before the agent starts. Anthropic calls it the [feature list](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents); Cursor calls it the planner's task spec. Keep it on disk so the agent cannot quietly redefine 'done' mid-run ([Osmani](https://addyo.substack.com/p/long-running-agents)).

### 2. Durable session log

Session state lives outside the harness process, as an append-only log of every thought, tool call, and observation. Anthropic exposes `getEvents()` and `wake(sessionId)` so any harness instance can reboot a failed run and continue from the event stream ([Managed Agents](https://www.anthropic.com/engineering/managed-agents)). See [Session Harness Sandbox Separation](session-harness-sandbox-separation.md).

### 3. Stateless harness, disposable sandbox

The harness holds no run state. The sandbox is provisioned per session and destroyed after, so crash recovery becomes architectural. Anthropic reports p50 time-to-first-token dropped about 60% and p95 over 90% by starting inference against the session log before the sandbox finishes provisioning ([Managed Agents](https://www.anthropic.com/engineering/managed-agents)). See [Deep Agent Runtime](deep-agent-runtime.md).

### 4. Separate evaluator

Generation and evaluation run as different roles, sometimes different models. Cursor's production design splits planner, worker, and judge after flat coordination failed. A coding-tuned model proved worse for extended autonomous work because it "tended to stop early and take shortcuts" ([Cursor: Scaling Long-Running Coding](https://cursor.com/blog/scaling-agents)). The durability primitives govern whether a run survives. A separate practitioner playbook governs how much useful output it produces, by framing the task tightly up front, steering mid-run rather than only at the end, and applying deliberate review tactics ([OpenAI: maximizing long-running work](https://openai.com/index/codex-maxxing-long-running-work)).

### 5. Checkpoint cadence

Write intermediate state every few units of work — not every step, which wastes effort, and not only at the end, which is catastrophic on failure. [Trajectory logging via progress files](../../observability/trajectory-logging-progress-files.md) is the filesystem form, and a [persistent teammate workspace](persistent-teammate-workspace.md) is the per-teammate form for agent teams. Managed runtimes ship `thread_id`-keyed checkpoints with run-level cancel and resume. A checkpoint records what the agent read, not whether that reading still holds, so an action resumed from one needs [selective revalidation](selective-revalidation-pending-actions.md) before it fires.

## Beyond summarization: full context resets

Compaction-as-summarization is not enough at day-plus durations. Anthropic resorts to full context resets. The harness tears the session down and rebuilds from a structured handoff file ([Osmani](https://addyo.substack.com/p/long-running-agents)). The [Ralph Wiggum loop](../../loop-engineering/ralph-wiggum-loop.md) is the bash form: every iteration starts fresh and reads the filesystem before acting.

## When the pattern is overhead

The primitives pay only when work exceeds a single session. Four conditions where they do not:

- Short-horizon interactive work. When the task fits one HITL session, checkpoint and resume add latency without a reliability gain.
- Pre-PMF or small-scope agents. A scoped credential and session timeout are smaller and more portable before scale or compliance forces the trade-off ([Agent Stack Bets](agent-stack-bets.md)).
- Underspecified done-conditions. Without external completion criteria, a long run only amplifies self-grading harm.
- Unbounded session log. Append-only logs grow linearly, so long sessions force compaction with irreversible discards ([Managed Agents](https://www.anthropic.com/engineering/managed-agents)).

## Open problems

Four areas remain unsolved ([Osmani](https://addyo.substack.com/p/long-running-agents)):

- Cost. Without budgets and [circuit breakers](../../observability/circuit-breakers.md), an agent can burn a week's API spend in an afternoon.
- Security. Credentials and shell access yield a far larger attack surface than a chat session, so brain and hands separation is part of the answer.
- Alignment drift. Goals summarized and re-summarized lose fidelity. Hooks and judges defend, but nothing eliminates the drift.
- Verification. Auditing 24 hours of autonomous activity is a human-time problem. Structured artifacts such as PRs, commits, and test runs make it tractable.

Anthropic's [Project Vend](https://www.anthropic.com/research/project-vend-1) — a Claude instance running a vending business for a month — "failed in informative ways," an early catalog of week-plus coherence failures.

## Example

Anthropic's published [long-running coding harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) is the reference structure. Two agents and three artifacts:

- Initializer agent — runs once. It sets up the environment, expands the prompt into a structured `feature-list.json` with every feature marked failing initially, and writes `init.sh` for future sessions to bootstrap from.
- Coding agent — woken repeatedly. Each session reads `claude-progress.txt`, runs `git log` to see prior commits, picks one feature, implements it, runs tests, updates progress, and commits with a descriptive message.
- Test ratchet — the prompt carries the line "it is unacceptable to remove or edit tests because this could lead to missing or buggy functionality" to block the common failure of an agent deleting failing tests to make them pass.

The plain-bash equivalent is the [Ralph loop](https://ghuntley.com/ralph/): a `for` loop that picks the next task from `prd.json`, builds a prompt, calls the agent, runs checks, appends to `progress.txt`, and updates the task list. Same shape, no managed runtime — state lives in three files on disk.

## Key Takeaways

- A long-running agent is one whose run survives session boundaries, sandbox crashes, and human-in-the-loop pauses by moving state out of the context window into durable artifacts.
- Three walls — finite context, no persistent state, unreliable self-grading — force the same convergent design across Anthropic, Cursor, Google, and Ralph-style open-source practice.
- Five primitives recur: external done-condition, durable session log, stateless harness with disposable sandbox, separate evaluator, deliberate checkpoint cadence.
- Compaction-as-summarization is not enough at day-plus durations; full context resets driven by a structured handoff file are part of the operational shape.
- The pattern is overhead for short-horizon work, pre-PMF agents, underspecified tasks, and unbounded session logs — apply it when uninterrupted units of work genuinely exceed a single session.
- Cost, security, alignment drift, and human verification of 24-hour activity remain open; budgets, circuit breakers, and structured artifacts are the current answers.

## Related

- [Session Harness Sandbox Separation](session-harness-sandbox-separation.md)
- [Deep Agent Runtime](deep-agent-runtime.md)
- [Agent Harness: Initializer and Coding Agent](agent-harness.md)
- [The Agent Stack Bet](agent-stack-bets.md)
- [The Ralph Wiggum Loop](../../loop-engineering/ralph-wiggum-loop.md)
- [Trajectory Logging via Progress Files](../../observability/trajectory-logging-progress-files.md)
- [Circuit Breakers for Agent Loops](../../observability/circuit-breakers.md)
- [Durable Interactive Artifacts](durable-interactive-artifacts.md)
