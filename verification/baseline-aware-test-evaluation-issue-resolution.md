---
title: "Baseline-Aware Test Evaluation for Multi-Agent Issue Resolution (Phoenix)"
term: "Baseline-Aware Test Evaluation"
description: "Run the test suite against the unmodified baseline before an agent's patch is applied so pre-existing failures cannot be misread as regressions or a free pass — under specific preconditions."
tags:
  - testing-verification
  - tool-agnostic
  - arxiv
aliases:
  - "pre-change baseline test gate"
  - "differential testing for agent patches"
last_reviewed: 2026-06-22
maturity: emerging
---

# Baseline-Aware Test Evaluation for Multi-Agent Issue Resolution (Phoenix)

> Run the test suite twice — baseline first, patched second — and gate the agent PR on the diff, not the absolute pass rate.

Canonical web edition: https://agentpatterns.ai/verification/baseline-aware-test-evaluation-issue-resolution/ · CC BY 4.0

Baseline-aware test evaluation is a differential-testing gate for agent-generated patches: a regression is observable only as a change between baseline and patched runs, so the test gate compares two runs rather than judging one. Phoenix wires this gate behind a six-agent issue-to-PR pipeline (Planner, Reproducer, Coder, Tester, Failure Analyst, PR Agent) coordinated by a label-based GitHub webhook state machine ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)).

## When this pattern applies

The pattern's headline result holds only when three preconditions are met. That result is Phoenix's zero pass-to-pass regressions on a 24-instance SWE-bench Lite subset, plus 100% correctness preservation across a 42-issue real-world pilot ([Koech et al., 2026](https://arxiv.org/abs/2606.20243v2)). Lead with these preconditions. The guarantee collapses when any one fails.

1. The test suite already catches semantic errors. On SWE-bench, 7.8% of test-passing patches fail the developer-written test suite outright, and 29.6% diverge in behavior from the ground-truth patch ([Wang et al., 2025](https://arxiv.org/abs/2503.15223v2)). After adversarial test strengthening, the suite rejects 19.71% of previously-passing patches ([SWE-ABS, 2026](https://arxiv.org/abs/2603.00520v1)). A pass-to-pass guarantee on a weak suite is a probabilistic filter, not a correctness signal.
2. Planner localization is solved or sidestepped. The Phoenix authors say roughly half of generated PRs place code at incorrect paths, a planner localization limit they address through retrieval enhancement ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)). Baseline-aware tests cannot detect a misplaced patch whose tests pass for the wrong reason.
3. The CI baseline is deterministic. Differential testing depends on a stable reference. Flaky tests — network races, timing-sensitive integration suites, container ordering — corrupt the baseline. They either mask regressions (a false negative) or block valid patches (a false positive).

When any of these fails, the simpler architecture (one capable agent plus a CI gate at the end) captures the same value with fewer moving parts.

## The mechanism

A regression is a test that changes from passing to failing ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)). Running the suite once against the patched tree only shows which tests pass after the patch; running it twice — baseline, then patched — shows which tests *changed* between the two runs. That comparison filters out pre-existing failures before judging the patch, removing two false signals:

- The "I broke something I didn't" false positive: an agent sees a red test, blames its own patch, and reverts or opens a doomed remediation loop, when the baseline run would show the test was already red.
- The "all green, ship it" false-green: the suite reads green only because the test exercising the new behavior did not exist yet. The reproducer step requires the failing test to be present in the baseline before the patch is judged ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)).

This is differential testing applied to the agent's own changes. It is the same primitive PatchDiff uses adversarially to expose semantic divergence between agent and developer patches ([Wang et al., 2025](https://arxiv.org/abs/2503.15223)). The multi-agent layering complements it by separating concerns: the Reproducer confirms the bug exists in baseline, and the Tester confirms the patch lands without regression. A failure then traces to one role rather than tangling into a single prompt.

## How the gate sits in the pipeline

```mermaid
graph TD
    A[Issue + failing test] --> B[Reproducer]
    B -->|Confirms baseline red| C[Coder]
    C --> D[Tester]
    D --> E{Baseline run}
    E --> F{Patched run}
    F --> G{Diff: pass-to-fail?}
    G -->|Yes| H[Failure Analyst]
    H --> C
    G -->|No| I[PR Agent opens draft PR]
```

The Reproducer establishes that the failing test exists in the baseline. Without this step, the gate cannot tell "the agent fixed it" from "the test was always green." The Tester runs the suite twice and compares pass sets, not pass counts. Anything that flips from pass to fail is a regression: the PR is blocked, and the Failure Analyst feeds back to the Coder ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)).

