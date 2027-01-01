---
title: "Escape Hatches: Unsticking Stuck Agents"
term: "Escape Hatches"
description: "Pre-planned recovery paths for agents that loop, stall, or produce degrading output — interrupt, compact, reset, or scope-reduce to unstick a running agent."
aliases:
  - "Mid-Run Correction"
  - "Steering Running Agents"
tags:
  - workflows
  - agent-design
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: established
---

# Escape Hatches: Unsticking Stuck Agents

> Pre-planned recovery paths for agents that loop, stall, or produce degrading output.

Canonical web edition: https://agentpatterns.ai/workflows/escape-hatches/ · CC BY 4.0

!!! note "Also known as"
    Mid-Run Correction, Steering Running Agents. This page covers reactive, pre-built recovery mechanisms for stuck agents. For proactive human intervention — redirecting agents mid-task before they go off course — see [Steering Running Agents](../patterns/agent-design/steering-running-agents.md).

An escape hatch is a recovery path planned in advance so a looping, stalling, or degrading agent can be unstuck without discarding the whole session. Which one to reach for depends on the failure mode: interrupt and redirect when the goal is still reachable, then escalate through manual override, compaction, scope reduction, or a full context reset as the damage deepens.

## What "stuck" looks like

An agent is stuck when it repeats the same failing approach, produces output that degrades across attempts, fills context without forward progress, or hits an error it cannot resolve and keeps retrying. The failure mode matters: the right escape hatch depends on what is actually wrong.

| Symptom | Likely cause |
|---|---|
| Same error on every attempt | Missing tool access or a structural blocker |
| Progressively worse output | Context pollution — earlier bad turns contaminate later ones |
| Circular behavior | Instruction conflict or goal ambiguity |
| Slow and incomplete results | Context overflow — earlier content dropped from window |

## Escape hatches in order of cost

### 1. Interrupt and redirect

Stop the agent mid-task and give it a more constrained goal. If the agent is searching broadly to find something, redirect it to a more specific search or a different approach: "list the directory instead of searching."

This is the lowest-cost hatch — no context reset, no information loss. Use it first when the goal is still achievable but the current path is not working.

### 2. Manual override for a specific step

[Take over](../patterns/agent-design/steering-running-agents.md) the single step the agent cannot handle, then hand control back. If an agent cannot write a particular function correctly after two attempts, write it yourself and tell the agent to continue from there.

This keeps the session productive without abandoning work already done. It works well when the stuck point is isolated — one step in a longer task.

### 3. Compact the context

