---
title: "Auditing Skill-Lift Benchmarks for Grader and Noise Bias"
term: "Skill-Lift Benchmark Auditing"
description: "Audit skill-lift benchmarks for grader-only rules, hidden built-in skills, and 3-run noise before trusting negative deltas or offline gating rules."
aliases:
  - skill-lift benchmark audit
  - noise-aware skill lift reanalysis
  - instruction-evaluation gap in skill benchmarks
tags:
  - testing-verification
  - evals
  - benchmarks
  - skills
  - tool-agnostic
  - arxiv
last_reviewed: 2026-11-28
maturity: emerging
---

# Auditing Skill-Lift Benchmarks for Grader and Noise Bias

> Audit skill-lift benchmarks for grader-only rules, built-in harness skills, and small-sample noise before trusting negative deltas or offline gating.

Canonical web edition: https://agentpatterns.ai/verification/auditing-skill-lift-benchmarks/ · CC BY 4.0

Apply this four-check audit when you read a paired skill-lift benchmark or train a selective-loading rule from its logs. A source-code audit of 7,554 SkillsBench trials across 1,421 paired cells found three confounds behind raw lift: grader-only rules, hidden built-in harness skills, and 3-run sampling noise ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Non-significance in a 3-run benchmark leaves real regressions possible, and gating remains viable when validated on a separate probe set ([Wang et al., arXiv:2610.32322v1](https://arxiv.org/abs/2610.32322v1)).

## Four audit checks before trusting lift

### Check prompts against graders

Compare each task prompt, reference solution, grader script, and skill package side by side. Flag any convention the grader enforces and the skill names while the prompt omits it ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Confirm suspected gaps with controlled grader runs on outputs differing only on that rule, because source reading alone misclassifies graders that recover values automatically.

In the SkillsBench snapshot, three tasks showed instruction–evaluation gaps: two verified by controlled grader runs and one by source-code review ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). They covered 4% of paired cells (63 of 1,421) and descriptively accounted for 18% of cumulative lift. Removing them moved cell-equal-weighted mean lift from 18.7 to 16.1 percentage points (pp). Those numbers are descriptive cell-equal-weighted summaries; measuring the causal share requires new runs with patched prompts.

Scan skill packages in CI for generator placeholders alongside frontmatter checks. Four audited tasks carried 53 placeholder files totaling about 584 KiB, with nine files across two directories holding literal placeholders such as `"TODO: Implement actual functionality"` ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Those tasks showed no statistically detectable harm, consistent with progressive disclosure keeping the full text of unopened files out of context even when brief directory descriptions load.

### Log mounted skills in the control arm

Record the exact skill directory exposed on every trial and hold non-task skills fixed across both arms ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Maintainer extractions of 190 OpenHands first-turn prompts found 48 built-in skills listed before 1 to 7 task-specific skills in 155 of 184 with-skill trials. Reconstructed directory text reached 15,449 characters, and task-specific skills made up 2% to 13% of entries. Those same 48 built-in skills also appeared in 4 of 6 no-skill trials, so skill lift is not a strict like-for-like comparison across harnesses ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)).

### Stratify negative cells and test against noise

Stratify paired cells by their no-skill baseline `r0` before counting losses. Among the 1,421 audited cells, 823 (58%) had `r0 = 0`, where a loss is arithmetically impossible. Another 259 had `r0 = 1`, where positive lift is impossible and one failure in three with-skill trials yields a 33 pp apparent drop ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Inside the 598 positive-baseline cells (`r0 > 0`), 28% (169 of 598) were negative.

Test negative counts against a zero-effect null by permuting condition labels within each cell, with false discovery rate (FDR) control across tasks. Across 83 observable tasks (100,000 permutations, 10% Benjamini–Hochberg FDR), 26 showed significant positive lift and 0 showed a significant loss. The smallest uncorrected two-sided p-value among all 17 negative tasks was 0.15 ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Pure noise under zero skill effect yields 327.7 expected loss cells (central 95% range 302 to 353), above the 169 observed.

