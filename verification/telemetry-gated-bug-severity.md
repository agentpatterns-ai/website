---
title: "Telemetry-Gated Severity for Agent-Found Bugs"
description: "Rate an ordinary agent-found bug High or Critical only when production telemetry shows its symptom or exact trigger, and cap the rest at Medium."
term: "Telemetry-Gated Severity"
tags:
  - testing-verification
  - agent-design
  - tool-agnostic
  - arxiv
aliases:
  - telemetry-gated bug severity
  - production evidence gate
  - telemetry severity cap
last_reviewed: 2026-12-28
maturity: emerging
---

# Telemetry-Gated Severity for Agent-Found Bugs

> With queryable production telemetry, telemetry-gated severity caps an ordinary agent-found bug at Medium until production shows its symptom or exact trigger.

Canonical web edition: https://agentpatterns.ai/verification/telemetry-gated-bug-severity/ · CC BY 4.0

Telemetry-gated severity is a triage rule for agent bug hunts in a shipped product with queryable production telemetry. You record two ratings. Confidence is the strength of the agent's code trace. Severity is the impact on customers and the service, and production evidence limits it ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

The rule comes from Regression Scout, a workflow that a preprint reports as deployed against Microsoft SQL Server. Hunter agents propose defects, and separate tester agents try to refute them ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

## Apply the gate

For ordinary correctness and performance defects, the preprint sets these terms ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)):

- High or Critical needs production telemetry that shows the defect's symptom or exact trigger at least once. One server and one database are enough, and rarity does not lower severity.
- Feature usage alone does not count.
- A positive control must show that the telemetry source was active in the same window. A zero result proves nothing if the control is empty, the table is missing or part of the query failed.
- If the signal is absent or unavailable, the maximum severity is Medium.
- Critical also needs a critical effect, such as wrong results, data loss, corruption or a crash. A traced path to an escalated symptom class with incident or runbook history also qualifies.

As the one exception, newly identified, code-proven defects in listed security classes may be High or Critical without a production event. The classes are memory corruption, injection, authorization bypass, information disclosure and remote-code execution ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

Capping keeps the finding. Under the deployment's current High-only publication policy, an unpublished candidate keeps its report, duplicate check, telemetry attempt and reproduction. It gets no new draft fix, tester or work item. A later telemetry observation can raise it without rediscovering it ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

## Why it works

An agent can make a convincing code case for a defect that has no measurable production signal. Code reachability does not prove production use ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)). Requiring a matching production event separates severity from plausibility.

A model's own severity estimate can run high. Claude Mythos Preview rated vulnerabilities it found in open-source projects High or Critical. Independent security firms, and in a few cases Anthropic, assessed 1,752 of them. Of those, 90.6% were valid true positives and 62.4% were confirmed as High or Critical ([Anthropic, 2026](https://www.anthropic.com/research/glasswing-initial-update)).

The gate is only as sound as the query behind it. The tester may re-run telemetry queries, but the hunter's recorded evidence decides whether the gate is open ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

## What one deployment shows

The preprint reports a 22 December 2026 snapshot of 679 candidate records from 47 runs. A defect counts as confirmed when a tester agent confirms it and the hunter accepts the verdict ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

- 372 defects were confirmed. The current evidence policy classifies 166 of them as filed: 127 High and 39 Critical. Of the filed set, 145 had telemetry evidence and 21 used the security exception.
- 196 of the confirmed defects (52.7%) lacked qualifying production evidence, so they could not be High or Critical under the policy.
- Ten more had a qualifying signal and stayed Medium on impact.

The study is observational and has no gate-removed comparison. It cannot show that gated ratings are more correct than ungated ones ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

## When this backfires

A missing signal caps an ordinary finding at Medium, and the workflow that runs the gate has limits of its own ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)):

- Silent wrong results leave no crash to match. Logic bugs return an incorrect result, such as a missing row, without crashing the database ([Rigger and Su, 2020](https://arxiv.org/abs/2001.04174v1)). If telemetry records neither the symptom nor the exact trigger, the bug can be Medium at most.
- Setup costs come first. Each area needed a telemetry ontology (a map from each feature to its code anchors and telemetry) and a verified code knowledge graph. The preprint reports no token or money cost ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).
- The tester is another LLM agent that may share the hunter's model family, so their errors are not statistically independent ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)).

With a human triager, you can instead keep impact and observed exposure as separate fields and sort on both.

## Example

One vector-search hunt in Regression Scout found one defect with a production match and one without ([Leeka, 2026](https://arxiv.org/abs/2612.40654v1)):

- Memory leak: two sites in the search path allocated per-execution memory-accounting state and failed to release it. The production query matched the exact trigger in 512 sampled executions across 13 servers and 14 databases over seven days. The isolated retail build retained about 4,096 bytes per execution.
- Vector-index maintenance defect: the bug was real and reproducible, but the production query found no evidence of its exact trigger or symptom. The gate capped it at Medium.

## Key Takeaways

- Store the evidence query with each capped finding and schedule its re-run, especially where publication starts at High.
- Before you adopt the gate, write a positive control for each signal. An area where you cannot do this needs a different ranking method.
- Name the bypass classes before the first hunt rather than deciding them per finding.

## Related

- [Reproduce-Before-Report Verification Gate](../code-review/reproduce-before-report-verification-gate.md) — drops a finding the verifier cannot reproduce, where this gate keeps and caps an ordinary one that production has not shown
- [Agent Bug Findings Are Not the Maintainer Backlog](../patterns/anti-patterns/agent-bug-findings-as-maintainer-backlog.md) — another ranking signal, how often repeated runs report the same finding
- [Agent-Driven Fuzzing with Human-Gated Crash Triage](../workflows/agent-driven-fuzzing-human-gated-triage.md) — a person, not production data, confirms each vulnerability verdict
