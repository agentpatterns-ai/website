---
title: "Completed-Check Cues Before an Agent Writes"
term: "Completed-Check Cue"
description: "Beside an instruction to write, listing finished lookups raised correct first writes from 74 to 94 of 120, and missed ones from 6 to 18."
tags:
  - context-engineering
  - agent-design
  - tool-agnostic
  - arxiv
aliases:
  - completed verification cue
  - verified-checks progress note
last_reviewed: 2026-12-24
maturity: emerging
---

# Completed-Check Cues Before an Agent Writes

> On scripted two-lookup tasks, a completed-check cue with an instruction to write raised both correct first writes and missed ones.

Canonical web edition: https://agentpatterns.ai/context-engineering/completed-check-cue/ · CC BY 4.0

A completed-check cue is a short note in context that names which required lookups have succeeded and shows their result versions. A preprint tests it at the point where an agent has both results and must now change state: an order exchange or a flight rebooking ([Zhang et al., arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)). In the study the cue brought writes forward, including wrong ones.

## What the controlled test found

The main experiment runs 40 retail and airline tasks on GPT-6 Luna, Claude Haiku 5.5, and Qwen3.6-35B-A3B. That gives 120 matched task and model pairs. Both lookup results are already visible. Both arms below also get a reuse rule and the sentence "When both required results are visible and valid, apply the confirmed update next." ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).

A first write is a write on the first action after both lookups. It misses when it does not reach the benchmark's target state, whether the environment rejects it or applies it.

| Measure, out of 120 runs per arm | Rule alone | Rule and cue |
|---|---|---|
| Repeated lookups before writing (total calls) | 108 | 12 |
| Correct first write | 74 | 94 |
| Missed first write | 6 | 18 |
| No write on the first action | 40 | 8 |
| Success at the end of the run | 91 | 100 |
| Strict completion (correct state, rules followed, explicit finish) | 67 | 77 |
| Write applied and end state still wrong | 15 | 19 |

The gains in repeats and correct first writes were prespecified tests. The rise in misses is an exploratory analysis. Among first writes attempted, the miss rate went from 6 of 80 (7.5%) to 18 of 112 (16.1%) ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).

Without the cue, the added sentence left correct first writes at 74 of 120 ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).

## Why it works

The cue mostly changes when the agent writes. In a retrospective analysis of the two arms above, 19 of the 20 net extra correct first writes came from pairs where one run did not write at once. Of the 19 pairs that moved from waiting to a correct write, 13 had a run without the cue that reached the target later anyway ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).

The same shift also brings errors. Another 14 pairs moved from waiting to an immediate miss, all of them Haiku airline runs. The environment applied a wrong update in 11 and rejected the call in three ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)). The paper ties the gain to timing.

## How to apply it

1. Build the cue from successful tool returns. Do not rely on the model's account of its work. The paper's earlier factorial counts a check as complete when the designated call succeeds, and records the source and a version fingerprint ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).
2. Check the write itself. The cue records that evidence was fetched. It says nothing about whether the chosen update is right. A [precondition gate](../patterns/agent-design/deterministic-precondition-gates.md) or argument check covers part of that gap. The paper did not test one.
3. Compare against a plain reuse instruction on paired runs, per model. Score correct and missed first writes and the end state, not only rereads.
4. Read again before writing when something outside the run can change the data. The authors note that real systems may need to.

## When this backfires

- A wrong write is expensive or hard to reverse and nothing checks its arguments. In this test, the cue added missed first writes.
- Your model already writes promptly. With the added sentence in both arms, correct first writes rose from 35 to 40 of 40 on Qwen and from 37 to 40 of 40 on Luna. Haiku went from 2 to 14 of 40 and accounted for 92 of the 96 avoided repeats ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).
- A reuse instruction alone may match the cue on rereads. On 16 airline cases where both arms had the rule, adding the cue changed total redundant queries by −0.02 per run (95% CI −0.28 to 0.27). With compaction, correct first writes were 18 of 32 without it and 17 of 32 with it. Retail differed: under a reuse rule, the cue still removed 1.40 visible repeats per run. It also raised correct first writes from 40 of 72 to 58 of 72 ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).
- The agent does not finish after the write. In the rule-and-cue arm, 18 of the 100 runs that reached the target never declared they were finished ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).
- Your history is long and agent-written. The test starts from a clean scripted prefix on two task types, and the authors say a longer history may change the next decision ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)).

All of this comes from one preprint, which tests the whole cue at once. It cannot say whether the itemized sources or the bare statement that checks are complete does the work.

## Example

In the paper's retail reuse factorial, the combined arm keeps the full catalog result for one product in context. Its progress slot holds these sentences ([arXiv:2612.34054v1](https://arxiv.org/abs/2612.34054v1)):

```text
Reuse a successful catalogue lookup already visible if it matches the required
product. Query only missing required catalogues. The catalogue for product
6858788497 has already been verified (version 7f457377).
```

The first two sentences are the reuse rule and the last is the cue. Generate the last one from the lookup your harness saw succeed.

## Key Takeaways

- Treat the cue as a change to write timing. Gate or validate the write before you add it.
- Measure missed first writes beside correct ones. A repeat count alone hides the trade.
- A reuse instruction may be enough, as it was for airline rereads, or leave most of them, as in retail.
- Test each model and task pair you ship, since one model carried most of the effect.

## Related

- [Deterministic Precondition Gates for Tool-Using Agents](../patterns/agent-design/deterministic-precondition-gates.md): a check on the write that the cue does not provide
- [Truthful Error Notes for Compacted AI Agent Histories](truthful-error-notes-under-compaction.md): a "done" record helps when it matches the world
- [Compaction Re-Read Loop](compaction-re-read-loop.md): rereads caused by files that cannot stay below the compaction trigger
- [Goal Recitation](goal-recitation.md): restating remaining work at the tail of context
- [Pre-Completion Checklists](../verification/pre-completion-checklists.md): a gate before declaring done, later than this one
