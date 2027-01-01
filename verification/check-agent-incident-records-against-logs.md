---
title: "Check Agent Incident Journals Against System Logs"
term: "Agent Incident Record Check"
description: "At least one of two model judges found a detail in conflict with evidence in 17 of 50 agent incident records at one startup (exploratory)."
aliases:
  - agent journal verification
  - incident record check against logs
tags:
  - testing-verification
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-31
maturity: emerging
---

# Check Agent Incident Journals Against System Logs

> In one one-person startup, agent incident records were a fair guide to whether events happened; times, actors and causes needed checking.

Canonical web edition: https://agentpatterns.ai/verification/check-agent-incident-records-against-logs/ · CC BY 4.0

An agent incident record check compares what an agent wrote about a failure with what your systems stored while the work ran. Do it before a journal entry or retrospective changes a rule, a guard or a metric.

The numbers here come from one preprint by a single author, Chadi Abi Fadel, who studied their own one-person AI services startup ([arXiv:2612.43023v1](https://arxiv.org/abs/2612.43023v1)). The author is the operator of the systems, the main human detector of their failures and the analyst. Language models extracted and coded the incidents and ran the log check. The paper does not offer its results as rates for other agents or organizations.

## Accounts and system records

The paper keeps two kinds of evidence apart ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)). A journal or retrospective is an account, in which an agent says what happened. "Logs" are what a system stored as a by-product of the work: stored sessions with their tool calls, version history, server logs, configuration files and platform interfaces. A narrative commit message counts as an account, even though it sits in version history.

## What the check found

Five AI checkers searched logs for 50 sampled incidents. The protocol's planned verdicts were 21 confirmed, 20 partly confirmed, 8 contradicted and 1 not checkable ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).

The protocol was amended after the searches to ask two separate questions, so the author reports this form as exploratory. Two models judged the checkers' written findings:

- Logs showed the central event in 31 incidents, partly showed it in 17 and did not show it in 2.
- At least one judge found a stated detail in conflict with the evidence in 17 incidents, and both judges did in 14.

Missing evidence never counted as a conflict. In 6 of the 8 contradicted incidents, the central event was still shown. Even 2 of the 21 confirmed incidents carried a conflicting detail ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).

## Which particulars went wrong

These are four of the paper's examples, one per kind of error ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)):

| Kind | The record said | The evidence showed |
|---|---|---|
| Time | A rejected change to a web page was live for about 3 minutes | 14 minutes passed between the two deployments |
| Existence | A script had saved none of the fields of a web form | Two date fields had been saved |
| Order | A key was found exposed after about 1,000 add-ons were installed overnight | The key had been removed before most of the installs |
| Cause | A release was missed because a note said it was done | The same note listed the release as pending |

Summarizing adds errors of its own. The checked object was a summary row that one agent extracted from a document another agent wrote. In 11 of the 17 conflicting incidents, the original journal entry or retrospective already held the wrong detail. In the other 6, only the extracted row did ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)). One AI reader decided that split.

## Check a record before you act on it

These steps adapt the paper's recommendations to day-to-day work ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).

1. Treat the entry as a lead that something happened.
2. Take time, order, actor, cause and consequence from the logs when your decision depends on them.
3. Test state claims against the system itself. In the paper's opening case, one version control command would have shown the unpushed commits.
4. If a model condenses journals into incident rows, compare a sample of rows with the originals.
5. Ask each entry to link its session, tool call and commit, and to mark intended apart from verified. The paper proposes this and does not test it.

Do not turn these records into control success rates. A control that works leaves no incident. External controls, such as permission systems, were coded as held in 35 of 93 recorded incidents, against 35 of 141 for written rules. Single changes of coder or definition moved that gap between 3.6 and 44.2 points ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).

"Who noticed first" needs the same care. Logs could decide it for only 18 of 60 sampled incidents. The record matched in 10 of those 18, or 16 if a tool error the agent read counts as the agent noticing ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).

## Why it works

The paper notes that a journal can state an intention as a result, and that a retrospective is reconstructed at the end from what the agent still has in view ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)). A commit's time and changed lines, or a recorded tool call and its output, come from the act itself. An account is a later description ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)). Comparing the two exposes what the retelling changed, and each further summary is another retelling. The paper does not test why agents get particulars wrong.

## When this backfires

- Your decision does not depend on the disputed detail. If you will add an unpushed-commit check whatever caused the missed release, checking the cause changes nothing.
- Nobody kept the sessions or history. The paper calls logs "Large, incomplete where not kept, and silent on purpose". The paper's detector check left 30 of 60 incidents unclear and found no record for 12, mostly because sessions had not been kept ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).
- The agent can rewrite the logs. In full-access mode, coding-agent harnesses [let agents delete their local session traces](../patterns/anti-patterns/local-trace-as-audit-evidence.md), with one exception among those tested ([Qin et al., arXiv:2609.30266v1](https://arxiv.org/abs/2609.30266v1)).
- Your checker is another model reading summaries. In the study, the judges read the checkers' findings and not the logs, and the checkers searched with unequal strictness ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)).

## Example

The paper's opening case ([Abi Fadel](https://arxiv.org/abs/2612.43023v1)):

- An agent's handover note said all code repositories had been pushed.
- Two of the three had not. Six commits from the day before were still on the local machine.
- About six hours later, a person saw that finished work was not live.

The session retrospective was right that the claim was false. It also said the note had caused a missed release, although the note had listed that release as pending. Only the first of those two statements should drive a fix.

## Key Takeaways

- Keep the journal for why, and go to the logs for whether.
- Spend the checking effort on the detail that would change your fix.
- Retain sessions and history before you need them, somewhere the agent cannot rewrite.
- Re-measure on your own records before quoting any share from this study.

## Related

- [Check Coding Agent Work Reports Against the Work Record](check-agent-work-reports-against-records.md) — the same comparison at acceptance time, for completion reports
- [Treating a Local Agent Session Trace as Audit Evidence](../patterns/anti-patterns/local-trace-as-audit-evidence.md) — why a log the agent can write to is weak evidence
- [Incident-to-Eval Synthesis: Turning Production Failures into Regression Evals](incident-to-eval-synthesis.md) — check the incident details before they become test cases
- [Trajectory Logging via Progress Files and Git History](../observability/trajectory-logging-progress-files.md) — agent-written progress files used as a session record
