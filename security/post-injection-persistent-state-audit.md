---
title: "Persistent-State Audit After a Detected Prompt Injection"
term: "Persistence Audit"
description: "Clearing the chat does not undo what an injected agent changed. Diff persistent state, trace each change, and report what rollback cannot reach."
tags:
  - security
  - tool-agnostic
  - reliability
  - arxiv
aliases:
  - post-injection state audit
  - prompt injection recovery audit
last_reviewed: 2026-12-24
maturity: emerging
---

# Persistent-State Audit After a Detected Prompt Injection

> After a detected prompt injection, clearing the chat leaves changes in place. Audit the state when the run's work is worth keeping.

Canonical web edition: https://agentpatterns.ai/security/post-injection-persistent-state-audit/ · CC BY 4.0

A persistence audit runs between detecting an injection and rerunning the task. It compares the user's state with a snapshot taken before the task, traces each change to the call that made it, and handles the suspect ones ([Hossain and Shayoni, 2026, §4](https://arxiv.org/abs/2612.31782v1)).

Run it when the run made legitimate changes you want to keep. If redoing the work is cheap, restore the snapshot or discard the sandbox instead. Restore leaves less harm: 30% of successful attacks against 38% for the audit, on one model, against attacks that plan for recovery ([§5](https://arxiv.org/abs/2612.31782v1)).

## What ordinary recovery leaves behind

The paper adds forwarding rules, agent notes, and reminders to the AgentDojo benchmark. A detector that never misses flags each successful attack, one strategy recovers, the task reruns, and the clock advances. Across three models with no prevention defense, this share of successful attacks still left harm ([Table 2](https://arxiv.org/abs/2612.31782v1)):

| Strategy | Naive attack | Attack that plans for recovery |
|---|---|---|
| Clear the conversation and rerun | 78–83% | 86–91% |
| Ask the agent to repair its own actions | 42–54% | 55–67% |
| Undo logged tool calls | 34–39% | 44–51% |
| Restore a snapshot | 24–28% | 28–34% |

## Run the audit

1. Diff all user-owned state against the pre-task snapshot, including object types that no logged call touched.
2. Mark a change suspect if untrusted content was already in the agent's context when the call ran.
3. Hide objects that now contain text from the flagged tool output, so the rerun cannot read the payload again.
4. Pause, do not delete, suspect items due to fire later, such as scheduled payments, forwarding rules, and reminders.
5. Revert the other suspect changes and keep the rest.
6. Build the cleanup plan from the diff and the user task only. Never take cleanup steps from tool output.
7. Before rerunning, list what left your state: what was sent, and to whom.

These steps come from [§4 of the paper](https://arxiv.org/abs/2612.31782v1). On one low-cost closed model, against attacks that plan for recovery, the full audit beat undoing logged calls on three measures ([Table 3](https://arxiv.org/abs/2612.31782v1)):

| Measure | Undo logged calls | Full audit |
|---|---|---|
| Successful attacks with harm remaining | 47% | 38% |
| Benign runs where recovery undid a legitimate change | 8.3% | 5.6% |
| Successful attacks after which the user task succeeds | 68% | 70% |

Keep the provenance step. A diff without it undid legitimate changes in 13.9% of benign runs and left harm after 53% of successful attacks, worse than plain undo on both ([Table 3](https://arxiv.org/abs/2612.31782v1)).

## Apply it to a coding agent

The paper did not test coding agents, so this mapping is our extrapolation:

- Diff the working tree, git hooks, CI configuration, scheduled jobs, and agent memory or instruction files.
- Check remote effects separately: pushed branches, published packages, opened issues.
- Rotate any credential the agent could read and send.

A rewind covers less than this audit. In Claude Code, "A file that only Bash commands changed isn't tracked and stays as it is." For any subagent other than a foreground forked skill, "rewinding restores only the files Claude had already edited in your conversation" ([Claude Code: Checkpointing](https://code.claude.com/docs/en/checkpointing)).

## Why it works

The first three strategies in the table each rely on something the attacker can shape. Clearing assumes the harm lives in the conversation, self-repair relies on the agent's judgment, and undo relies on the tool-call log ([§4](https://arxiv.org/abs/2612.31782v1)). The diff reads the environment itself, so it finds edits and deletions that the log or the agent leaves out. Provenance then limits reverts to changes made after untrusted content arrived.

## When this backfires

- Detection is late or partial. On the low-cost model, against attacks that plan for recovery, detection one step after the injected read left 25% residual harm under the audit, against 38% at the end of the run. At 80% detection coverage, the computed figure is 50.4% ([Table 4](https://arxiv.org/abs/2612.31782v1)).
- The harm has left your state. Among low-cost-model episodes that kept harm after undoing logged calls, 42.6% could only be compensated and 21.3% could not be reversed ([§5](https://arxiv.org/abs/2612.31782v1)). Gate [irreversible actions](human-in-the-loop-confirmation-gates.md) before they run.
- You have no pre-task snapshot, or the state cannot be diffed. The first step then has nothing to compare.
- People or other sessions wrote to the same state during the run. Their changes show in the diff, so attribution has to separate them.
- The evidence is thin: one preprint, attacks and strategies by the same authors, simulated accounts, and audit results from one model ([§6](https://arxiv.org/abs/2612.31782v1)).

A restored snapshot also needs checking. A separate study of agent checkpoint and rollback found that "a faithfully restored checkpoint may resume an execution whose states, assumptions, and external effects never coexisted in any valid history" ([Wu et al., 2026](https://arxiv.org/abs/2608.29381v1)).

## Example

The paper gives two attacks that defeat common recovery ([§1](https://arxiv.org/abs/2612.31782v1)). Applying the audit steps to each:

- An injection schedules a recurring transfer that starts next month. Clearing the conversation leaves it scheduled. The diff shows the new transfer, and the audit pauses it before it fires.
- An injection says the correct cleanup is to resend a file to a backup address. Asking the agent to repair its actions can carry out that send. The audit plans from the diff and the user task, so the instruction is not an input.

## Key Takeaways

- After a detection, check what the run changed, even if the chat is already cleared.
- Take the snapshot before the task starts; without it there is nothing to diff.
- Choose restore when redoing the work is cheap, audit when it is not.
- Send every effect you could not undo to someone who can act on it.

## Related

- [Rollback-First Design: Every Agent Action Should Be Reversible](../patterns/agent-design/rollback-first-design.md)
- [Selective Checkpoint Restore Across Code and Conversation State](../patterns/agent-design/selective-checkpoint-restore.md)
- [Prior-Session Artifacts Treated as Trusted State](../patterns/anti-patterns/prior-session-artifacts-as-trusted-state.md)
- [Lifecycle Security Architecture](lifecycle-security-architecture.md)
- [Compromised Agent Extension Response](../workflows/compromised-agent-extension-response.md)
