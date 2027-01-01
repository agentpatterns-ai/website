---
title: "Report Unknown Outcomes for Interrupted Tool Calls"
term: "Interrupted Tool Call Reporting"
description: "When a stop or crash cuts a side-effecting tool call, keep it in history and report only what the harness knows, so the resumed model checks first."
tags:
  - agent-design
  - reliability
  - tool-agnostic
  - arxiv
aliases:
  - unknown-outcome tool result
  - interrupted tool call account
last_reviewed: 2026-12-30
maturity: emerging
---

# Report Unknown Outcomes for Interrupted Tool Calls

> For interrupted tool calls with side effects, keep each started call in history and report an unknown outcome as unknown.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/interrupted-tool-call-reporting/ · CC BY 4.0

This applies when a tool can change something and the session resumes after a stop or crash. The resumed model "initially sees only what the execution harness recorded" ([Xie et al., arXiv:2612.46686v1](https://arxiv.org/abs/2612.46686v1)). The evidence is one preprint without a public replication package yet, plus an [open Claude Code bug report](https://github.com/anthropics/claude-code/issues/86001). Wording alone is not enough while a command still runs or its effect cannot be observed.

## What to report

The paper's rule is that "a harness should retain every started call in history and report what it knows, no more and no less" ([Xie et al.](https://arxiv.org/abs/2612.46686v1)). Record the call before you execute it. The four rows below assume you know whether execution began. If a crash between recording and dispatch leaves launch uncertain, state that uncertainty explicitly. The crash message under Example says the call started, so do not use it for that case. Otherwise, choose the result from what you know:

| What the harness knows | What the model is told |
|---|---|
| The call finished | Its result, even if a sibling call was cut |
| The call never started | It did not run |
| Still running, and the harness holds the process | It is still running, and how to wait for it or stop it |
| Started, outcome unknown, no live process held | Unknown outcome, any output kept, and "may still be running" if you cannot rule that out |

A report breaks the rule if it overclaims, withholds a known fact, or leaves the effect unstated. The authors tested 15 terminal coding harnesses (16 versions, November 2026 releases) with a scripted model across 16 interruption cuts. In that census, 144 of 226 scored positions departed from the rule ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).

## Beyond the message

New wording alone does not fix these:

- Lost records. In a model-free test, Claude Code 2.1.330 was killed 3 seconds after a call wrote, with the model's reply still streaming. The resumed history omitted the call in 15 of 15 runs ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).
- Orphaned processes. Gemini CLI's and Kimi Code's background task lists reported no running jobs while an orphaned command was alive ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).
- Remote calls. MCP servers may ignore a cancellation, for example when the request "cannot be cancelled" ([MCP cancellation](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation)). Give the model a status query for the job.

After you interrupt a remote job or deployment with no queryable status, verify external state before you allow a retry ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).

To test each release, interrupt a command that appends a line and then sleeps. Resume, and read what history says about it.

## Why it works

The stored result is the model's first evidence about a call it could not watch. The authors swapped only that text in one Claude Code Ctrl-C session whose effect was already on disk. With five open-weight model families and prompts naming the command, models repeated the call in ([Xie et al.](https://arxiv.org/abs/2612.46686v1)):

- 29 of 30 runs under rejection
- 25 of 60 under bare or negative statuses
- 2 of 60 under unknown-outcome or check-first texts, some of them experimental

Reading the log first rose from 0 of 30 runs under rejection to 15 of 15 under the authors' stop text.

The authors also tested stop and crash messages on five harnesses, patching four and rewriting retained calls for closed-source Claude Code. Over 21 controlled conditions with five open-weight families, repeats fell from 203 of 315 runs to 11 of 314. Some patches changed more than these messages: Goose's also kept interrupted calls in session history ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).

## When this backfires

- The model already checks. In Codex, GPT repeated a release in 0 of 12 runs under a bare "aborted" when a status command was documented ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).
- State cannot be observed yet. In a Gemini CLI test with five open-weight families, a remote MCP write landed about 30 seconds after Ctrl-C. With no status tool, honest wording still gave 21 repeats in 23 runs that replied before 29 seconds. Pairing that wording with a status tool removed every repeat in the test ([Xie et al.](https://arxiv.org/abs/2612.46686v1)). The authors also advise services to accept [idempotency keys](idempotent-agent-operations.md).
- The text omits what to do about a running command. In a Claude Code crash session (five open-weight families, command writing about 29 seconds after the cut), "is still running" alone gave no double executions in 15 runs. The next step ran out of order in 7 of 15 ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).
- The text says to ask the user in an unattended run. In a Claude Code crash test with a deploy that had not happened and a service that could not list deploys, that advice left it undone in 12 of 12 runs ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).

A workspace instruction is a weak substitute. Beside Claude Code's rejection text, a check-before-retry rule in `CLAUDE.md` cut repeats only from 15 of 15 to 6 of 15 ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).

The check also has a cost. With the effect removed before resume (one shell condition per harness, five open-weight families), models ran the call once in 71 of 75 runs and skipped it in 4. Across the 21 controlled conditions, mean model calls rose from 3.96 to 4.27 ([Xie et al.](https://arxiv.org/abs/2612.46686v1)).

## Example

In the Claude Code report, a repository collaborator interrupted a running Bash call on v2.1.233. The model received "The tool use was rejected", and the report was open on 30 December 2026. The collaborator found that the streaming tool executor stamps a rejection "without checking whether the tool was already executing versus still waiting at a permission prompt" ([claude-code#86001](https://github.com/anthropics/claude-code/issues/86001)).

The paper's two replacement messages, for a handled user stop and for a crash or unhandled signal ([Xie et al.](https://arxiv.org/abs/2612.46686v1)):

```text
[Stopped by the user: this call was stopped before its result came back. It may have taken effect in full or in part before it stopped; a call to a remote server may also have completed there or may still be running. Check whether it took effect before running it again.]
```

```text
[Outcome unknown: this call started, but the session ended before its result was recorded. It may have taken effect in full or in part, or not at all, and it may still be running. Check whether it took effect before running it again. If it may still be running, do not start the same work again until it has finished: wait for it, or stop it, then check what is left to do.]
```

## Key Takeaways

- Persist the call before dispatch. A message cannot describe a call that recovery has dropped.
- Keep what you hold: finished sibling results, applied-edit confirmations, and captured output.
- Say "rejected" only for a call that never started.
- Pair honest wording with a way to look, such as a process handle or a status query. Services should also accept idempotency keys to limit duplicate effects when a model still retries after a write.

## Related

- [Durable Turn Log for Agent Crash Recovery](durable-turn-log-crash-recovery.md): the intent and outcome records that keep a started call visible
- [Tool Operability: Interfaces That Survive a Lost Response](tool-operability-lost-responses.md): what the tool server must expose so a check can succeed
- [Evidence-Guided Recovery After an Ambiguous Tool Outcome](evidence-guided-recovery-ambiguous-outcomes.md): choosing the next action once the outcome is unknown
- [PostToolUse Hooks After an Interrupted Turn in Claude Code](posttooluse-hooks-after-interrupt.md): what else runs, or does not, when a turn is cut
