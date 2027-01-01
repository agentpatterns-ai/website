---
title: "Session Recap: Goal-Shaped Handoff at Context Boundaries"
term: "Session Recap"
description: "A structured, agent-authored artifact at compaction, resume, or fork boundaries that preserves goal-state rather than text-density — restoring why and what-next across discontinuities."
tags:
  - agent-design
  - context-engineering
  - pattern
  - tool-agnostic
aliases:
  - session handoff artifact
  - structured context recap
last_reviewed: 2026-06-12
maturity: adopted
---

# Session Recap: Goal-Shaped Handoff at Context Boundaries

> A session recap is an agent-authored, fixed-schema artifact written at a context boundary that preserves goal-state, not text-density, for the next turn to resume from.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/session-recap/ · CC BY 4.0

## What a recap is, and is not

A recap is the goal-shaped counterpart to compaction's text-density compression. [Compaction](../../context-engineering/context-compression-strategies.md) summarizes turns into prose to free context. A recap fires at a known boundary to produce a fixed-schema artifact, which the next turn reads as its starting context.

| Artifact | Trigger | Shape | Consumer | Scope |
|----------|---------|-------|----------|-------|
| Compaction summary | Context threshold (e.g. 85–95%) | Prose, text-dense | Same session, post-compression | History compression |
| [Progress file](../../observability/trajectory-logging-progress-files.md) (`todo.md`) | Every step (continuous) | File, incrementally updated | Agent + human, any turn | Running state |
| [Goal recitation](../../context-engineering/goal-recitation.md) | Every step (continuous) | Prose at context tail | Same session | Objective reinforcement |
| Session recap | Discrete boundary (compaction / resume / fork) | Fixed schema, goal-shaped | Next turn (agent) or returning human | Handoff |

Compaction answers "what happened, compressed?" Recap answers "why are we here and what's next?"

## When a recap earns its cost

Authoring a recap costs tokens. It pays off only under specific conditions:

- A natural boundary exists — compaction fired, the session was resumed after a pause, a fork was spawned for parallel work, or a scheduled checkpoint reached
- No continuous progress-file pattern already owns the same state — if the agent already maintains a `todo.md` every step ([goal recitation](../../context-engineering/goal-recitation.md)), a recap duplicates it
- The consumer is defined — an agent resuming needs different fields than a human returning to a stale terminal. Claude Code's `/recap` is framed as "context when returning to a session" ([Claude Code v2.1.108 changelog](https://code.claude.com/docs/en/changelog), April 14, 2026), where the consumer may be either

Outside these conditions, a recap adds a second surface of truth that can drift from existing state.

## Minimal schema

A goal-shaped recap preserves four fields — not observations, not tool outputs:

```yaml
# Written by the agent at the boundary; read on the next turn.
session_intent: >
  Refactor UserService to use dependency injection without changing
  public method signatures.
decisions_made:
  - Chose constructor injection over setter injection
  - Kept UserRepository interface; injected concrete DbUserRepository
open_questions:
  - Should session.py also migrate in this pass, or follow-up?
current_focus: Migrating UserService tests to mock the injected dependency
next_action: Run the updated test file and confirm all pass
```

