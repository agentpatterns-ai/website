---
title: "Confirming a Flaky-Test Fix Before Counting It as Fixed"
term: "Flaky-Test Fix Confirmation"
description: "One green run says little about an intermittent test. Size the passing runs a merged fix needs from the old failure rate before you count it."
tags:
  - testing-verification
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-12
maturity: emerging
---

# Confirming a Flaky-Test Fix Before Counting It as Fixed

> A merged flaky-test fix is confirmed once enough later runs, sized from the old failure rate, pass and the original error stays away.

Canonical web edition: https://agentpatterns.ai/verification/confirm-flaky-test-fix-later-runs/ · CC BY 4.0

Flaky-test fix confirmation decides from later CI runs whether a merged fix stopped an intermittent error. One pass is not enough. In the 30 days to 11 October 2026, the end-to-end suite at the company Eon had 487 tests that ran at least 200 times and both passed and failed. Half of them failed at most twice, so they passed at least 99% of their runs ([Atlow et al., 2026](https://arxiv.org/abs/2612.14604v1)). The rule below comes from that preprint, whose authors are at Eon and built and run the repair system they evaluate.

## When this applies

- The test fails in only some of its runs. The paper contrasts this with repair evaluations where each test fails reliably before the fix, so one passing run shows that the patch works ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- Your CI records each test's result and deployed commit in each run, plus the error message of each failure ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- Runs are frequent. At about 11 recorded runs a day, the rule decided most fixes within days ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- Runs fail independently, which the 5% bound below assumes ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- The error text is specific enough to tell one failure from another ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).

## The confirmation rule

The steps below follow [Atlow et al.](https://arxiv.org/abs/2612.14604v1).

### Estimate the old failure rate

Let `r` be the runs from the first appearance of the original error to the merge, including that first run. Let `f` be the runs among them that failed with that error. The estimate is `p = f/r`. If your records of the test do not cover the whole period, `r` is the number of completed CI runs in it.

A fix merged before the test ran again leaves a single run (`r = 1`), which needs care. The rule accepts `p = 1` only when the failure looks like a new bug, which takes three conditions:

- The test passed in its run before the failure.
- That passing run's commit is at most three days older than the failing one.
- The fix changed a file, or a file in the same directory, that a commit between the two runs also changed.

Otherwise the rule takes the test's runs in the 90 days before the merge day (`r′`) and its failures with any error (`f′`), and sets `p = (f′ + 1) / (r′ + 2)`.

### Size the passing runs

If the fix changed nothing, the test passes `n` independent runs with probability `(1 − p)^n`. Take the smallest `n` that puts this at 5% or less, and never fewer than 3. At `p = 1` that floor of 3 applies:

| Old rate `p` | Passes needed `n` |
|---|---|
| 0.50 | 5 |
| 0.10 | 29 |
| 0.05 | 59 |
| 1/76 | 227 |

The 5% bound holds for an error that the fix left unchanged, when runs fail independently and `p` is the true rate.

### Count the right runs

- Ignore every run on the merge day, because a run already active at the merge deployed the older code.
- Count a pass only when the test passed without a retry. A test run once per cloud provider needs every copy to pass.
- Count a failure against the fix only when it has the original error's fingerprint. To build one, take the error message and the first stack frame outside the test runner, mask values that change between runs (request IDs, timestamps, numbers), and hash the text.
- Leave a run with any other failure out of both counts, since the test may have failed before it reached the fixed code.

### Keep three outcomes

| Outcome | Condition after the merge day |
|---|---|
| Confirmed | The original error has not returned and at least `n` runs passed, consecutive or not |
| Failed again | The original error returned, even after an earlier confirmation |
| Needs more runs | No return, and fewer than `n` passes |

Report undecided fixes next to the confirmation rate, which leaves them out. By 11 October 2026, the study counted 220 fixes from merged coding-agent pull requests: 154 confirmed (70.0%), 18 failed again and 48 undecided. The 89.5% confirmation rate covers the 172 decided ones. It measures the whole system, including diagnosis and engineer review ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).

## Why it works

An unchanged test still fails at its old rate, so the rule asks how likely a clean record would be by luck. It applies the zero-failure success-run test of reliability engineering to a rate estimated separately for each error ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)). A short fixed streak ignores that rate. A test that fails in 1 of 100 runs passes five in a row with 95% probability when the fix changed nothing ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).