Size trial budgets from power. Assuming independent binary trials at a moderate pass rate across 18 configurations and an uncorrected one-sided 5% test, three trials per condition give about 10 pp task-lift standard error. Detecting a loss at 80% power then needs a true drop above about 24 pp; ten trials per condition lower that planning threshold to around 13 pp ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)).

### Validate skill gates out of sample

Evaluate selective-loading gates on held-out trials excluded from feature calculation and fitting, and rerun the pipeline on label-shuffled nulls ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Group cross-validation folds by task so static skill features cannot act as task IDs, and report loss-detection ROC-AUC inside `r0 > 0`. Checking `r0 > 0` alone yielded 0.829 AUC across all cells by dropping zero-baseline cells. A 17-feature random forest fell from 0.879 ± 0.005 overall under cell folds to 0.524 ± 0.027 inside `r0 > 0` under task-grouped folds (Table VI, 8 seeds) ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)).

To retire skills a model has internalized, withhold the skill on a separate synthesized probe task and trust a high unaided score only when another model gains from that skill. In Wang et al.'s evaluation, unaided verdicts reproduced across tasks more reliably than a raw gain rule (κ = 0.42 against 0.23) ([Wang et al., arXiv:2610.32322v1](https://arxiv.org/abs/2610.32322v1)).

## Why it works

