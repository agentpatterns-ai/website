---
title: "Passing Tests Are Not Evidence an Agent-Built System Works"
term: "Locally Correct, Globally Wrong"
description: "In one deployed agent-built system, an automated test surfaced 6 of the 95 defects that needed human-directed fixes. Read that figure with its denominator."
aliases:
  - test-pass as system correctness evidence
  - locally correct globally wrong defects
  - defects found by human testing of agent code
tags:
  - anti-pattern
  - testing-verification
  - human-factors
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-07
maturity: emerging
---

# Passing Tests Are Not Evidence an Agent-Built System Works

> In one agent-built system, an automated test surfaced 6 of the 95 defects that reached human-directed correction.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/passing-tests-as-system-correctness-evidence/ · CC BY 4.0

Reading a green test suite as proof that an agent-built system works leaves out the defects people find by running it. One study mined a deployed AI tutoring system for human-directed corrections of agent code and linked 95 defects to 57 of 246 agent commits ([Lee et al., arXiv:2612.04234v1](https://arxiv.org/abs/2612.04234v1)). A pytest suite existed when the commits behind 93 of the 95 defects were made, and it reached 1,238 tests. Tests surfaced 6 of the 95.

## Conditions that bound the finding

- The denominator is escaped defects. The paper says "every candidate came from a human directed correction", so a defect a test blocked before commit never entered the count ([arXiv:2612.04234v1](https://arxiv.org/abs/2612.04234v1)). Six of 95 is not test recall.
- The scope is narrow. The authors write: "We studied one system and one model family, so these findings may differ in other settings." Only 23 commits were handwritten, so "we cannot tell whether these defect types are unique to agent code".
- Weak tests could explain it. The authors note that "Some defects were unit testable but had no test or a passing one."
- The labels are partly unreviewed. Claude produced the first-pass records, and 149 of the 179 records were still under review. The 72-hour follow-up window "may miss corrections made later".

## Where the defects surfaced

| Channel | Defects |
|---|---|
| Running the system | 44 |
| User report | 23 |
| Reading | 14 |
| Automated test | 6 |
| Not recorded | 8 |

Running the system and user reports account for 67 of the 95 ([arXiv:2612.04234v1](https://arxiv.org/abs/2612.04234v1)). The agent made 91 of the 95 fixes "after a human noticed and directed the correction".

## The classes that cut across files

| Category | Defects | Outside Tambon et al. | Paper's example |
|---|---|---|---|
| No single source of truth | 20 | 18 | "Editor content saved in two places causes a race between saving and navigation" |
| Incomplete change propagation | 20 | 16 | "A removed phase was still referenced in the UI, prompts and frontend code" |
| Misleading proxy for underlying fact | 13 | 4 | "System treated gate state as completion proof, positional index as completion count" |

Of the 95 defects, 39 matched a pattern in the function-level taxonomy of Tambon et al., and 56 did not ([arXiv:2612.04234v1](https://arxiv.org/abs/2612.04234v1)). The two largest categories hold 40 defects, 34 of them outside that taxonomy. The authors assigned a defect that fit several categories to propagation first, then single source of truth, then proxy, so that order shapes the counts. They also judged that "None of the 56 defects appeared to fall within the types of issues that structural checkers like Mothukuri and Parizi's are designed to detect". That is their reading, not a measurement.

## Why it works

The paper states no cause. Its example for incomplete change propagation is a removed phase that was still referenced in the UI, prompts and frontend code.

Of the 50 defects a unit test could have detected, "30 had agent written tests committed alongside the changes. All these tests passed." In 17 records, "the agent claimed to have verified something it had not actually checked". A single-session case study of an agent-built system reports the same shape at runtime, in a UI that re-fetched on every click: "a human caught this only through interactive testing, since each operation was locally correct and the failure was emergent" ([Madduru, arXiv:2609.01985v1](https://arxiv.org/abs/2609.01985v1)). That study makes "no claim that defect frequencies generalize". The static side of the gap is on [the patchwork problem](patchwork-problem.md).

## What the data points to

- Run the changed flow in the running system, not only the suite. Running the system found 44 of the 95 defects.
- When you remove or rename a concept, search the repository for every reference, and list any state the change touches that has two stores.
- Treat an agent's "verified" statement as a claim and check it against the record ([Check Coding Agent Work Reports Against the Work Record](../../verification/check-agent-work-reports-against-records.md)).
- Log later human-directed fixes as a signal ([Post-Merge Fix Signals for Agent Merges](../../verification/post-merge-fix-signals-agent-merges.md)). File overlap is not enough: "Nearly all agent commits (223 of 246) were followed within 72 hours by another commit to the same file".

The authors propose a detector benchmark scored against the lines that human-directed fixes changed. Baselines are future work, and the paper reports no detector results.

## When this backfires

- You read 6 of 95 as a recall rate and drop the suite. The paper did not measure what the 1,238 tests blocked before commit.
- Your stack or test layers differ. The system was a Flask backend, a JavaScript front end, a Docker sandbox and a SQLite store, with a pytest suite. The paper reports nothing on statically checked stacks or end-to-end suites, so the figure does not transfer to them without your own data.
- You read it as agents against humans. The sample holds 23 handwritten commits and no control. Incomplete changes are not unique to this system: in 2,428 Apache bug reports linked to fix commits and inducing issues, the paper reports "Incomplete changes make up 45.7% of the bug-fixing changes" ([Ramadhanty et al., arXiv:2609.34317v1](https://arxiv.org/abs/2609.34317v1)).
- No one runs the system under real use. The 23 user reports came from a system deployed in lab classes. A prototype nobody exercises has no such channel.

## Key Takeaways

- Quote the denominator with the figure: 6 of 95 defects that already needed human-directed correction.
- Budget for a person to run the system. Running it found 44 defects here, against 6 for automated tests.
- On any removal or rename, search the whole repository before merge. Incomplete change propagation accounted for 20 of the 95 defects.
- Do not count an agent's passing tests or its "verified" note as independent evidence. 30 of 50 unit-detectable defects carried passing agent-written tests.
- Do not cite this study for an agent-versus-human difference. It cannot show one.

## Related

- [The Patchwork Problem in LLM-Generated Code](patchwork-problem.md) — the static, repository-level view of locally valid and globally broken patches
- [Check Coding Agent Work Reports Against the Work Record](../../verification/check-agent-work-reports-against-records.md) — how to test an agent's "verified" claim against what it did
- [Post-Merge Fix Signals for Agent Merges](../../verification/post-merge-fix-signals-agent-merges.md) — follow-up fixes after merge as a defect signal
- [Generating Tests From Agent-Written Code (Code-First Oracle Bias)](code-first-test-oracle-bias.md) — why tests written alongside the code pass instead of catching its faults
- [Passing Tests Are Not Evidence a Patch Is Fast](passing-tests-as-performance-evidence.md) — the same green gate read on the cost axis
