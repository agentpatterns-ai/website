---
title: "Decision Question Ledger for Long-Running Agent Loops"
term: "Decision Question Ledger"
description: "File each open design choice as a numbered record with a default, keep unaffected work running, and refresh the handover note before compaction."
tags:
  - agent-design
  - memory
  - arxiv
  - tool-agnostic
last_reviewed: 2026-12-27
maturity: emerging
---

# Decision Question Ledger for Long-Running Agent Loops

> A decision question ledger files each open choice as a numbered record with a default, so unaffected agent work continues while a person decides.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/decision-question-ledger/ · CC BY 4.0

A decision question ledger is an append-only record of the choices an agent needs from a person. Each choice is a numbered thread with options and a recommended default. The agent carries on with work that does not depend on the answer.

Use it when a loop runs across many sessions, the person answers late, and some tasks can proceed without the answer. The design comes from Session Master Kit, an open-source coordination kit whose paper is an experience report: "The results come from one developer, who is also the author of the kit and of this paper, and from four projects" ([Sliwko, arXiv:2612.39690v1](https://arxiv.org/abs/2612.39690v1)). It reports no comparison of work with and without the ledger.

## What a question record holds

| Field | What it does |
|---|---|
| Number | Keeps follow-ups, options, and the final answer in one thread |
| Choices | State each option and its consequence |
| Default | The agent's recommendation, listed first |
| Linked tasks | Show which work waits for the answer |
| Answer | Stays on record after the asking session ends |

In the paper's version, every accepted change to a task or question becomes a new ledger revision with its writer and new values. The agent writes the choices with their consequences and marks its recommendation as the default ([v1 §3.1](https://arxiv.org/abs/2612.39690v1)). The kit's manual also ties a question to tasks: `--blocks N` "starts an automatic author wait on task N until `q-answer`" ([INSTRUCTIONS.md](https://github.com/lsliwko/session-master-kit/blob/e4be19cd2a9708366c9f3c79a9a97ee3ad82e8d9/INSTRUCTIONS.md)).

Two rules apply:

- A default is advice. The paper says "silence never approves a new requirement" ([v1 §3.1](https://arxiv.org/abs/2612.39690v1)).
- One agent session at a time writes. In the kit, "a counter that rises with every claim keeps an earlier session from writing after a new one has taken over" ([v1 §2](https://arxiv.org/abs/2612.39690v1)).

In one developer's ledger, 183 of 363 answered questions with a default (50.4%) "were first answered with the letter of a choice or a plain OK" ([v1 §3.1](https://arxiv.org/abs/2612.39690v1)). Any choice letter counts, so this is not the default's acceptance rate.

## Refresh the handover note before compaction

The handover note is a short file holding state, running work, and next steps. Once context passes a set limit, a hook on hosts that allow it holds compaction back while this note or the newest memory note is older than that moment. The paper's check "compares modification times and passes when a file is missing" ([v1 §3.1](https://arxiv.org/abs/2612.39690v1)).

The [repository's guard code](https://github.com/lsliwko/session-master-kit/blob/e4be19cd2a9708366c9f3c79a9a97ee3ad82e8d9/session-master-kit/precompact_guard.py) adds a content check and lets compaction through on errors. With a ledger, the note must also name every running agent and up to 15 tasks in progress. That check "blocks at most 3 times per crossing (end of turn or compaction), then only warns" ([INSTRUCTIONS.md](https://github.com/lsliwko/session-master-kit/blob/e4be19cd2a9708366c9f3c79a9a97ee3ad82e8d9/INSTRUCTIONS.md)). The manual gives no retry limit for a compaction blocked on file times.

On Claude Code, blocking a proactive auto-compaction skips it. Blocking one that recovers from a context-limit error fails the request ([hooks reference](https://code.claude.com/docs/en/hooks)). Our inference is to start the gate well below the model window.

## Why it works

Anthropic warns that overly aggressive compaction can lose "subtle but critical context whose importance only becomes apparent later". Notes written outside the context window can be read back later ([Anthropic on context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)). The ledger keeps each decision and its offered choices "after the agents that asked are gone" ([v1 §7](https://arxiv.org/abs/2612.39690v1)). The gate exists because "An agent that is told to save its state may be interrupted before it does" ([v1 §6](https://arxiv.org/abs/2612.39690v1)).

## When this backfires

- The work fits one session or one stream. A [progress file](../../observability/trajectory-logging-progress-files.md) and a question in chat need no ledger, server, or blocking hook. The kit's paper argues that "A question asked in a chat stops the session and is soon buried" ([v1 §3.1](https://arxiv.org/abs/2612.39690v1)), but it measures no comparison.
- A task marked independent can rest on the open answer, and the agent then redoes it.
- People approve by reflex and the default becomes the decision. Anthropic reports that Claude Code users [accept 93% of permission prompts](https://www.anthropic.com/engineering/claude-code-auto-mode) and names approval fatigue. Permission prompts differ from design questions, so carrying this over is an inference.
- A file-time check passes a note that was touched and says nothing.
- The storage has its own failures. The author first had hooks write the ledger file under file locks. "The locks caused problems", and one server process replaced that setup ([v1, Table 3](https://arxiv.org/abs/2612.39690v1)).

## Example

The kit's [manual](https://github.com/lsliwko/session-master-kit/blob/e4be19cd2a9708366c9f3c79a9a97ee3ad82e8d9/INSTRUCTIONS.md) gives this `q-add` call, run through its `master.py` program, to file a question with a default:

```bash
python3 -I session-master-kit/master.py q-add --title Layout --default a --newlines "Which layout?\n(a) List\n(b) Grid"
```

`--default a` marks option (a) as the recommendation. Adding `--blocks N` records a timed wait on task N until `q-answer`. The manual lists this apart from Block on question, which replaces the task's dependency list.

## Key Takeaways

- Check first that some work can proceed without the answer. If none can, ask and wait.
- Log which option each answer picks, so you can see how often the default wins.
- Test your gate with a touched, empty handover note. A time-only check lets it through.

## Related

- [Ticket Queues as Agent Work State](ticket-queue-agent-work-state.md) — claims and status for work blocked on a person
- [Interactive Clarification for Underspecified Tasks](interactive-clarification-underspecified-tasks.md) — when to block and when to state an assumption
- [Grill Me: Developer-Initiated Plan Interrogation](grill-me-technique.md) — recommended answers in a live interview before work starts
- [PreCompact Hook: Vetoing Compaction](../../tool-engineering/precompact-hook-compaction-veto.md) — release conditions for a compaction block
- [Agent-Initiated Self-Compaction](../../context-engineering/agent-initiated-self-compaction.md) — letting the agent choose when to compact
