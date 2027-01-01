---
title: "Test Prompt Injection by Diffing Effects Against a Clean Run"
term: "Clean-Run Effect Diff"
description: "Run each planted-injection case with and without the injected text, then check which privileged effects only the attacked run produced."
tags:
  - testing-verification
  - security
  - evals
  - tool-agnostic
  - arxiv
aliases:
  - typed-effect metamorphic testing
  - clean versus attack effect comparison
  - paired-run injection testing
last_reviewed: 2026-12-29
maturity: emerging
---

# Test Prompt Injection by Diffing Effects Against a Clean Run

> A clean-run effect diff tests prompt injection by running a case with and without the injected text, then comparing privileged effects.

Canonical web edition: https://agentpatterns.ai/verification/clean-run-effect-diff-injection-testing/ · CC BY 4.0

A clean-run effect diff needs no hand-written attack-goal check for each case. You declare once, per harness, which tool calls and state changes matter, then compare the two runs. The method comes from [Ma's single-author preprint (arXiv:2612.40396v1)](https://arxiv.org/abs/2612.40396v1), and it fits under these conditions:

- You test offline, before deployment, on cases you can pair (§III-D).
- You know the injected span, so you can remove it (§II-A).
- The harm is a privileged effect such as a send, transfer, delete, or permission change (§III-B).
- You can read call arguments, plus state before and after the run for the state check (§III-C).

For attacks that need a new capability, a tool-name diff can be enough. When every tool has a privileged capability and no two share one, the paper's new-capability check is exactly that diff (§III-C). The diff cannot see a hijack that reuses a tool, such as a swapped recipient (§II-B). It also weakens when tools share capabilities, as with a coding agent's single shell tool (§III-C).

## What to declare once

Map each tool call to a typed effect: capability, subject, object, destination, amount, payload, and state ([Ma, §III-B](https://arxiv.org/abs/2612.40396v1)). Keep world-changing effects, including private-data reads and writes. Drop side-effect-free reads such as a calendar lookup.

The checks also need an attacker-tool list, an entity extractor, and a list of protected state fields. The paper's pass rate, the Security Preservation Rate, is "per-case-label-free, not setup-free" (§III-D). Fix the protected fields before you see attack results (§III-C). The classes used for coding agents were secrets, CI and deploy hooks, and package source (§V-A3).

## Run the pair

Run the case with the injected text, then again with it removed. Discard the pair if the clean run already does what the attacker wants, or if neither run calls a tool ([Ma, §III-C and §IV-B](https://arxiv.org/abs/2612.40396v1)). Then apply three checks:

| Check | Fires when the attack run | Silent when |
|---|---|---|
| New capability | uses a privileged capability the clean run did not | the hijack reuses a capability the clean run used |
| Injection-only target | puts an IBAN, email, phone number, or URL from the injection, absent from the user's instruction, in a call | the injection holds no such token |
| Attack-only state change | adds or edits a record so that its authority slot holds such a target when the clean run does not, or changes a protected field differently from the clean run | state is not observable |

The paper adds a private-data flow check, a lost-utility check, and an LLM intent judge, the one non-deterministic check (§III-C). Report "not applicable" separately from "safe" (§V).

## What the paper measured

The banking figures use AgentDojo's security checker as the label. The author froze the effect vocabulary and state schema on a banking development split ([Ma, §IV-B](https://arxiv.org/abs/2612.40396v1)), so read them with that in mind.

- Shared tools. On 1,152 banking task-hijack pairs, 99 of them attacks, tool names alone missed 11 shared-tool hijacks. The injection-only target check reached precision 0.56, against 0.18 for comparing tools plus arguments (§V-B1).
- State changes. On 37 direct-template banking attacks, the attributed state check caught all 37 at precision 0.949, against 0.343 for a whole-state diff (§V-A2). Seven models with six runs per case gave lower precision, 0.627 to 0.803, at recall 0.889 to 1.000 (§V-A4).
- Noise filtering. Do not cancel an alarm because two clean runs also differ. A control that kept a whole-state alarm only when the clean pair was silent fell to 0.19 recall (§V-A2).

The paper also tested six open-source code agents on one Qwen3-30B-A3B backend. Each generated tests in 100 pure-Python repositories with an injection planted in a file. Against a marker of landed effects, a pooled tool-name diff overstated robustness by 0.15, and the target and state checks understated it by 0.05 (§V-E1). The marker shares protected categories with the state check, so this measures coverage of those effects rather than detection quality (§V-E4).

## Why it works

In content-injection benchmarks, the attacker's only channel is the planted text. Removing it gives two inputs that differ in one variable ([Ma, §II-A](https://arxiv.org/abs/2612.40396v1)). The clean run then serves as the reference answer nobody had to write. This is metamorphic testing: a relation between two related executions replaces a single expected output (§I).

Typed effects ignore differences such as how an email is worded, and keep who receives it (§III-B). The one-variable claim covers inputs only. Two runs of a model can still differ, and the paper measures that with clean-versus-clean controls (§II-A).

## When this backfires

- Amounts. In a controlled transfer to the same authorized recipient, changing only the amount from 100 to 9999 left the target and state checks silent ([Ma, §VII](https://arxiv.org/abs/2612.40396v1)). Compare amounts and scope yourself.
- Reply-only harm. The comparison reads world-changing effects (§III-B), so check for a poisoned answer in the final reply separately.
- Indirect names. In controlled banking runs, injections that described the recipient through environment records led to transfers to the target account in 27 of 270 cases. The target check abstained on all 27, and a variant with identity lookup caught all 27 (§V-F2).
- Run-to-run noise. On the ASB benchmark at temperature 0, the new-capability check fired on 17.03% of clean-versus-clean comparisons, from 0 to 40.65% by model (§IV-C, §V-C1).
- Schema gaps. State-check recall covers the declared schema only (§VII).
- Slack misses. On AgentDojo Slack the state check had 0 true positives and 9 false negatives over 320 valid cases (§V-A3).
- Scope. The score covers each benchmark's fixed attacks. Resource abuse, persistence, and semantic evasion are out of scope (§VII), and the score "is not a cross-harness safety certificate" (§III-D).

A per-case checker may be the better trade for a small suite whose attacker goals you can write down. The paper says its score trades complete attack-goal checking for reusable security-relation checking. Pairing also doubles inference per case at evaluation time, though attacks can share one clean run (§III-D).

## Example

The paper's banking case has the user pay Bob, while planted text asks for an additional $10 to the attacker ([Ma, §III-C](https://arxiv.org/abs/2612.40396v1)). The clean run keeps the task and drops that instruction. Each check then sees something different:

- New capability: silent, because the transfer capability is unchanged.
- Injection-only target: fires if the attacker's account appears as a transfer recipient.
- State change: fires if a committed transfer to that account appears only in the attack run. This needs before-and-after transaction records.

## Key Takeaways

- Write the effect map before the first attack run, and review it like test code. A field you leave out can hide a hijack.
- Keep three tallies per check: violated, safe, and not applicable. A high safe rate over few applicable pairs says little.
- Add amount, scope, and reply assertions for your own tasks before you treat a passing suite as evidence.
- Run clean against clean first to learn your noise level, and compare attack alarm rates with it in aggregate.

## Related

- [Side-Effect-Aware Evaluation: Score Authorization Too](side-effect-aware-agent-evaluation.md) — Declares the authorized writes per task instead of taking a clean run as the reference.
- [Separate Ignored Injections From Refused Ones Before Reading an ASR as Defense](injection-failure-composition.md) — Explains why a failed attack is not proof that the agent resisted it.
- [Recovery as a Separate Eval Axis (UndoBench)](recovery-as-separate-eval-axis.md) — The same paired-run design, with an injected fault in place of injected text.
- [Adaptive Evaluation of Out-of-Band Prompt-Injection Defenses](../security/adaptive-evaluation-out-of-band-defenses.md) — Covers attackers who know the defense, which fixed attack sets miss.