Latency is the cost. Phoenix reports a mean of 122 seconds on its hard tier across the 42-issue pilot ([Koech et al., 2026](https://arxiv.org/abs/2606.20243v2)). The cost grows with each role hop. For triage flows where people expect a draft PR in under a minute, the multi-agent decomposition is too slow.

## Why it works

The result traces directly to the baseline run. Without it, the Tester cannot tell pre-existing failures apart from agent-introduced ones, and Phoenix's zero pass-to-pass regressions on successful executions across both the SWE-bench Lite subset and the 42-issue real-world pilot ([Koech et al., 2026](https://arxiv.org/abs/2606.20243v2)) collapse. The same logic underlies [staged evidence gates](staged-evidence-gates-program-repair.md) (a cheap diff signal ahead of expensive regression runs) and [incremental verification](incremental-verification.md) (verification against a known-good state before the next step). The six-role decomposition then makes the gate attributable: you can trace a regression found late to one role's output rather than to a single tangled prompt.

## When this backfires

Weak test suites yield false confidence. Phoenix's "no pass-to-pass regressions" headline applies only against the baseline suite, and around 20% of test-passing patches across SWE-bench are semantically wrong because the suite under-specifies behavior ([SWE-ABS, 2026](https://arxiv.org/abs/2603.00520v1); [Wang et al., 2025](https://arxiv.org/abs/2503.15223v2)). On a low-coverage codebase the differential gate green-lights wrong patches.

Planner-localization failures slip through. When the planner places a patch at the wrong path, the patched run may pass baseline tests for reasons unrelated to the bug. The Phoenix authors report this on roughly half of generated PRs ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)). The baseline-aware gate cannot detect "the patch passes because it does not touch the broken code." The [precise debugging benchmark](precise-debugging-benchmark.md) shows frontier LLMs often pass tests by regenerating large chunks of unrelated code, the same failure pattern.

Coordination overhead exceeds the verification dividend. The MAST taxonomy identifies 14 failure modes for multi-agent systems across system design, inter-agent misalignment, and task verification ([Cemri et al., 2025](https://arxiv.org/abs/2503.13657)). For a small team with low PR volume, a single capable agent plus a CI gate captures the same differential-testing signal without that orchestration tax.

Flaky baselines corrupt the diff too: non-deterministic tests, container-ordering effects, and network races turn the baseline into noise, either masking a real regression or blocking a valid patch for reasons unrelated to the diff.

Cross-cutting fixes break the model the same way. Baseline-aware tests assume the patch is localized; when a fix needs several files or repository-wide reasoning, the planner's wrong localization (precondition 2 above) combines with diffuse test signal to ship wrong code behind a green pipeline.

## Example

A minimal baseline-aware gate looks like this in CI shell:

```bash
# Phase 1: Reproducer — confirm the bug is present in baseline
git stash --include-untracked
pytest --json-report --json-report-file=baseline.json tests/ || true
git stash pop

# Phase 2: Tester — run the suite against the patched tree
pytest --json-report --json-report-file=patched.json tests/ || true

# Phase 3: Diff — block on any pass-to-fail flip
python -c "
import json
b = {t['nodeid']: t['outcome'] for t in json.load(open('baseline.json'))['tests']}
p = {t['nodeid']: t['outcome'] for t in json.load(open('patched.json'))['tests']}
regressions = [t for t in b if b[t] == 'passed' and p.get(t) == 'failed']
print('Regressions:', regressions)
exit(1 if regressions else 0)
"
```

The shape is the load-bearing part — two runs, a diff on the pass set, exit non-zero on any pass-to-fail flip. The Reproducer step (confirming the failing test exists in baseline) and the per-role attribution are what the Phoenix architecture adds on top.

## Key Takeaways

- A regression is a change between baseline and patched runs, not an absolute test count — the only honest gate is differential.
- The pattern works only when the test suite already catches semantic errors; on weak suites it is a probabilistic filter, not a guarantee ([SWE-ABS, 2026](https://arxiv.org/abs/2603.00520)).
- Planner localization must be solved separately — baseline-aware tests cannot detect a misplaced patch that passes for the wrong reason ([Koech et al., 2026](https://arxiv.org/abs/2606.20243)).
- The multi-agent decomposition (six roles in Phoenix) buys attribution — knowing which step caused a diff — but adds latency and 14 documented inter-agent failure modes ([Cemri et al., 2025](https://arxiv.org/abs/2503.13657)).
- For low-volume pipelines or weak-suite codebases, a single capable agent with a CI gate is cheaper and gives the same end-state.

## Related

- [Staged Evidence Gates for Agentic Program Repair](staged-evidence-gates-program-repair.md) — the staging principle this gate fits into: order cheap diff signals ahead of expensive regression runs.
- [Incremental Verification](incremental-verification.md) — the broader pattern of checking at each step against a known-good state.
- [Flaky-Test Fix Confirmation](confirm-flaky-test-fix-later-runs.md) — how many later runs to check before trusting a repaired test.
- [Issue-to-PR Delegation Pipeline](../workflows/issue-to-pr-delegation-pipeline.md) — the end-to-end workflow Phoenix's gate plugs into.
- [Chain-of-Verification for Coding Agents](chain-of-verification-coding-agents.md) — adjacent verification-loop pattern that combines structural diff with self-critique.
- [Pre-Change Impact Analysis](pre-change-impact-analysis.md) — a complementary up-front gate that surfaces at-risk tests before the patch is generated.
- [Bug-Discriminating Validation Evidence for Repair Agents (BSG-VA)](bug-discriminating-validation-evidence.md) — the same baseline replay turned on the agent's own new test, asking whether a passing result said anything about the bug.
