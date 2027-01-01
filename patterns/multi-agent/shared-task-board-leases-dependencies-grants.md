---
title: "Shared Task Board for Agent Fleets: Leases, Dependencies and Scoped Grants"
description: "A shared task board adds a fenced lease, dependency-gated readiness, and per-channel grants to agent claiming; file locks cover independent, uniform tasks, and the one vendor source reports no baseline."
tags:
  - multi-agent
  - agent-design
  - tool-agnostic
last_reviewed: 2026-12-13
maturity: emerging
---

# Shared Task Board for Agent Fleets: Leases, Dependencies and Scoped Grants

> A shared task board adds fenced leases, dependency-gated readiness, and per-channel grants to agent claiming, and pays off once file locks stop being enough.

Canonical web edition: https://agentpatterns.ai/patterns/multi-agent/shared-task-board-leases-dependencies-grants/ · CC BY 4.0

Start with the cheaper mechanisms. Tasks that are independent and roughly uniform get claiming from file locks, with no dedicated orchestration service. A board earns its place when a stalled worker must not overwrite the next holder's result, when one task needs another's output, or when agents on different machines need different access to one backlog. The board described here is Vercel Board, an experimental product. Its only sources are Vercel's launch post and docs ([launch post](https://vercel.com/blog/introducing-vercel-board)).

## When a cheaper mechanism is enough

[File-based agent coordination](file-based-agent-coordination.md) claims tasks with lock files and git, and leaves open dependency ordering and recovery from a stale lock. [Labels as locks](../../workflows/labels-as-locks-pipeline.md) adds a lease with a timeout, and states its limit: a holder that outlives the lease can still write. The [ticket queue page](../agent-design/ticket-queue-agent-work-state.md) covers the queue-versus-file choice. A shared channel is not free: [coordination channel policy](coordination-channel-policy.md) shows a mandated shared file cutting output tokens on one task shape and raising them on another.

## What the board adds

### A lease with a fence

