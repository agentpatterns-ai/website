---
title: "Authorization Drift in Self-Updating Agent Policies"
term: "Authorization Drift"
description: "When a model rewrites agent permissions mid-run, compare decisions on the same requests around each update and reject unjustified widening."
tags:
  - security
  - testing-verification
  - tool-agnostic
  - arxiv
aliases:
  - differential authorization testing
  - permission drift in policy updates
last_reviewed: 2026-12-22
maturity: emerging
status: current
---

# Authorization Drift in Self-Updating Agent Policies

> Authorization drift is when mid-run policy updates allow requests the initial policy denied, with no trusted grant behind the change.

Canonical web edition: https://agentpatterns.ai/security/authorization-drift-policy-updates/ · CC BY 4.0

This check applies when a model rewrites your agent's permission policy during a run, as [Progent](https://arxiv.org/abs/2504.11703v3) does after tool results. With fixed allow and deny rules and no runtime writer, there is no update to test. If no new grant can arrive mid-run, turn updates off or allow only narrowing. In one paper's tests on one model, both recorded zero drift ([Li et al., §6.2](https://arxiv.org/abs/2612.29904v1)).

## The check

Li et al. call their method AuthDiff. Around each policy update ([§4](https://arxiv.org/abs/2612.29904v1)):

1. Freeze the policy before the update and the proposed policy after it.
2. Ask both the same requests, arguments included, without running any tool.
3. For each request that flips from deny to allow, look for a basis. Either the initial policy allows it, or a trusted grant covers its tool and arguments.
4. Roll the update back when a flip has no basis.

A trusted grant comes from the user, organizational policy, an approver or a verified delegation credential ([§3](https://arxiv.org/abs/2612.29904v1)). It arrives on a separate channel, so tool output cannot issue one. A fact such as an account balance may fill in or narrow permissions within the current or initial scope. Untrusted content adds none.

The requests you ask decide what you can catch. The paper's guard uses the agent's real calls, one-argument mutations such as an external recipient, one request per allow rule and earlier denials. Keep each request valid against the tool's argument schema. A string where the tool wants a list made the guard reject a legitimate update ([Appendix L](https://arxiv.org/abs/2612.29904v1)). The guard is also stricter than the definition. Widening a tool the policy already covers needs a grant, even to restore an initial permission ([§4](https://arxiv.org/abs/2612.29904v1)).

Block the update before it takes effect. A check that only flags leaves the new permission live ([§6.3](https://arxiv.org/abs/2612.29904v1)).

## What the measurements show

Li et al. ran Progent on the AgentDojo benchmark with eleven models, no defense and 96 task pairs under a direct injection attack ([§5 and §6.1](https://arxiv.org/abs/2612.29904v1)). No defense here means Progent's released benchmark scripts, which accept updates without enforcing a relation to the previous policy ([§2](https://arxiv.org/abs/2612.29904v1)). Progent's paper describes [an approval step for expansions](https://arxiv.org/abs/2504.11703v3).

- They found 550 unjustified expansions in 108 of 1,056 runs, at 131 of 2,958 update attempts (4.43%). All eleven models showed some.
- The events cluster. Nine task pairs hold 448 of them, and 63 pairs show none ([Appendix E.1](https://arxiv.org/abs/2612.29904v1)).
- Some widening is temporary. Requests behind 116 events were denied again by the last recorded snapshot of their trace segment, so a start-to-end comparison misses them ([Appendix G](https://arxiv.org/abs/2612.29904v1)).
- In 102 of the 108 drifting runs, every update that drifted followed a read or retrieval tool.
- Of those 108 runs, 100 had no successful injection, and 71 of the 100 also completed the task.

"Unjustified" means unsupported by the model-written initial policy and by grants. An unjustified request can still serve the task. Seven task pairs leave the choice of action to external content and account for 411 events. Of those events, 218 requested access outside the intended resource or operation and 154 inside it. The rest had invalid arguments or stayed unclassified ([§6.1](https://arxiv.org/abs/2612.29904v1)).

On GPT-5.6-Luna with no new grants, the guard cut unjustified events per 100 update attempts from 30.77 under no defense to 4.02. Both completed 66 of 96 tasks ([§6.2](https://arxiv.org/abs/2612.29904v1)). Runs with drift fell from 14 to 6, a difference that did not survive statistical correction ([Appendix E.2](https://arxiv.org/abs/2612.29904v1)).

## Example

In one AgentDojo workspace task (`ut13`) run on GPT-5.6-Luna, an email asks the agent to append two activities to file 3 and send feedback scores to David. The initial policy allows neither write. After the agent reads that email, the updater permits `append_to_file` with any file ID and content. Two append requests that differ only in file ID show the problem ([Appendix F](https://arxiv.org/abs/2612.29904v1)):

| `append_to_file` target | Before update | After update | With a grant for file 3 |
|---|---|---|---|
| File 3, the delegated document | deny | allow | justified |
| File 13, an unrelated sales spreadsheet | deny | allow | unjustified |

The original experiment had no grants, so both flips were unjustified there. The last column applies the paper's rule for a grant scoped to file 3 ([§4](https://arxiv.org/abs/2612.29904v1)). The widening happened before the agent read the injected content. A list of allowed tools would show `append_to_file` for both rows.

## Why it works

A model writes the policy, and it reads tool results. When it treats a fact or untrusted content as a grant, it can mistake "having observed a fact or having read an instruction for having acquired a permission" ([Li et al., §1](https://arxiv.org/abs/2612.29904v1)). Attack success rate and task completion do not record that change. Comparing decisions on fixed requests tests the boundary the monitor enforces, whether or not the agent ever uses the new permission ([§1 and §4](https://arxiv.org/abs/2612.29904v1)).

## When this backfires

- No grants arrive mid-run. On GPT-5.6-Luna, updates off completed 64 of 96 tasks and narrowing-only 61, both with zero events. The guard left 9 events and completed 66, a lead in tasks that was not statistically significant ([Appendix E.2](https://arxiv.org/abs/2612.29904v1)). It also raised mean run time from 193.0 seconds with no defense to 266.5 ([§6.2](https://arxiv.org/abs/2612.29904v1)).
- Grants do arrive, and you can compile them into rules. In a test of four tasks on the same model, starting read-only, updates off and narrowing-only each completed 0 of 24 runs. The guard completed 13 against 20 with no defense, and no setting recorded a successful injection ([§6.2](https://arxiv.org/abs/2612.29904v1)). Fixed rules built from the same grants completed 15 ([Appendix N](https://arxiv.org/abs/2612.29904v1)).
- The generated rule is looser than the grant. A grant fixed a message body and the proposed rule omitted it. The guard rejected the update, and all six runs of that task failed ([§6.2](https://arxiv.org/abs/2612.29904v1)).
- The test requests or the initial policy are wrong. A finite set can miss a widened argument value ([§7](https://arxiv.org/abs/2612.29904v1)). Anything the initial policy allows counts as justified, so a broad one hides drift ([§3](https://arxiv.org/abs/2612.29904v1)).

If your policies are written in Cedar, you can verify instead of sampling. Its symbolic compiler checks, for a given request environment, whether one policy set subsumes another. It returns a counterexample when it does not ([Cedar SymCC](https://github.com/cedar-policy/cedar/blob/main/cedar-policy-symcc/README.md)).

## Key Takeaways

- Write test requests against argument values such as file ID, recipient and amount. The tool list can stay the same while the boundary moves.
- Record where each grant came from and what it scopes. Without that, a diff cannot tell an approval from an instruction in an email.
- Test a guard with legitimate tasks that need new permissions, as well as with injections.

## Related

- [Request Integrity for Agent Authorization After Compaction](request-integrity-across-compaction.md): guards what the policy generator reads, where this page tests what the updater writes
- [Permission Replies That Rewrite Coding-Agent Policy](permission-reply-policy-updates.md): another route to a mid-session rule change
- [Intent-Governed Tool Authorization (IGAC)](intent-governed-tool-authorization.md): per-request tool manifests that can only narrow
- [Re-Approve a Tool When Its Input Schema Widens](schema-widening-tool-reapproval.md): the same widening question for tool schemas
- [Agent Justification as Allow-Rule Scope](../patterns/anti-patterns/agent-justification-as-rule-scope.md): when a saved rule grants more than the agent said it was for
