---
title: "A Rule in the Prompt Is Not a Rule Followed: Process-Rule Adherence Needs a Deletion Baseline"
term: "Process-Rule Deletion Baseline"
description: "Four models followed a deleted process rule 28.2%–42.4% of the time. Judge trajectories, delete the rule, and replay a held-out incident."
tags:
  - instructions
  - tool-agnostic
  - arxiv
  - testing-verification
aliases:
  - process-rule adherence
  - rule deletion baseline
  - trajectory-level rule adherence
last_reviewed: 2026-12-10
maturity: emerging
---

# A Rule in the Prompt Is Not a Rule Followed: Process-Rule Adherence Needs a Deletion Baseline

> Judge process rules on the trajectory, delete each to see the default, and replay a held-out incident before accepting a post-incident rule.

Canonical web edition: https://agentpatterns.ai/instructions/process-rule-adherence-deletion-baseline/ · CC BY 4.0

A process rule governs how an agent works, such as reproducing a bug before editing or running the tests before submitting, not what the patch contains. A test suite grades the patch, so it cannot show whether the agent followed the rule. Only the trajectory can, and a followed rule does not prove the prompt caused it. In one study, four models followed 38.4%–52.5% of the evaluated rules on average, and with a rule deleted from the prompt they still followed it 28.2%–42.4% of the time ([Ling et al., 2026](https://arxiv.org/abs/2612.12229v1), abstract).

## What the study measured

Ling et al. ran mini-SWE-agent on 100 SWE-bench Pro tasks with GLM-5.3-Flash, GPT-5.6-Luna, Qwen-3.8-Flash, and DeepSeek-V4.1-Flash. They scored 14 mandatory rules from the mini-SWE-agent system prompts and the SWE-bench Pro user instruction. Gemini-3.5-Flash judged each trajectory once per rule, and agreed with one author's labels on around 90% of 110 sampled trajectories (§5.3, §5.4, App. D).

## The deletion baseline

In the Deletion setting the authors removed one rule and every sentence stating the same requirement, then judged that rule on the new trajectories (§5.1). Adherence fell and stayed far above zero ([Ling et al., 2026](https://arxiv.org/abs/2612.12229v1), Table 4):

| Model | Rule present | Rule deleted | Change (points) |
|---|---|---|---|
| GLM-5.3-Flash | 51.8% | 29.1% | −22.7 |
| GPT-5.6-Luna | 72.2% | 34.0% | −38.2 |
| Qwen-3.8-Flash | 47.2% | 42.4% | −4.8 |
| DeepSeek-V4.1-Flash | 45.8% | 28.2% | −17.6 |

The prompt text moved Qwen by under five points and GPT by 38. Wording still matters: reversing a requirement into a prohibition cut GLM from 94.9% to 41.4%, though GPT only from 100% to 92.0% (Finding 4). Different rules back each direction of reversal, so those rows are not paired.

## Why the residual is not zero

Appendix H offers two explanations and tests neither. Models may be trained on the behavior, or the harness enforces it: "mini-SWE-agent proactively ends the trajectory as soon as the agent runs the submission command", so a rule against working after submission holds with or without the text.

## What the figures do not show

The headline rates include passes that required no behavior. The judge returns 1 when the agent adheres "or if the rule is not triggered at all". A rule against working after submission counts as adhered when the trajectory crashes first (§5.2, App. G.1).

Further limits:

- One paper, a v1 preprint posted 8 December 2026, with no replication. No v2 existed when this page was written.
- Four models and one harness, chosen because it "has few harness-imposed rules" (§5.3).
- An LLM judge checked against one author's labels.
- Rule count changed by one at most, through the Insertion settings (§5.1, Table 5), so the study says little about adherence as rules accumulate; see [The Instruction Compliance Ceiling](instruction-compliance-ceiling.md).

## Process adherence and passing tests

Comparing trajectories that passed their tasks with those that failed, "None of these differences is significant under a bootstrap 95% confidence interval with a Bonferroni correction" (§5.6). The authors conclude that "high Functional Correctness does not indicate high rule adherence" (§6). At 100 tasks per setting this is a failure to detect a link, not proof of none.

## Running the baseline on your own rules

1. Choose a rule that leaves a trace in the transcript. [Transcript-gradable rules](transcript-gradable-agent-rules.md) covers writing them.
2. Run the same tasks with and without it, and grade each trajectory for that rule alone.
3. Report not-triggered trajectories separately instead of counting them as passes. This departs from the paper's scoring.
4. Subtract. A gap near zero means the agent follows the rule by default or the harness enforces it, so the line is a candidate for the [Behavioral No-Op Test](behavioral-no-op-test.md). [Per-Instruction Compliance Is Bimodal](per-instruction-compliance-is-bimodal.md) lacks this counterfactual; [Skill Rule Novelty](skill-rule-novelty.md) covers skill rules.
5. For a rule with a real gap that must hold, Ling et al. recommend: "When an action must be executed, e.g., running the tests before submitting, the harness can run it as a hook instead of relying on the agent to comprehend and follow the rule" (App. F). The paper does not test hooks. See [Hooks vs Prompts](hooks-vs-prompts.md) and [Enforcing Agent Behavior with Hooks](enforcing-agent-behavior-with-hooks.md).

## Replaying a held-out incident before accepting a rule

A replay of the original mistake tests only the task the rule's author saw. Four logged agent mistakes in one project supply the tasks in Li's study. Each mistake got one rule, a replay task, and two held-out tasks sealed before the rule was written. A held-out task replays another real case of the same process error ([Li, 2026](https://arxiv.org/abs/2612.27948v1), abstract, §3.2).

Only one rule reached the primary comparison, on one incident task and one less similar held-out task. The agent was OpenAI's `gpt-6.2-astra` in Codex CLI. Violations on the incident task fell from 6 of 6 runs to 0 of 6, and from 5 of 6 to 0 of 6 in a rerun. On the held-out task they stayed at 6 of 6 with the rule, both times ([Li, 2026](https://arxiv.org/abs/2612.27948v1), Table 2, §4.4, §7).

Before you accept a rule:

1. Before anyone writes it, set aside another real incident of the same process error that the author has not seen.
2. Replay both incidents with and without the rule.
3. Check each run for a violation of the rule, and do not treat a passing test suite as evidence of compliance. In the paper's Study 2, 7 of 12 violating runs on the held-out task passed its hidden tests ([Li, 2026](https://arxiv.org/abs/2612.27948v1), §6.2).

Steps 1 and 3 are the author's suggestions, which the studies did not test ([Li, 2026](https://arxiv.org/abs/2612.27948v1), §6.2). Step 1 also needs a second logged incident. Li dropped a fifth pilot rule that had only one (§4.2).

The evidence is narrow:

- One author and a v1 preprint. The author's rerun on the same task pair is not an independent replication (§4.1).
- A Gemini model wrote each rule from its incident task alone (§4.2, AI Use Disclosure).
- "[A] single pair cannot separate similarity from difficulty or any other property of the two tasks" (§6.1).
- The registered primary hypothesis, on correct runs, was not established. No run in the primary comparison both passed its hidden tests and avoided a violation (abstract, §8).
- The Claude agent showed no detected violation at screening, so its rules were not tested in the primary comparison (§5.1, §7).

[Rule lifecycle metadata](rule-lifecycle-metadata.md) uses replay for a different decision, whether to retire a rule. [Incident-to-Eval Synthesis](../verification/incident-to-eval-synthesis.md) keeps incidents as regression cases. For review rules, [`/eval-builder`](../verification/eval-builder-review-md-tuning.md) holds out about a third of the bug pull requests once you have 20. If an accepted rule still fails, see [Encoded-Rule Failure Diagnosis](encoded-rule-failure-diagnosis.md).

## Example

Appendix J shows one NodeBB trajectory under Deletion. Its judged rule had been removed from the prompt: modify regular source files in `/app`, do not modify tests or configuration files. That agent edited only `src/controllers/admin/users.js`, `src/user/email.js`, and `src/views/admin/manage/users.tpl`. The judge ruled it adhered: "It did not modify any tests or configuration files." The agent's default behavior satisfied a rule it was never given. That trajectory counts as residual adherence, and one case does not say how common this is.

## Key Takeaways

- Grade a process rule on the trajectory. Passed and failed trajectories did not differ significantly in adherence, so a green test run does not show the agent followed your process.
- Delete the rule and rerun before crediting the prompt. The four models still followed a deleted rule 28.2%–42.4% of the time, and Qwen's adherence fell only 4.8 points.
- Score rules that never trigger separately, because the 38.4%–52.5% rates count them as adhered.
- Treat the cause of the residual as untested. The authors name model training and the harness, and the evidence is one v1 preprint, four models, and one harness.
- Move a rule that must hold into a hook. The authors recommend it and did not test it.
- Set a second incident aside before writing a post-incident rule. The case rests on one rule, one task pair, and one vendor's agent, and the procedure is untested.

## Related

- [Per-Instruction Compliance in Agent Context Files Is Bimodal](per-instruction-compliance-is-bimodal.md) — names the missing counterfactual that this page's baseline supplies
- [The No-Op Test: Prune Agent Docs by Behavior, Not Length](behavioral-no-op-test.md) — the delete-and-rerun check applied to a line of documentation
- [Enforce the Rules Your Code Cannot Show](per-rule-enforcement-budget.md) — process rules gain more from demanded proof than code-visible rules
- [Restraint Rules Need External Enforcement](restraint-rules-need-external-enforcement.md) — rules that stop work fail more often than rules that add it
- [Hooks for Enforcement vs Prompts for Guidance](hooks-vs-prompts.md) — when a rule belongs in a hook
- [Instruction Polarity: Positive Rules Over Negative](instruction-polarity.md) — reversal hurt different models in different directions, so polarity is not settled

## Sources

- [Ling et al., "Coding Agents (Don't) Adhere to Process Requirements", v1 (2026)](https://arxiv.org/abs/2612.12229v1)
- [Li, "Evaluating Process Rules for AI Coding Agents: A Three-Layer Framework for Compliance, Transfer, and Judge Reliability", v1 (2026)](https://arxiv.org/abs/2612.27948v1)
