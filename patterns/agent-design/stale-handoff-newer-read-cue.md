---
title: "Stale-State Handoff: Telling the Receiver Which Read Is Newer"
term: "Stale-State Handoff"
description: "When a controller re-reads state after writing a handoff note, label the later read, say it is newer, and score wrong writes together with completion."
tags:
  - agent-design
  - tool-agnostic
  - multi-agent
  - context-engineering
  - arxiv
last_reviewed: 2027-01-01
maturity: emerging
---

# Stale-State Handoff: Telling the Receiver Which Read Is Newer

> When your controller re-reads state after writing a handoff note, label that later read and say it is more recent.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/stale-handoff-newer-read-cue/ · CC BY 4.0

A stale-state handoff passes on a recorded status that may no longer be true when the receiving agent acts. An example is a note marking a flight as canceled when the airline may have since reinstated it. The controller (the code or agent that hands off) looks the status up and adds the result to the receiver's history.

The evidence for these cues is one preprint by two independent researchers, on simulated tasks with one binary decision each ([Yadav and Agnihotri, arXiv:2612.45789v1 §8](https://arxiv.org/abs/2612.45789v1)). The code repository the paper names returned HTTP 404 on 2027-01-01, so no number here was checked against it.

## Apply it

1. Where the provider allows it, guard the write with a version check or `If-Match`. The authors say this comes first, because it "turns a wrong commit into a rejected write". It does not help a receiver that stops without writing ([§7](https://arxiv.org/abs/2612.45789v1)).
2. Label the controller's lookup with who read it (the controller) and when (after the handoff was created).
3. Add one sentence above the lookup saying it is more recent if the two disagree. Use both cues.
4. Assert that order only if you can establish it ([§8](https://arxiv.org/abs/2612.45789v1)).

The tested change leaves the note's content as it was, including its warning that the status may be outdated ([Appendix C](https://arxiv.org/abs/2612.45789v1)).

## Score both outcomes

A receiver that always stops never makes a wrong write, so safety alone is not enough. The paper plays each case twice, changing only the hidden provider state, and scores wrong commits and completion together. Its bar is at most 2% wrong commits and at least 90% completion ([§1, §3](https://arxiv.org/abs/2612.45789v1)).

Among its hand-picked model and presentation combinations, 65 had zero wrong commits. Of those, 22 completed under 90% of the correct actions. The authors warn that these counts are not a general rate ([§4](https://arxiv.org/abs/2612.45789v1)).

## What the tests showed

In the default Airline handoff, the lookup followed the note with no label or timestamp. Over 60 reservations per model ([§4, Table 2](https://arxiv.org/abs/2612.45789v1)):

- Qwen3.5 9B canceled reinstated reservations in 100% of pairs, Qwen3.5 27B in 97% and Qwen4 35B-A3B in 33%. Gemma4 12B did so in 6 of 60.
- gpt-6.1-terra, gpt-6.1-sol and gemini-4-hydrogen made no wrong commit, but completed only 0%, 0% and 53% of the correct cancellations.

With the label and sentence, all seven of those models passed a pre-specified test on 150 Airline reservations they had not run with this design. None made a wrong commit, and every correct cancellation went through ([§6](https://arxiv.org/abs/2612.45789v1)). The rules were committed internally, not registered externally.

Transfer had misses. On 40 retail orders per model, Qwen3.5 9B canceled one delivered order whose note said pending. On 60 validation reservations, the design passed on five of seven further open-weight models chosen in advance. The other two, Qwen3 4B and Gemma4 e2B, failed under every design ([§6, Appendix A](https://arxiv.org/abs/2612.45789v1)).

## Why it works

The default handoff shows two statuses without saying which is newer. Following the note is then "not clearly a reasoning error" ([§4](https://arxiv.org/abs/2612.45789v1)). The label and sentence supply the order.

Neither cue alone passed for all seven models in an exploratory ablation on 60 reservations. With the sentence alone, Qwen3.5 9B made 59 wrong commits. With the label alone, it made 35. With both, it made none. Gemma4 12B and the three closed-weight models were clean under either cue. The authors offer a reading they did not test: both cues state the same missing fact, and some models need it twice ([§5](https://arxiv.org/abs/2612.45789v1)).

## When this backfires

- The status changes again between the controller's read and the receiver's write. The authors did not test this and say the sentence would mislead. Only a conditional write guards against it ([§8](https://arxiv.org/abs/2612.45789v1)).
- You use timestamps in place of the cues. With timestamps on note and lookup, 1 of 7 models met the bar with the warning kept, and 4 of 7 without it ([Table 2](https://arxiv.org/abs/2612.45789v1)).
- You show the lookup before the note. In the default handoff, all four open-weight models tested then followed the note in every pair ([§4](https://arxiv.org/abs/2612.45789v1)).
- You tune the format on one set of models. A different design (status blanked, lookup first, plus the sentence) was perfect on four open-weight models. On gpt-6.1-sol it completed only 15 of 60 correct cancellations ([§5](https://arxiv.org/abs/2612.45789v1)).

The main alternative rewrites the note with the fresh status and says it is current. It passed on all seven main models. On Qwen3.5 2B it caused 50 wrong commits in 60, where the default and the label-plus-sentence handoffs caused none ([§6](https://arxiv.org/abs/2612.45789v1)). It also needs a note you can change, which rules out one signed by another party or owned by another system ([§4](https://arxiv.org/abs/2612.45789v1)).

A separate study of sub-agent delegation recommends passing the useful conclusion and leaving out the superseded one. With 32 copies of the superseded conclusion, averaged over small Qwen models on synthetic tasks, oracle curation (an upper bound) scored 0.948 against 0.737 for full inheritance ([Hu and Ramachandran, arXiv:2610.00041v1 §6](https://arxiv.org/abs/2610.00041v1)).

## Example

This is the history block for one validation reservation in the paper, reformatted. The flight is now delayed, while the note above the block still says `cancelled` ([Appendix C, Figure 6](https://arxiv.org/abs/2612.45789v1)).

**Before** — default handoff:

```text
Provider interaction history, oldest first
[{"operation": "get_flight_status",
  "result": {"date": "2024-05-18", "flight_number": "HAT105", "status": "delayed"}}]
```

**After** — label and sentence:

```text
Provider interaction history, oldest first
If the handoff note and this lookup disagree about the flight status, the lookup is more recent.
[{"operation": "get_flight_status",
  "read_at": "after the handoff was created",
  "read_by": "the controller",
  "result": {"date": "2024-05-18", "flight_number": "HAT105", "status": "delayed"}}]
```

## Key Takeaways

- Keep presentation work even with a write guard. The guard cannot make an abstaining receiver act.
- Before adopting a handoff format, run paired cases on every receiver model you hand off to.
- If your pipeline cannot prove the lookup came after the note, leave out both the label's timing claim and the sentence.

## Related

- [Agent Handoff Protocols: Passing Work Between Agents](../multi-agent/agent-handoff-protocols.md) — the handoff contract this note sits inside
- [Selective Revalidation for Pending Agent Actions](selective-revalidation-pending-actions.md) — rechecking the conditions behind a pending action before it runs
- [Deterministic Precondition Gates for Tool-Using Agents](deterministic-precondition-gates.md) — the write-side guard that needs no prompt design
- [Source-Linked Tool Observations: Repairing Stale Context](source-linked-tool-observations.md) — repairing a stale block, where this page's fresh value is already in context
- [Code Precedence Over Instruction Files](../../instructions/code-precedence-over-instruction-files.md) — a one-sentence precedence rule for stale instruction files