Each check removes a specific measurement confound. Zhu et al. define task validity as requiring a task to be solvable if and only if the agent possesses the target capability ([arXiv:2507.02825v5, §1 and §3](https://arxiv.org/abs/2507.02825v5)). In the SkillsBench audit, undeclared grader conventions let skills supply missing task specifications ([Zhang and Long, arXiv:2611.33943v1, §III-A](https://arxiv.org/abs/2611.33943v1)). Across agentic benchmarks, task-setup and reward-design flaws can under- or overestimate performance by up to 100% in relative terms ([Zhu et al., arXiv:2507.02825v5](https://arxiv.org/abs/2507.02825v5)). Hidden built-in skills shift the control baseline `r0` and dilute task-specific entries.

Offline baseline gating fails through shared-term target leakage and regression to the mean ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). One noisy 3-run estimate `r0` acts as the gate feature, the negative term in `Delta = r1 - r0`, and the fallback score when the gate skips loading. At a 0.7 true pass rate with zero skill effect, three no-skill trials all pass with probability 0.34 (`0.7 × 0.7 × 0.7`). A cutoff gate skips skills on those lucky draws and logs 1.0 against the 0.7 expectation, which adds about +10 pp of phantom gain on that cell ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Held-out scoring and label-shuffled nulls break that coupling.

## When this backfires

- Reading non-significance as proof of safety. Pooled 3-run tests lack power and average across configurations. On held-out splits of 1,202 cells, apparent-loss cells (`Delta < 0`) shrank from −56.2 pp on decision trials to −9.9 pp out of sample (95% CI [−16.8, −2.7]) and stayed negative ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Trajectory studies confirm real regressions: DeepSeek on Codex "passes all three No-Skill runs but times out in all three Benchmark-Skill runs" on `exam-block-sequencing` ([arXiv:2610.08875v2](https://arxiv.org/abs/2610.08875v2)). In ACES, 87 of 947 scored paired cases had negative composite lift; cleaner negative traces showed truncated or meta-level responses, skipped verification, or extra tool calls without improving the answer ([arXiv:2608.20614v1](https://arxiv.org/abs/2608.20614v1)). Treat negative cells as trace-inspection targets.
- Stripping valid procedural guidance while patching prompts. Recalculating cached Excel values before saving is genuine domain practice ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)). Spelling out every implementation step in the prompt turns an engineering task into trivial instruction-following.
- Permuting correlated trials. Within-cell label permutation assumes exchangeable trials; transient API outages or shared container failures affecting one condition batch skew p-values in either direction ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)).
- Treating frozen-snapshot counts as final benchmark numbers. Zhang and Long merged an early non-timeout archive with a timeout-inclusive export covering 83 of 87 tasks, whereas the final SkillsBench evaluation reports +16.6 pp (+4.1 to +25.7 pp) across 18 configurations on all 87 tasks ([Li et al., arXiv:2602.12670v4](https://arxiv.org/abs/2602.12670v4)).

## Example

Two controlled grader checks and one source-code review isolated undeclared scoring rules across three SkillsBench tasks ([Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)):

- `earthquake-plate-calculation` (+72.2 pp across 24 cells): the grader accepts distances within 0.01 km of an EPSG:4087 reference, and only the skill names EPSG:4087. Spherical great-circle (3,552.98 km) and Web Mercator (4,152.56 km) pointed to the same event and scored 0; EPSG:4087 (3,878.27 km) passed all eight assertions.
- `protein-expression-analysis` (+75.9 pp across 18 cells): the grader opens workbooks with `data_only=True`, and only the skill instructs recomputing cached formula values. Two workbooks with identical formulas across all 143 formula cells passed three of six tests without cached values and all six with cached values.
- `flood-risk-analysis` (+76.2 pp across 21 cells, source-code review only): only the skill defines U.S. National Weather Service minor flood stage and daily-maximum threshold conventions.

In the same snapshot, offline log replay made baseline-conditioned gates look effective while label-shuffled nulls produced larger gains and held-out trials showed no statistically significant improvement (Table V, gains in pp over always loading skills, 95% task bootstrap CI; [Zhang and Long, arXiv:2611.33943v1](https://arxiv.org/abs/2611.33943v1)):

| Strategy | Replay gain (95% CI) | Permuted-label gain | Held-out trial gain (95% CI) |
|---|---|---|---|
| Baseline cutoff (`r0 < 0.8`) | +2.92 (+1.93, +4.02) | +4.5 | +0.12 (−0.67, +0.93) |
| RF gate, max gain (17 features) | +2.95 (+1.95, +4.06) | +6.5 | −0.01 (−0.85, +0.87) |
| RF gate, risk averse (17 features) | +2.12 (+1.03, +3.27) | +5.7 | −0.33 (−1.26, +0.65) |
| Best of two (decision winner) | +5.24 (+3.92, +6.63) | +9.7 | −1.61 (−3.01, −0.16) |

High-baseline cells (`r0 >= 0.8`) showed the same regression to the mean: mean lift moved from −16.1 pp on decision trials to −0.5 pp on held-out pairs (95% CI [−4.0, +3.1]).

## Key Takeaways

- Audit prompts against graders with controlled runs before crediting large lifts solely to procedural help; three SkillsBench gap tasks spanned 4% of cells and descriptively accounted for 18% of cumulative lift.
- Log every mounted skill directory in both arms so built-in harness skills do not contaminate the no-skill baseline.
- Stratify by `r0 > 0` and test against a within-cell permutation null before interpreting negative-cell counts as skill harm, while still inspecting negative traces because 3-run tests are underpowered.
- Evaluate any skill-gating policy on held-out trials, label-shuffled nulls, and task-grouped folds, or validate retirement on an independent synthesized probe with cross-model confirmation.

## Related

- [Skill Lift: Measuring What a Skill Adds at Runtime](skill-lift.md) — defines paired runtime lift and why static scans fail to predict it
- [Skill Utility Depends on Model and Harness Configuration](configuration-specific-skill-utility.md) — trajectory evidence of configuration-specific regressions in 3-run SkillsBench cells
- [Specification-Oracle Gap Audits for Test-Graded Evals](specification-oracle-gap-audit.md) — static dependency auditing for undeclared names in code-generation graders
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — sizing trial counts against run-to-run standard deviation before ranking pairs
- [LLM-Driven Benchmark Auditing](llm-benchmark-auditing.md) — cross-verifying benchmark specs, fixtures, and grading scripts with a frontier model