In Claude Code, `/compact` compresses the current session context while re-injecting CLAUDE.md and project instructions fresh from disk. [Claude Code documentation notes](https://code.claude.com/docs/en/memory#troubleshoot-memory-issues) that CLAUDE.md fully survives compaction — instructions given only in conversation do not.

Use `/compact` when:

- The session has run long and output quality has dropped
- Context usage is high but the session goal is still achievable
- You want to reduce context without losing the session's progress

After compaction, the agent has a cleaner working context and fresh instructions. It does not have the conversation history that may have introduced bad assumptions.

### 4. Scope reduction

Break the stuck task into smaller pieces. An agent that cannot complete "refactor the auth module" may complete "extract token validation into a separate function" without issue.

Scope reduction is useful when the stuck agent has a real [capability gap](../patterns/agent-design/task-feasibility-awareness.md) on the full task but can handle components of it. It also generates checkpoints — each smaller completion is a testable unit you can verify before proceeding.

### 5. Context reset (new session)

Start a fresh session when [context pollution](../patterns/anti-patterns/session-partitioning.md) is severe — many bad attempts have contaminated the conversation, or the accumulated context is large enough to affect reliability. Each Claude Code session starts with a fresh context window; [CLAUDE.md and project instructions reload automatically](https://code.claude.com/docs/en/memory).

Before resetting, note:

- What was tried and what failed, so you do not repeat it
- What partial work exists that the next session can build on
- What constraint or instruction needs to change before retrying

A context reset without this information repeats the same failure in a new window.

### 6. Checkpoint restore

If the agent made changes to files or state before getting stuck, roll back to the last known-good commit before retrying with a different approach. Use `git stash` or `git checkout` to restore the working state before the failed attempt.

This prevents the next session from inheriting broken state from the previous one — a common source of compounding failures.

## Build escape hatches into agent instructions

Ad-hoc intervention is reactive. Adding explicit escape hatch instructions to AGENTS.md or agent definitions makes them proactive:

```
If you cannot complete a step after 2 attempts, stop and report:
- What you tried
- What error or blocker you encountered
- What you believe is missing or wrong
Do not continue to the next step.
```

This instruction pattern converts a stuck loop into a structured escalation. The agent surfaces the failure with enough context for the human to choose a hatch, rather than spinning until the human notices.

The retry count (2 in the example) should match the task: some tasks warrant more attempts before escalation; others should escalate immediately. Set it based on how much context burn you can afford per task.

## Escalation: surface, do not abandon

When an agent escalates a failure, the output should be actionable:

- What task was attempted
- What approach was used
- What specific error or blocker was encountered
- What the agent believes is missing (tool access, information, instruction)

Vague escalation ("I couldn't complete this") makes the human re-investigate from scratch. Structured escalation lets the human pick the right hatch immediately.

## Programmatic escape hatches

Beyond human-triggered hatches, agent harnesses can enforce escape hatches automatically:

Turn limits — Claude Code sub-agents support a [`maxTurns`](https://code.claude.com/docs/en/sub-agents) field that caps agentic turns before forcing a stop. This is the simplest automated hatch: the agent returns whatever partial results it has when the limit hits.

Loop detection middleware — [LangChain's harness engineering approach](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/) uses a `LoopDetectionMiddleware` that tracks per-file edit counts via tool call hooks. After N edits to the same file, it injects context telling the agent to reconsider its approach rather than letting it continue the same failing path.

PreToolUse hooks — Claude Code [hooks](https://code.claude.com/docs/en/hooks) can validate tool calls before execution, blocking dangerous or repetitive operations. A validation script that exits with code 2 blocks the action entirely — useful for stopping agents from retrying operations that will always fail.

Replan gates — [The nibzard agentic handbook](https://www.nibzard.com/agentic-handbook) recommends hard interruption points: stop on unexpected tool use, stop if the diff exceeds N lines, stop on failing tests twice without narrowing scope. These deterministic checks prevent drift before it becomes a stuck loop.

Auto-compaction — Claude Code sub-agents [trigger automatic compaction](https://code.claude.com/docs/en/sub-agents#auto-compaction) as their context approaches the auto-compact window. This prevents context overflow from silently degrading output. To compact one subagent earlier, [set `autoCompactWindow` in its frontmatter](../context-engineering/per-agent-compaction-window.md). `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` also applies to subagents, but [on native 1M models outside cloud sessions it makes the default window 1M](https://code.claude.com/docs/en/env-vars).

## Error preservation versus error hiding

A common instinct when an agent fails is to clear the error and retry clean. [Manus found the opposite works better](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus): leaving wrong turns visible in context helps models avoid repeating the same mistakes. [Error preservation in context](../context-engineering/error-preservation-in-context.md) works best when the agent can see what already failed.

This applies to context resets too — when starting a new session after a failure, carry forward a summary of what was tried and what went wrong. A blank slate that repeats the same approach produces the same result.

## Anti-pattern: infinite retry

Letting an agent retry indefinitely is not a strategy — it is a resource burn. Every failed attempt adds to context, and context pollution compounds. The more the agent retries a doomed approach, the less context remains for a working one.

Set a retry ceiling in agent instructions and enforce it with [`maxTurns`](https://code.claude.com/docs/en/sub-agents) for sub-agents, [PreToolUse hooks](https://code.claude.com/docs/en/hooks) for tool-level validation, or CI timeouts for pipeline agents.

## When this backfires

Escape hatches assume interruption is low-cost. That is not always true. Recent work on interruptible agents — [InterruptBench](https://arxiv.org/abs/2604.00892) evaluates six strong LLM backbones on mid-task request revision, addition, and retraction, and reports that even advanced models struggle both to adapt to updated intents and to recover from mid-task changes. A practitioner could reasonably argue that for long-horizon tasks, letting a run complete and debugging afterward preserves more reasoning state than any mid-run intervention.

Concrete conditions where hatches are worse than the alternative:

- Long-horizon web or tool navigation with persistent side-effects — mid-run redirection leaves partially applied state (half-committed transactions, partially uploaded files) that the revised instruction rarely accounts for. Letting the original run surface its own failure produces a cleaner rollback point.
- Compaction during active multi-file reasoning — `/compact` discards conversational detail, including which files were read, which hypotheses were ruled out, and which edge cases the agent had already considered. If the stuck state is within a few turns of a solution, compacting can strand that work in an unrecoverable summary.
- Context reset when the failure cause is structural — starting a new session after a missing-permission or missing-tool failure repeats the same approach unless the root cause is fixed first. The reset costs context without changing the outcome.
- Scope reduction on tasks with cross-cutting constraints — breaking a refactor into smaller pieces can break invariants that only hold across the whole change, the same [tight-coupling hazard](monolith-to-subagents-refactor.md) that defeats naive decomposition (for example, renaming an API surface in one file while leaving callers in another). The smaller pieces pass individually and fail as a set.

If any of these conditions apply, prefer fixing the blocker out-of-band and resuming the original run over interrupting it.

## Example

An agent tasked with migrating a database schema hits a permissions error on `ALTER TABLE`. It retries the same command three times, each failure adding error output to context.

Hatch 1 — Interrupt and redirect: Stop the agent. Tell it to run `SHOW GRANTS FOR CURRENT_USER` instead, so it discovers the missing privilege.

```
> You don't have ALTER permission on this database. Run SHOW GRANTS to check
> your current privileges, then report what's missing.
```

The agent runs the command and reports it lacks `ALTER` on the `production` schema.

Hatch 2 — Manual override: Grant the permission yourself (`GRANT ALTER ON production.* TO 'agent_user'`), then tell the agent to continue from where it stopped.

Hatch 3 — Compact: After three failed attempts, context is cluttered with error traces. Run `/compact` to compress the session. The agent restarts with clean context and the CLAUDE.md instructions re-injected, but retains awareness of the task goal.

Hatch 4 — Scope reduction: The full migration includes schema changes, data backfill, and index rebuilds. Break it into three separate tasks. The agent completes the schema change first, you verify, then proceed to backfill.

Hatch 5 — Context reset: After extended debugging, the session context is too polluted to recover. Start a new session with a note:

```
Previous session failed on ALTER TABLE — root cause was missing permission.
Permission is now granted. Resume migration from step 3: backfill staging_events.
```

Hatch 6 — Checkpoint restore: The agent's earlier attempt wrote a partial migration file that breaks the schema. Roll back before retrying:

```bash
git stash  # preserve the agent's partial work for reference
git checkout -- db/migrations/  # restore last known-good state
```

Then start a new attempt with the corrected approach.

## Key Takeaways

- Match the escape hatch to the failure mode — context pollution needs a reset; a blocked step needs a manual override
- `/compact` cleans context without losing session progress; CLAUDE.md re-injects automatically
- Build escalation instructions directly into agent definitions so agents surface failures structurally rather than spinning
- Before a context reset, document what failed and why — a fresh session repeating the same approach produces the same result
- Automate escape hatches where possible — `maxTurns`, [loop detection](../observability/loop-detection.md) middleware, and PreToolUse hooks catch stuck states without human intervention

## Related

- [Steering Running Agents](../patterns/agent-design/steering-running-agents.md) — proactive mid-run redirection techniques
- [Human in the Loop](human-in-the-loop.md) — human intervention patterns and manual override workflows
- [Agent Debugging](../observability/agent-debugging.md)
- [Continuous Agent Improvement](continuous-agent-improvement.md)
- [Error Preservation in Context](../context-engineering/error-preservation-in-context.md) — keeping failed actions visible as negative examples
- [Escalation Channels: A Reporting Tool Instead of a Reward Hack](../patterns/agent-design/escalation-channels-defect-disclosure.md) — the tool-level form of the escalation instruction above, measured against a prompt-only baseline
