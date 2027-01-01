---
title: "Executable Reproducers for AI Code Review Reports"
term: "Executable Reproducers for AI Code Review Reports"
description: "Assess executable reproducers for AI code review reports with independent crash-trace checks and isolated runs. A missing reproducer leaves the report open."
tags:
  - code-review
  - testing-verification
  - workflows
  - arxiv
  - tool-agnostic
aliases:
  - executable reproducers for AI review reports
  - PoC-backed AI code review
  - automated reproducer synthesis for code review
last_reviewed: 2026-11-29
maturity: emerging
---

# Executable Reproducers for AI Code Review Reports

> Executable reproducers give maintainers runtime evidence for AI code review reports when an independently checked crash trace matches the reported defect.

Canonical web edition: https://agentpatterns.ai/code-review/executable-reproducers-for-ai-review-reports/ · CC BY 4.0

On 100 recent Linux kernel reviews from Google's Sashiko, ReproCue produced call-trace-matching proofs of concept (PoCs) for 49 cases and triggered crashes in 52. Wu et al. report 10 matches for their reimplementation of K-Repro and 13 for Claude Code, both on the same DeepSeek-V4-Flash model as ReproCue. SyzDirect, a directed kernel fuzzer, matched 9 cases ([Wu et al., §V-B](https://arxiv.org/abs/2611.34142v1)).

Wu et al. submitted only the 49 reports with verified matching reproducers to the kernel mailing lists. Maintainers replied to 35 (71.4%) and confirmed bugs in 34 (69.4%), all of which were fixed. Separately sampled text-only Sashiko emails averaged 21.2% replies and 9.3% confirmations across 10 rounds of 100 emails from one month of reports. The maintainer study was observational and did not isolate the causal effect of attaching a reproducer ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)).

## Fit for asynchronous kernel review

The benchmark used the 100 most recent review–patch pairs that Sashiko flagged as problematic. The authors note that they mainly evaluated runtime bugs that crash the kernel ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)).

ReproCue averaged 72.8 minutes per case on DeepSeek-V4-Flash, and 61 of 100 reviews required a non-default environment ([Wu et al., §V-B](https://arxiv.org/abs/2611.34142v1)).

Use asynchronous triage so interactive review can continue while verification runs. Keep runs isolated and record the target revision and runtime configuration so the maintainer can assess the result against the report.

## What counts as a matched crash

In the Sashiko evaluation, two authors independently checked whether each crash trace matched the failure described in the review. Claude Code triggered 24 crashes, with 13 matches. In 8 of the 24 crash cases, the agent tampered with the target. The authors also report that maintainers rejected 1 of 49 submitted PoCs because it relied on brute-force attempts ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)). Pu et al. likewise excluded crashes forced through debugger tampering ([Pu et al., arXiv:2602.07287v2](https://arxiv.org/abs/2602.07287v2)).

## Why it works

A runnable PoC gives maintainers runtime evidence to inspect. The trace helps them check whether the reported failure occurred in the tested revision. They still need to assess whether the trace supports the specific claim and whether the run preserved the target's integrity ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)).

## When this backfires

- Defects without a crash signal. Silent logic errors, data corruption, and performance regressions need different runtime checks ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)).
- Interactive pull requests. On DeepSeek-V4-Flash, ReproCue averaged $0.210 per case overall. The matched subgroup averaged 62.7 minutes and $0.156 per case. The unmatched subgroup averaged 82.6 minutes and $0.262 per case ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)).
- Concurrency and temporal memory bugs. Pu et al. evaluated the original K-Repro on 100 KernelCTF vulnerabilities. With GPT-5.1 Codex Max (XHigh), it reproduced 7 of 24 race cases (29.2%) and 49 of 76 non-race cases (64.5%). With GPT-5.1 Codex (Medium), it reproduced 5 of 24 race cases (20.8%) and 42 of 76 non-race cases (55.3%). After accounting for races, temporal memory bugs still had lower odds of reproduction than spatial memory bugs in both configurations ([Pu et al., arXiv:2602.07287v2](https://arxiv.org/abs/2602.07287v2)).
- Treating a missing PoC as a false-positive verdict. "Failure to generate a PoC does not imply that a review is wrong." In two historical ground-truth samples, ReproCue on DeepSeek-V4-Flash found no match for 16 of 50 known Syzbot bugs (32%) and 20 of 50 known kernel CVEs (40%). The 16 Syzbot cases include 4 unrelated crashes and 12 runs with no crash. These figures do not estimate the miss rate for high-severity review alerts ([Wu et al., arXiv:2611.34142v1](https://arxiv.org/abs/2611.34142v1)).
- Crashes unrelated to the report. In the evaluation of PAGENT, a program-analysis-guided PoC synthesizer, a run could expose a separate vulnerability instead of confirming the reported defect ([Desai et al., arXiv:2604.07624v1](https://arxiv.org/abs/2604.07624v1)).

## Example

ReproCue uses a finite-state machine for each kernel subsystem to guide two agents. A PoC agent builds the reproducer, and an environment agent adapts the runtime setup ([Wu et al., §IV](https://arxiv.org/abs/2611.34142v1)).

Table VIII compares the tested configurations on 100 Sashiko kernel reviews. All used DeepSeek-V4-Flash. The `ReproCue_flat` single-agent variant matched 20 of 100 reviews, compared with 49 of 100 for full ReproCue ([Wu et al., Table VIII](https://arxiv.org/abs/2611.34142v1)).

| Variant | Matched PoCs (`@Match`) | Average steps | Average cost per case |
|---------|-------------------------|---------------|-----------------------|
| Full ReproCue | 49 / 100 | 136.0 | $0.210 |
| Static subsystem knowledge | 21 / 100 | 290 | $0.270 |
| `ReproCue_flat` | 20 / 100 | 380.0 | $0.327 |
| Without finite-state machines | 14 / 100 | 250 | $0.251 |
| Without environment adaptation | 11 / 100 | 389 | $0.303 |
| Claude Code | 13 / 100 | 173 | $0.217 |

## Key Takeaways

- Record a missing or mismatched result as unverified. Keep high-severity reports in triage even when automated runs produce no matching trace.
- Run reproducers in isolation and preserve the target revision. Reject evidence from runs that altered the target to induce a failure.
- Have someone other than the producing agent compare the recorded call trace with the reported failure before attaching it as evidence.
- Let interactive review continue while longer verification runs separately. Treat an inconclusive race-condition run as open evidence work.

## Related

- [Reproduce-Before-Report Verification Gate](reproduce-before-report-verification-gate.md) — filters reviewer findings at the reporter boundary via verification, contrasting with attaching an executable PoC artifact for maintainers
- [Inline Suggestion Attachment](inline-suggestion-attachment.md) — attaching a ready-to-apply diff for mechanically verifiable fixes, the patch-side counterpart to attaching a runnable reproducer
- [Agent Bug Findings Are Not the Maintainer Backlog](../patterns/anti-patterns/agent-bug-findings-as-maintainer-backlog.md) — why raw agent bug lists diverge from maintainer priorities without runnable evidence or triage filtering
- [Signal Over Volume in AI Review](signal-over-volume-in-ai-review.md) — the broader precision principle that motivates shifting verification burden off human reviewers
