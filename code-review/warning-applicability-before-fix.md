---
title: "Check That a Review Warning Applies Before Fixing It"
term: "Warning Applicability Check"
description: "On 74 merged agent-authored security-fix PRs, 34 of 40 unsupported fix claims answered likely inapplicable warnings. Judge the warning first."
aliases:
  - applicability check for review warnings
  - fix unverified review label
  - inapplicable security review warnings
tags:
  - code-review
  - testing-verification
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-20
maturity: emerging
---

# Check That a Review Warning Applies Before Fixing It

> Judge whether a security review warning applies before fixing it. In one study, most unsupported fix claims answered likely inapplicable warnings.

Canonical web edition: https://agentpatterns.ai/code-review/warning-applicability-before-fix/ · CC BY 4.0

Before you edit code for a security warning in pull request review, decide whether it applies to the revision it was raised on. That holds whether a scanner, review tool, agent or person raised it. The support is one study, and its proposed reporting rule is untested ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)). Rejecting a warning has its own error rate ([arXiv:2601.22952v3](https://arxiv.org/abs/2601.22952v3)).

Selvanayagam and Lam coded 120 review concerns raised before merge on 74 merged, agent-authored security-fix pull requests from 70 repositories. Of the 93 that alleged a security weakness, they judged 57 likely inapplicable (61%, 95% CI 50 to 72), meaning cited evidence defeated the warning. They judged 32 plausible and could not assess 4 ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)). Both coders were authors of the study, and they reached all but four verdicts by reading code.

A fix claim in this study is a reply saying the concern is fixed (22 cases). It is also a change made for the concern without that statement (33). The merged code supported 15 of those 55 claims. Of the other 40, 34 answered likely inapplicable warnings. Another 3 answered warnings the coders could not assess, and 3 answered plausible warnings not fully resolved. Where a plausible warning drew a claim, the merged code fully resolved it in 15 of 18 cases ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

On likely inapplicable warnings, user accounts made 26 fixes and coding agents 8, usually by applying a scanner's or review tool's suggestion. A user account may still be agent-driven ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

## Ask the questions in order

The paper turns its coding into four questions ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

| Question | What to read |
|---|---|
| Does the warning apply? | The reviewed revision, and whatever supports or defeats the warning |
| What remains at merge? | The flagged condition on every flagged path in the merged code |
| What supports that? | Code reasoning, a targeted test or a relevant tool result on that revision |
| Can another reader check it? | Links from the concern to the revision, the reason and any test |

Answer the first before you read any reply. "Applicability is judged first, at the reviewed revision and before any reply is read, so that a confident reply cannot influence the verdict" ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

Mark a warning likely inapplicable only when you can cite what defeats it. Of the study's 57 likely inapplicable warnings, 31 met an existing guard or had no attacker-controlled input reaching them. Another 9 misread the code, 8 flagged test-only code and 9 rested on points such as a framework default. A participant's rejection alone never defeated a warning ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

## Report fixed only with a check

For bots that answer review comments, the authors propose three labels ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)):

- Fixed, "only when it can link to a reproducible check specific to that finding that fails on the flagged revision and passes on the proposed one". The thread keeps the check, both commit identifiers and both results.
- Fix unverified, when that evidence is missing.
- Inapplicable, when an existing guard already blocks the reported behavior. The reply cites the guard.

Review an applied suggestion as a new change, and run the code it touches. The study found 7 concerns where the change appears to have broken working code, 5 of them on likely inapplicable warnings. They reproduced 1, inferred 6 from reading and call the count a lower bound. No review thread noticed any of the 7 ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

## Why it works

A fix claim, a resolved thread and a merge each suggest a concern is closed without showing that the flagged condition is gone. Across the 93 security concerns, counting merges credits 93 repairs, counting fix claims credits 55, and reading the merged code credits 15. Of 24 resolved inline threads on security concerns, the merged code supported 3. None of the 22 stated claims cited a test or check on the changed code ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

A check run on both revisions ties the claim to the condition: "The before-and-after requirement matters most, because a check that passes on the proposed revision may also have passed before the edit, for example when a guard already handled the case" ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

## When this backfires

- An agent records rejections with nobody reviewing them. Xiong and Zhang ran SWE-agent with Claude Sonnet 4 on true vulnerabilities in the OWASP Benchmark for Java. It completed 1,411 runs and labeled 314 true vulnerabilities as false positives (22.25%). The miss rate was 50% or higher for weak cryptography, weak hashing, trust boundary and secure cookie cases. For injection classes it was at most 2.38% ([arXiv:2601.22952v3](https://arxiv.org/abs/2601.22952v3)). That is alert filtering on a benchmark, not pull request review. Send rejections of weak cryptography, weak hashing, trust boundary and secure cookie alerts to a person.
- You treat low applicability as a reason to skip warnings. All 14 plausible warnings with no fix claim persisted at merge ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).
- No test or scanner can express the condition, as with some policy or configuration choices. Those findings can never earn Fixed, and reviewers may learn to ignore Fix unverified (inference).
- The patch is cheap and the touched code has strong tests. Reading guards and data flow can then cost more than applying the suggestion and letting the tests catch a break (inference).
- A green scanner gates merge. A sound rejection then needs a [recorded dismissal reason](dismissal-reason-capture.md), or the pressure to edit until the scanner is quiet remains (inference).

The study has no human-authored comparison, covers only merged pull requests and public records, and did not verify exploitability ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

## Example

Two cases from the study show a fix on record without a working repair ([arXiv:2612.25697v1](https://arxiv.org/abs/2612.25697v1)).

In the first, an agent replied that every Checkov problem was resolved. The authors reran Checkov on both commits: 17 of 29 findings had cleared and 12 remained in the merged revision. One check passed because the agent added a placeholder image digest, which the authors infer would stop the deployment from pulling its image.

In the second, someone applied a Copilot suggestion for a warning the coders judged inapplicable. It passed a list where a string was expected, so the script's commit step always failed. The authors reproduced that failure locally. Its record shows a resolved thread and a merge.

## Key Takeaways

- Write the applicability verdict before you read the replies, and name the guard or code that decides it.
- Let your review bot output "fix unverified", so a missing check shows up in the thread.
- Run the code an applied suggestion touches, even when a tool wrote the suggestion.
- When you evaluate an agent, score applicability, repair, evidence and preserved behavior separately, and credit justified rejections.

## Related

- [Treating a Cleared Review Comment as a Fixed Flaw](../patterns/anti-patterns/cleared-review-comment-as-fix.md) — a revision can satisfy the comment while the vulnerability survives
- [Out-of-Query Evidence for Agent-Fixed Code Scanning Alerts](../verification/out-of-query-evidence-code-scanning-alerts.md) — why a closed scanner alert is weaker evidence of repair than it looks, and when it is sufficient
- [Four Producer Verdicts for Resolving Reviewer Findings](resolving-reviewer-findings.md) — the reply set for an agent that contests a finding with evidence
- [Agent-Resolved Review Threads](agent-resolved-review-threads.md) — what a resolved thread does and does not prove
- [Batched Suggestion Application](batched-suggestion-application.md) — applying agent suggestions in groups without rubber-stamping them
