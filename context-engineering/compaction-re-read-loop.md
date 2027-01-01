---
title: "Compaction Re-Read Loop: When Needed Files Cannot Stay in Context"
term: "Compaction Re-Read Loop"
description: "Compaction can evict a needed file, and reading it again can trigger compaction again. Check what has to fit below the trigger."
aliases:
  - compaction-induced re-read loop
  - self-induced livelock
tags:
  - context-engineering
  - reliability
  - arxiv
  - tool-agnostic
last_reviewed: 2026-12-19
maturity: emerging
---

# Compaction Re-Read Loop: When Needed Files Cannot Stay in Context

> An agent can reread files without finishing when they fit the context window but not below the compaction trigger.

Canonical web edition: https://agentpatterns.ai/context-engineering/compaction-re-read-loop/ · CC BY 4.0

In a compaction re-read loop, the agent reads the files a step needs, the harness compacts, and the summary drops one of them. Reading it again triggers another compaction that drops a different file. A preprint calls the loop a self-induced livelock when it traps even a script that stands in for the model, reads whatever is missing, and writes as soon as everything is present ([Xu et al., arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

Window size alone does not show your exposure, because a harness can compact well below the window.

## Check the next step against the trigger

Add up what one request has to hold:

- the fixed prompt: system prompt, tool definitions, and any instructions the harness reloads
- the summary
- the files the step needs at the same time, including the calls that fetch them

The paper's Lemma 4.1 splits the check by the tail, the recent messages the harness keeps verbatim ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)):

| Files the step needs | Must fit below the trigger | If it does not fit |
|---|---|---|
| Larger than the tail | fixed prompt, summary, files | once the session has compacted, no later request holds all the files |
| Within the tail | fixed prompt, summary, whole tail | the lemma no longer guarantees completion |

The lemma assumes the harness re-checks the trigger after each compaction, cuts at whole steps, and has no other stopping rule. It also assumes a settled summary size and a model that behaves like the script: it stays on its step, fetches each missing file, writes as soon as all are present, and never quits early. The fixed prompt, task message, and summary hold none of the files.

Run the check on a resumed session too. For files larger than the tail, where the summary is longer than the task message it replaces, a setting that works in a fresh session can loop in a resumed one. In the preprint's pi series, fresh sessions finished at windows from 41,687 tokens up. A session resumed after one compaction still looped at 42,082 ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

## Keep progress and guards outside the loop

Record completed work in a [progress file](../observability/trajectory-logging-progress-files.md). A summary's list of finished subtasks can grow and crowd out the files the next one needs. Independent subtasks each need their own entry. In a scripted pi run with 20 independent subtasks and 400 summary tokens per finished one, the summary alone stalled after eight. With the list in a progress file, all 20 finished. The file removes the list's cost when something in the environment identifies the next eligible step ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

Reset a loop guard only on evidence of progress. A guard that watches one operation sees success here: the tested Hermes guard checked whether compaction freed space, and it did every time. In the pi loop the reads succeed too, so a [doom-loop detector](../observability/loop-detection.md) keyed on repeated errors has nothing to match. In the tested OpenClaw release, each successful reply reset the recovery counter. Removing that reset stopped the run after three compactions ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

Check for the result itself. Hermes and OpenClaw can report success with no result written ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

## What Claude Code already does

Claude Code stops with [`Autocompact is thrashing`](https://code.claude.com/docs/en/troubleshooting#auto-compaction-stops-with-a-thrashing-error) when automatic compaction succeeds but the context immediately refills to the limit several times in a row. Its docs name a large file or tool output as one cause. They suggest smaller reads, a focused `/compact`, a subagent, a larger auto-compact window, or `/clear`. The preprint tests neither Claude Code nor reading a file in pieces.

## When the evidence does not carry over

- One preprint reproduces the loops, at selected settings, in pi, Hermes, opencode, Codex CLI, OpenClaw, and the OpenHands SDK. The last two ended at their own limits. It tests no release of Claude Code, Copilot, or Cursor.
- The script needs whole files verbatim and never takes notes. A real model can finish from extracted facts.
- The real-model test is mainly GPT-5-mini comparing synthetic documents. Below a reference setting taken from the script, it looped until stopped in 11 of 40 pi runs, 2 of 40 opencode runs, and 0 of 40 Hermes runs. None of 120 runs above the reference looped. No loop did not mean success: all 40 Hermes runs below the reference failed ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).
- A monitor can stop useful work. The authors' monitor looks for new tool output or new writes between compactions. It stopped all 48 held-out scripted loops and no control run. During development it stopped four runs of one session that would have finished. It also stopped all ten GPT-5-mini runs at one low pi setting, where separate unguarded runs of the same tasks succeeded six times ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

## Example

The preprint's pi 0.99.1 run uses a script that needs three files together ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)):

```text
context window    40,000 tokens
reply reserve     16,384
trigger           23,616
full request      25,322  (by the script's count; fits the window)
kept tail         20,000  (holds two of the three files)

result in 180 s   2,731 compactions, 2,730 repeated reads, 0 writes
```

Raising the tail from 20,000 to 24,080 tokens keeps all three files and the run finishes. pi finishes there although the request still exceeds its trigger. Its rules differ from the lemma's, so test your own harness instead of copying the number. A window of 41,687 also lets a fresh pi session finish ([arXiv:2612.29384v1](https://arxiv.org/abs/2612.29384v1)).

## Key Takeaways

- Before a long run, check that the fixed prompt, summary, and needed files fit below the trigger. If the files sit inside the tail, count the whole tail instead of the files.
- Test resumed sessions separately when the files are larger than the tail and the summary is longer than the task message.
- Keep the record of finished work in a file, and check for the result file instead of the exit status.
- Reset loop guards only on evidence of progress. The authors' monitor for this also stopped some runs that would have finished.
- Every loop figure here comes from one preprint. Confirm the behavior on your own harness before you tune it.

## Related

- [Context Compression Strategies](context-compression-strategies.md) — offloading keeps content recoverable, and recovered files still have to fit
- [Auto-Compact Window Defaults on 1M-Context Claude Models](auto-compact-window-default-400k.md) — where the trigger sits below the window in Claude Code
- [Measuring Reacquisition Cost Under Context Compaction](reacquisition-cost-measurement.md) — the retrieval calls an agent spends rebuilding dropped state while completion can stay flat
- [Circuit Breakers for Agent Loops](../observability/circuit-breakers.md) — repetition as one stopping signal among five
- [Stuck-Loop Recovery](../loop-engineering/stuck-loop-recovery.md) — what to do after a detector fires, including a reset from a progress file
