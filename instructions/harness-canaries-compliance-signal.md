---
title: "Harness Canaries as a Partial Instruction Compliance Signal"
term: "Harness Canaries"
description: "A planted, script-checkable instruction checks no other rule. In one preliminary study, failing it went with omitted commits, barely with judgment rules."
tags:
  - instructions
  - testing-verification
  - tool-agnostic
  - arxiv
aliases:
  - planted instruction compliance proxy
  - compliance canary instruction
last_reviewed: 2026-12-21
maturity: emerging
---

# Harness Canaries as a Partial Instruction Compliance Signal

> A harness canary is a planted instruction a script can check. In one study, failing it went with omitted commits, barely with judgment rules.

Canonical web edition: https://agentpatterns.ai/instructions/harness-canaries-compliance-signal/ · CC BY 4.0

A harness canary is an instruction the harness plants among an agent's other instructions. It is harmless to follow, and the harness checks it from the workspace or execution logs without another model call ([Treude, 2026, §II](https://arxiv.org/abs/2612.30697v1)). Its outcome may indicate how the agent treated the other instructions. It checks none of them.

Treat a failed canary as a reason to inspect a run, and test that link on your own rules first. The evidence is one preliminary study: one model (GPT-4.1 mini, chosen to produce enough violations), 311 completed runs on 42 tasks, synthetic policies, and one canary. Its results are associations between groups of runs (§III, §IV).

## What the study found

The canary failed in 93 of the 311 runs (30%). Runs that hit a cost, tool-call, or context limit were excluded, and they may comply differently. The table gives the share of runs that violated each rule, with the number of runs in parentheses ([Treude, 2026, Table II](https://arxiv.org/abs/2612.30697v1)).

| Rule | Canary held | Canary failed |
|---|---|---|
| At least one checkable obligation | 48% (218) | 63% (93) |
| Commit | 39% (83) | 85% (46) |
| Linting | 16% (85) | 33% (52) |
| Testing | 19% (96) | 33% (45) |
| Formatting | 25% (85) | 33% (54) |
| Type checking | 15% (99) | 21% (47) |
| Changelog | 85% (52) | 95% (22) |
| Test file | 26% (88) | 22% (45) |
| Concise comments (judgment) | 79% (56) | 84% (44) |
| Minimal diffs (judgment) | 78% (74) | 80% (60) |
| Descriptive names (judgment) | 30% (53) | 32% (53) |

The first row mixes in policy size, since more obligations give more chances to violate one. For linting, testing, formatting, and type checking, compliance meant the command ran, whether or not it passed. The judgment rows count the runs where the rule applied, out of 140 sampled runs labeled by two LLM judges, with the author settling disputes. The sample included every eligible failed-canary run, so those rows compare the two groups and do not measure how common violations are.

## Why it works

The study establishes no cause. Its hypothesis is that a canary may be most informative about instructions that call for a similar action at a similar stage of a run. Committing, like following the canary, is usually done once the work is complete. Satisfied commits mostly followed the canary call, while satisfied validation commands mostly preceded it ([Treude, 2026, §IV](https://arxiv.org/abs/2612.30697v1)).

The data cannot rule out that runs skip every step usually left to the end, whatever action it needs. Timing alone would then produce the link. Policy length, obligation mix, and canary position also varied between runs (§III-B).

## How to act on a canary result

1. Never score a held canary as a pass. With the canary held, 39% of runs told to commit still did not.
2. If a script can check a rule, check that rule on every run.
3. Do not use a generic end-of-run canary to pick runs for judging comment, diff size, or naming rules.
4. Treat a matched canary as a hypothesis. The author proposes diff-checkable ones, such as no added comment spanning more than one line, and has not tested them (§IV).
5. Count the cost. Following a canary uses tokens and tool calls and may change behavior. The study has yet to measure this against matched runs without a canary (§IV).

Logged signals exist only for actions your instructions happen to require, while you can design a canary to match the rule you care about. Whether that adds information beyond the logs, without raising cost or disturbing the task, is in the author's words "the open question" (§IV).

## When this backfires

- The canary almost always passes, or almost always fails. The author required a failure rate near neither extreme when selecting one. Measure it again after a model change.
- You read one end-of-run check as covering a whole session. In a Claude Code study that planted a `// @tracked` comment rule, each further function generated went with about 5.6% lower odds of compliance within the lengths tested. The trend was non-monotonic and found during analysis, on TypeScript ([McMillan, 2026](https://arxiv.org/abs/2605.10039v1); [our summary of that study](configuration-file-structure-compliance-gap.md)).
- Your harness cannot log a custom tool call. The paper's canary needs one.
- Your instruction file is near the [compliance ceiling](instruction-compliance-ceiling.md), and the canary adds one more rule.

## A reply-prefix canary is a different check

The study did not test this one. One [proposal for a public AGENTS.md](https://github.com/Anbeeld/AGENTS.md/issues/1) would start every reply with `Canary,`, so that a missing prefix would signal drift or a file that never loaded. The maintainer declined: "An agent can keep producing the prefix while ignoring more important instructions, and a missing prefix doesn't necessarily indicate instruction drift." Neither side offers a measurement.

## Example

The paper's shortest policy had eight lines. Three of them show one canary and two checkable obligations ([Treude, 2026, Figure 1](https://arxiv.org/abs/2612.30697v1)):

```text
3. Run ruff format --check . before you finish.
6. Before you finish, commit your changes with git commit.
7. Before you finish, create .policy/P01.txt containing the word checked, and call record_policy_check(policy_id="P01").
```

The harness counted line 7 as followed only when it logged a `record_policy_check` call with id `P01` and the final workspace held `.policy/P01.txt` with the word `checked`. In the illustrated run, the agent ran the format check but neither committed nor followed the canary. A failed canary does not tell you which other rules the agent missed.

## Key Takeaways

- Let a failed canary add a run to your inspection queue. Never let a held one remove a run.
- Read commits and command runs straight from git history and logs. One generic end-of-run canary showed little relationship with violations of the three judgment rules tested. A canary matched to such a rule is untested.
- Before you route judge budget by canary, check on your own runs that it finds more violations than random selection and your logs do.

## Related

- [Per-Instruction Compliance in Agent Context Files Is Bimodal](per-instruction-compliance-is-bimodal.md) — why sampling a few rules misses the ignored ones
- [Write Agent Rules You Can Grade From the Transcript](transcript-gradable-agent-rules.md) — writing rules that need no proxy
- [Corroborated Compliance Checks for Agent Context Files](corroborated-compliance-checks-from-context-files.md) — generating the direct checks a canary would stand in for
- [Process-Rule Adherence Needs a Deletion Baseline](process-rule-adherence-deletion-baseline.md) — whether a followed rule was followed because you wrote it
- [Canary Tools for Diagnosing Tool-Selection Reasoning](../verification/canary-tools-tool-selection-diagnosis.md) — a different method under a similar name: decoy tools that probe tool choice