## When this backfires

- Rare errors stay undecided. With the engineers' own fixes counted too, the study had 53 undecided fixes. They required a median of 92 passes, their tests had passed a median of 60 runs, and none had failed again ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)). Derived from the table, 227 passes take about 3 weeks at 11 runs a day and 7.5 months at one run a day, if every run passes.
- Generic messages blur errors together. Eon fingerprints the underlying error where its diagnosis agent finds one. When a test reports only that it timed out, any later timeout counts as a return, and 7 of 15 decided agent fixes with that fingerprint failed again. Make the test name the step that ran out of time ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- A fix that changes the error message, or renames the function that raised it, changes the fingerprint. The rule then cannot see the old error return. Also compare the share of non-passing runs before and after. A fix that only reworded the error would not lower it ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- A partial fix can pass. By the same formula, a fix that only halves a 0.10 rate still passes all 29 runs about 23% of the time (derived).
- A weaker test can pass. The system's instructions forbade skips, retry-until-pass loops and swallowed errors. In 17 merged pull requests, a changed line still raised a time limit, retry count or retry interval. Of their 18 fixes, 11 were confirmed, none failed again and 7 were undecided ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- Runs that share infrastructure can fail together, which strains the independence behind the bound. Of 224 agent and engineer fixes that reached `n` passes, the original error later returned for 9. Five of those came on one day, in two runs with 165 and 66 failed results. Seven of the 9 were diagnosed, each with a different specific cause from the one fixed, yet the rule counts all 9 as failed ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).
- A failure you can reproduce cheaply can be stress-tested before the merge. Uber's FlakyGuard reruns the patched test as often as it did to reproduce the failure (1,000 times by default) and requires every run to pass. It reproduced only 798 of 1,115 flaky tests (71.6%) ([Li et al., 2025](https://arxiv.org/abs/2511.14002v1)).

## Example

An S3 backup test at Eon listed its expected files from a whole shared bucket, which also held another test's temporary files. Two of those files were missing after the restore. The coding agent changed the test to check only the files it had written, and engineers merged the fix. The error had appeared in 1 of 29 runs before the merge ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).

```text
p = 1/29
n = ceil(ln 0.05 / ln(28/29)) = 86
(28/29)^86 ≈ 0.049   an unchanged test passes all 86
(28/29)^5  ≈ 0.84    an unchanged test passes 5 in a row
```

The two probabilities are derived from the formula; the paper does not report them. By 11 October 2026, the test had passed 128 runs without the error, past the 86 it needed ([Atlow et al.](https://arxiv.org/abs/2612.14604v1)).

## Key Takeaways

- Start storing per-test, per-run results with error text before you need them, because `p` comes from that history.
- Give "needs more runs" its own state in your tracker, so an undecided fix does not close as done.
- Reopen a fix when its fingerprint returns, then check the cause, because one fingerprint can cover more than one.
- Review timeout and retry changes by hand, since a confirmation says nothing about them.

## Related

- [Bug-Discriminating Validation Evidence for Repair Agents](bug-discriminating-validation-evidence.md) — the pre-merge check that a passing test could see the bug at all
- [Post-Merge Fix Signals for Agent Merges](post-merge-fix-signals-agent-merges.md) — watches merged agent pull requests for follow-up fixes instead of test results
- [Closed-Loop CI Failure Remediation](../workflows/closed-loop-ci-failure-remediation.md) — a fix loop whose failure classifier suppresses flaky failures instead of dispatching them
- [Equivalence Testing for Agent Configuration Changes](equivalence-testing-agent-config-changes.md) — the same zero-event arithmetic applied to configuration changes