The schema is small on purpose. [LangChain's analysis of DeepAgents context management](https://blog.langchain.com/context-management-for-deepagents/) reports that adding dedicated fields for `session_intent` and next steps to the DeepAgents summarization prompt improved performance on their targeted compression evals. A fixed schema gives the next turn a predictable handle.

## Who authors it, and when

The agent authors its own recap. The harness fires the authoring step at a detectable boundary:

```mermaid
graph TD
    A[Boundary detected] --> B{Boundary type}
    B -->|Compaction trigger| C[Author recap before summarise]
    B -->|Session resume| D[Author recap as first turn]
    B -->|Fork spawned| E[Author recap for child session]
    C --> F[Recap persisted + injected]
    D --> F
    E --> F
    F --> G[Next turn reads recap as starting context]
```

Claude Code implements the resume-return case directly: v2.1.108 added `/recap` as a manually invocable command and `CLAUDE_CODE_ENABLE_AWAY_SUMMARY` to force it when telemetry is disabled ([changelog](https://code.claude.com/docs/en/changelog)). Tool-agnostic harnesses replicate the primitive. They invoke the agent at the boundary with a prompt that names the schema fields, then persist the output to a known path (`.session/recap.md`, `session_intent.json`) for the next turn to read.

## Why it works

Compaction optimizes for information density. Continuity needs decision-density: why a choice was made, what is open, what comes next. These fields appear once in the trajectory and are cheap to discard during prose compression. The [objective-drift](../anti-patterns/objective-drift.md) anti-pattern captures the failure mode. A single-instance constraint dissolves in summarization while the repeated core task survives, so the agent keeps working on a subtly wrong objective.

A recap authored before compression preserves decision-density verbatim. The next turn reads it as seed context rather than reconstructing from compressed history.

## When this backfires

Recap is not always the right move. Conditions under which a recap is worse than no recap:

- Duplicates a continuous progress file. If the agent already maintains a `todo.md` or runs [goal recitation](../../context-engineering/goal-recitation.md) every step, a recap introduces a second surface of truth — the next turn now has two seeds that may disagree.
- Rigid schema outlives the task shape. The fixed fields (`session_intent`, `decisions_made`, `open_questions`, `current_focus`, `next_action`) work while they map to the work. When the task mutates mid-session — scope widens, a constraint emerges, the objective splits — the schema traps the agent in the old frame. Amp's handoff implementation explicitly rejects static compression in favor of letting users specify a new goal at the boundary ([Tessl analysis of Amp's handoff](https://tessl.io/blog/amp-retires-compaction-for-a-cleaner-handoff-in-the-coding-agent-context-race/), Nov 14 2025).
- Author predicts the wrong salience. The authoring agent decides what the next turn needs. If it classifies a needed detail as disposable, the recap locks in that omission — and the full history is already compressed behind it.
- Boundary is not real. If the authoring step fires every turn regardless of compaction/resume/fork, recap overhead compounds with no decision-density payoff — pure waste.

## Example

An agent midway through a multi-hour refactor hits its compaction threshold. Before summarizing, the harness invokes the recap step:

Before — compaction alone:

```
[Long prose summary of conversation turns, tool calls, and outputs.
Mentions the refactor goal repeatedly. The constraint "no public method
signature changes" appeared once, 20 turns ago, in the original brief.]
```

After — recap authored first, then compaction:

```yaml
# .session/recap.md — authored by the agent pre-compaction
session_intent: Refactor UserService to use dependency injection
hard_constraints:
  - Do not change any public method signatures
  - Changes limited to src/services/user_service.py and its tests
decisions_made:
  - Constructor injection pattern; interface unchanged
open_questions: []
current_focus: Running the test suite after injection wiring
next_action: If tests pass, commit; if not, diagnose the mock setup
```

After compaction the agent's first read is the recap. The `hard_constraints` block — specifically the method-signature rule — is still present verbatim, not paraphrased into the prose summary.

## Key Takeaways

- Recap is a goal-shaped artifact authored at a boundary; compaction is text-density compression run at a threshold
- The schema (intent, decisions, open questions, focus, next action) preserves decision-density that prose summarization discards
- Pay the token cost only at real boundaries — compaction, resume, fork — and only when no continuous progress file already owns the state
- Claude Code's `/recap` (v2.1.108, April 2026) is one concrete implementation; the tool-agnostic protocol is a fixed-schema write at a known discontinuity

## Related

- [Context Compression Strategies](../../context-engineering/context-compression-strategies.md) — the text-density compression recap complements
- [Objective Drift](../anti-patterns/objective-drift.md) — the failure mode recap addresses
- [Post-Compaction Re-read Protocol](../../instructions/post-compaction-reread-protocol.md) — restoring instruction fidelity after compaction, a sibling handoff
- [Goal Recitation](../../context-engineering/goal-recitation.md) — the continuous alternative for single-session runs
- [Agent Memory Patterns](agent-memory-patterns.md) — cross-session persistence, the layer above per-session recap
- [Session Initialization Ritual](session-initialization-ritual.md) — the ritual a recap feeds into on resume
- [Cross-Cycle Consensus Relay](cross-cycle-consensus-relay.md) — structured handoff artifacts for long-running loops across sessions
- [Clock-In / Clock-Out Protocol: Bracketed Session Continuity](clock-in-clock-out-protocol.md) — the bracketing protocol that authors a recap on clock-out and reads it back on clock-in