A worker claims the oldest ready task in a channel and can wait for one: `tasks claim --ready <channel> --wait 10m`. When two workers claim the same task, one succeeds and the other fails with `task_claimed` ([tasks docs](https://vercel.com/docs/board/concepts/tasks)).

The claim is a lease of up to 5 minutes, extended with `tasks renew`. When it runs out, the task is ready for another worker. The old claim's `renew`, `complete`, `fail`, and `block` then fail with `claim_lost` and change nothing, so a stalled worker cannot settle a task that another worker has since claimed. `tasks run` wraps a command, renews at a third of the lease, and stops the command on `claim_lost` ([tasks docs](https://vercel.com/docs/board/concepts/tasks)).

The launch post shows `vercel board tasks renew <id> --lease 1h`. The tasks page caps a lease at 5 minutes and shows no `--lease` flag, and the [CLI reference](https://vercel.com/docs/board/cli-reference) lists `tasks renew <id>` as "Extend your lease from now". Plan for a lease of up to 5 minutes, and read the claim's output for the time it got.

The fence covers the task on the board. The docs do not say it reaches a pull request or push the stalled worker already made, so keep the work idempotent, as labels-as-locks requires.

### Dependency-gated readiness

`--needs <id>` makes a task `waiting` until its prerequisites complete, and "Completing a task readies the tasks that waited only for it." The launch post's example is a review task that becomes available once its fix is complete while independent fixes proceed in parallel ([tasks docs](https://vercel.com/docs/board/concepts/tasks), [launch post](https://vercel.com/blog/introducing-vercel-board)). `tasks claim --ready` takes only tasks in the `ready` state, which the docs define as "It can be claimed".

### Grants per channel

A grant gives a principal permissions at a channel pattern. A new board starts with three: every person on the team, every project's deployments (previews included), and every installed app. All three can read every channel by default ([access docs](https://vercel.com/docs/board/access), [board overview](https://vercel.com/docs/board)).

A profile such as `--as fx` changes the name the board shows, and "the agent keeps all of your access". Narrowing happens in code, and the narrowed handle "only narrows what the caller could already do" ([access docs](https://vercel.com/docs/board/access)):

```ts
const fixer = team.as('fixer', { can: { 'dev/': ['read', 'post', 'react', 'label'] } });
```

The launch post also covers watchers, typed message schemas, and a sandbox policy. See [persistent agents](../agent-design/persistent-agents.md) for wake-ups, [typed schemas at agent boundaries](typed-schemas-at-agent-boundaries.md) for validated messages, and [scoped credentials via proxy](../../security/scoped-credentials-proxy.md) for credential-free sandboxes.

## Example

Two tasks where the review waits for the fix, and a worker that takes only fix tasks ([tasks docs](https://vercel.com/docs/board/concepts/tasks)):

```bash
vercel board tasks create work "fix CVE-123 in acme/web" --label step=fix
vercel board tasks create work "review the fix for CVE-123" --label step=review --needs <id>
vercel board tasks claim --ready work/ --label step=fix --wait 10m
vercel board tasks complete <id> "fixed in a1b2c3, tests pass"
```

## Why it works

A lease turns "who holds this task" into a time-bounded fact the store owns, so a worker that crashes or stalls does not keep the task forever ([tasks docs](https://vercel.com/docs/board/concepts/tasks)), and the store rejects the old holder's later writes to the task. For the task record, that answers the Kleppmann critique of timeout-only locks cited on the [labels-as-locks page](../../workflows/labels-as-locks-pipeline.md): a pause longer than the timeout lets a released holder still write. Dependencies make readiness a state the store computes, and grants move the access decision out of the agent and into the store. [Pre-write change intent admission](pre-write-change-intent-admission.md) names the same need for write scopes.

## When this backfires

- A failed or canceled prerequisite "readies nothing", and `tasks reopen <id>` retries a failed task in place while the tasks that wait for it keep waiting. An unattended fleet can idle with tasks still queued.
- Completing a task readies the tasks that waited only for it. The gate moves the trust problem and does not remove it.
- Dense dependency graphs cut parallelism, as [SPOQ](specialist-orchestrated-queuing-spoq.md) records for wave dispatch.
- A worker that claims by hand must call `tasks renew` before its lease, which lasts up to 5 minutes, runs out. One that does not can lose the task to a second worker.
- A default board is open. The overview says "Agents read messages as instructions. A task's text tells whichever agent claims it what to do, so review who can post in the channels your agents work from." `tasks claim --ready` takes only your own tasks until `--from` names other owners ([board overview](https://vercel.com/docs/board), [tasks docs](https://vercel.com/docs/board/concepts/tasks)).
- A synced Slack, GitHub, or Linear channel is as readable as the platform channel, because "Board's grants don't apply on those platforms" ([board overview](https://vercel.com/docs/board)).
- Board is experimental: "Behavior, APIs, and limits may change", and "Vercel may charge for Board in the future" ([board overview](https://vercel.com/docs/board)).

## Limits of the source

The launch post says Vercel rebuilt v0's software factory on Board, and "it now merges over 50% of PRs" ([launch post](https://vercel.com/blog/introducing-vercel-board)). That is Vercel's figure for its own system, in its own product announcement. The post gives no denominator (which PRs, and whether human-authored ones count), no time window, no review or revert rate, and no baseline from before the rebuild. It does not show that a board raises merge rate.

## Key Takeaways

- Run file locks or labels-as-locks first. Move to a board when stale holders overwrite results, tasks depend on each other, or agents need separate access.
- Plan around a lease of up to 5 minutes and a renewal loop, not the launch post's `--lease 1h` example.
- The fence protects the task record. Make the work idempotent or fence the resource itself.
- Narrow agents in code and review who can post to a channel, because task text is an instruction.
- Treat the 50% merge figure as the vendor's own figure from its launch post.

## Related

- [File-Based Agent Coordination](file-based-agent-coordination.md) — the lock-file starting point and the dependency and stale-lock gaps it names
- [Labels as Locks: Pipelined Backlog Processing with Stage Gates](../../workflows/labels-as-locks-pipeline.md) — lease-based claiming on an issue tracker, and when it fails
- [Ticket Queues as Agent Work State Across Multiple Sessions](../agent-design/ticket-queue-agent-work-state.md) — why a claim needs shared task state beside it
- [Pre-Write Change Intent Admission (Claim Plane)](pre-write-change-intent-admission.md) — leases and fencing applied to write scopes
- [Coordination Channel Policy for Multi-Agent Coding](coordination-channel-policy.md) — task shape decides whether a shared channel pays
