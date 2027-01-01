---
title: "Last-Place Memory Retrieval for Coding Agents"
term: "Last-Place Memory Retrieval"
description: "Read a stored record only after memory-free attempts fail the tests, keep its result only if they pass, and budget the loss from wrong patches."
tags:
  - agent-design
  - context-engineering
  - memory
  - tool-agnostic
  - arxiv
aliases:
  - last-place memory rule
  - memory-last attempt order
last_reviewed: 2026-12-29
maturity: emerging
---

# Last-Place Memory Retrieval for Coding Agents

> Last-place memory retrieval reads a stored record only after memory-free attempts fail the tests, and keeps that result only if the tests pass.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/last-place-memory-retrieval/ · CC BY 4.0

Use it when a fixed test detects failure but you do not know whether your records help. Plan for later assessment of accepted patches, because a few missing assessments can suspend your records.

The main source is one preprint. Its gain and harm experiments use single faulty functions, two small open-weight models (Qwen3.5-4B and Qwen2.5-1.5B), no tools, and records built with knowledge of the fault ([Iscan, arXiv 2612.41406v1](https://arxiv.org/abs/2612.41406v1)).

## The order of attempts

The rule trains no model ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)):

1. Fix the verifier before retrieving anything: the existing tests, plus a reproducing test if a person supplied one. Leave out tests the agent wrote.
2. Run the agent without stored records.
3. If that fails, retry once in a clean context, without the failed solution or its trajectory.
4. If the retry fails, give one older record and the issue to a final attempt in a clean context.
5. Keep that patch only if it passes the same tests. Reject it if it changes the tests or the build.

A record read last cannot replace a solution that passed, because a pass ends the run. On 108 HumanEvalFix functions with no verifier, an incorrect-patch record read before the first attempt cut solved functions by 44% for the larger model and 78% for the smaller. With all visible tests as the verifier, memory-free-first and record-first orders solved the same functions for the incorrect-patch and repair records ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)). With correct records, reading last did not significantly raise the solve rate over reading the same record before the retry.

## Judge records against a second retry

A record that wins after two failures may only be winning a third draw. Compare it with a second retry, which is a third memory-free attempt. On MBPP+ functions with injected faults ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)):

| Record in the final attempt | Model | Net gain over a second retry per failed function (95% CI) |
|---|---|---|
| Repair, with identifiers renamed | Qwen3.5-4B | +0.461 [0.346, 0.576] |
| Diagnosis (fault type and line) | Qwen2.5-1.5B | +0.015 [−0.031, 0.061] |
| Incorrect patch | Qwen2.5-1.5B | −0.082 [−0.118, −0.045] |

Net gain counts solved functions, charges 1 for each wrong patch accepted and 0.02 per extra attempt. Of the records tested, only the one containing the repair significantly beat a second retry with both models.

## Cap the loss from wrong patches that pass

Some wrong patches pass the tests. On 16 failed functions with such a record, the larger model had 35.4% of final attempts falsely accepted, against 4.2% of retries. The paper's answer is a prepaid account ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)):

- Give the record store a fixed budget, counted in solved issues.
- Before each attempt, reserve its cost cap plus a harm reserve: its worst-case harm, and 1 more for a correct solution it may replace.
- Hold the harm reserve for an accepted patch until a person or hidden tests assess it.
- Suspend the store while the balance is below cost cap plus reserve.

The paper replayed logged attempts where every record was such a patch. A budget of 5 cut the maximum net loss against one retry per issue from 30.8 to 4.0 solved issues. The bound needs correct assessments, cost and harm within limits, and issues that do not affect each other. With the visible tests standing in for the assessment, the loss returned to 30.8. No agent has yet worked under the account. With only such records, its net reward was 48% below two retries, a point estimate ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)).

## Why it works

A passing solution is never displaced, so the record can only add solutions, apart from false acceptances and cost. A retry draws again from the same model on the same task, while a repair record changes the input. Retries solved 15.6% to 21.4% of failed functions, and constructed repair records 63.8% to 71.6% ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)).

## When this backfires

- You have no trustworthy failing test. In published Qwen3-Coder-480B runs the paper analyzed, agent-written tests rejected 29.8% of incorrect runs and 23.5% of correct ones ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)).
- Your real issues have no reproducing test. In published Qwen3.6-35B-A3B runs on SWE-bench Verified, existing tests rejected both of two runs on only 10.7% of issues. On those, a third run solved 9.4% and was falsely accepted on 13.2% ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)).
- Your history rarely holds the fix. The paper checked 2,430 repairs in 79 Python projects. The earlier change that TF-IDF retrieval selected held the whole repair in 0.3% of cases, and the best change in history in 3.5%. Lines had to match exactly ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)).
- Your records are known to beat a retry per unit of cost. Read them before the retry: at attempt costs of 0.05 and 0.10, a repair record with the larger model earned more read before the retry than after it ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)).
- Memory read from the start can help. In [ExpeRepair's ablation](https://arxiv.org/abs/2506.10484v2), removing memory lowered Claude 3.5 Sonnet's pass@1 on SWE-Bench Verified from 57.2% to 50.4%. The comparison is against solving each issue in isolation, not against a second retry.
- Your records carry conventions the tests do not check. Under this order, a passing first attempt never reads them.

## Example

The paper walks one account through a budget of 5, a cost cap of 0.05, a reserve of 2 and an actual attempt cost of 0.02 ([Iscan, 2026](https://arxiv.org/abs/2612.41406v1)):

```text
start                                     balance 5.00
record attempt, rejected by tests         balance 4.98
next record attempt, accepted             balance 2.96 until assessed
  if it fixed an incorrect solution       balance 5.96
  if it was also incorrect                balance 3.96
  if unassessed and another is accepted   balance 0.94, store suspended
```

The next attempt needs 2.05 (cap plus reserve), so 0.94 blocks it.

## Key Takeaways

- Put memory after your memory-free attempts while record quality is unknown, and read it before the retry once records beat a retry per unit of cost.
- Compare a record store with a run that spends one more plain retry.
- Count the repairs your history already contains before you build retrieval.
- Budget for assessment work: a few missing assessments can suspend the store.

## Related

- [The Compliance Trap: Consuming Conflicting Agent Memory](../anti-patterns/compliance-trap-conflicting-memory.md) — agents adopting retrieved memory that conflicts with the current situation
- [Failure Memory on Agent Retry](../../context-engineering/retry-failure-memory.md) — records of the same task's failure, measured against a plain retry
- [Blind Resampling Over Self-Repair in Small Code Models](../../loop-engineering/blind-resampling-over-self-repair.md) — why a clean retry counts as a baseline
- [Memory Retrieval as a Control Decision](memory-retrieval-as-control.md) — abstain or gate at retrieval time instead of fixing the attempt order
- [Cue-Anchored Working Memory](cue-anchored-working-memory.md) — how to choose the event that brings a stored fact into context
