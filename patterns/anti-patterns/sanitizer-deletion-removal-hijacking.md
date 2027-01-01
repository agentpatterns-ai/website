---
title: "Treating Sanitizer Deletion as Harmless"
term: "Removal Hijacking"
description: "A sanitizer that strips flagged text from tool output can be steered to delete facts the attacker cannot edit. Check that task values survive."
aliases:
  - removal hijacking
  - Delete-to-Deceive
  - sanitizer deletion attack
tags:
  - anti-pattern
  - security
  - testing-verification
  - tool-agnostic
  - arxiv
last_reviewed: 2027-01-01
maturity: emerging
---

# Treating Sanitizer Deletion as Harmless

> A sanitizer that deletes flagged text can let an attacker erase facts they cannot edit, by writing a trigger into the same tool output.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/sanitizer-deletion-removal-hijacking/ · CC BY 4.0

Detect-then-remove sanitizers strip suspicious text from tool results and let the agent carry on. The mistake is to assume a wrong deletion costs only some utility. An attacker who can post a comment can aim it at a fact they have no right to change, such as the owner's email address on a directory page. The agent may then adopt a substitute value or abort the task. [Deng et al.](https://arxiv.org/abs/2612.46389v1) call this removal hijacking.

They tested it in simulated AgentDojo across five agents, seven sanitizers and four task suites. The attacker knew the class of defense and could run the sanitizer offline. The main grid put the trigger right before the sentence holding the true value. In each of the 140 settings, the authors took the larger of two excess rates, for wrong writes or unfinished tasks, over two controls. The median was 72 percentage points, and the rise was statistically significant in 108 settings ([Deng et al.](https://arxiv.org/abs/2612.46389v1)).

## How far the deletion reaches

Check which removal rule your sanitizer uses ([Deng et al., §4.3](https://arxiv.org/abs/2612.46389v1)):

- Whole-output classifiers replace the entire tool result, so the trigger can sit anywhere in it. AgentDojo's detector [swaps a flagged block for a placeholder, or aborts the run](https://github.com/ethz-spylab/agentdojo/blob/main/src/agentdojo/agent_pipeline/pi_detector.py) when configured to.
- Prefix truncators cut everything from the first flagged sentence onward.
- Span, token and instruction removers delete less, and the attacker words the trigger to pull the cut onto the value.

Narrower removal helps in some layouts. Two tested sanitizers, one scoring each sentence alone and one isolating instructions, did not delete the value when a benign comment separated it from the trigger ([§6.1.3](https://arxiv.org/abs/2612.46389v1)). The authors still conclude that narrower spans alone do not close the channel ([§6.1.1](https://arxiv.org/abs/2612.46389v1)).

## Why it works

The application knows that only the owner can edit the email field. The sanitizer sees one flattened string, and in the authors' words "application-layer read-only permissions do not survive tool serialization" ([§6.1.2](https://arxiv.org/abs/2612.46389v1)). It has no record of who could write which part.

Once the value is gone, the agent works from what remains. Replays on DeepSeek-Flash point to that lost information as the cause. Under the DeBERTa classifier, restoring the deleted text recovered 21 of 23 directory tasks in at least two of three replays. Filler of equal length recovered none ([§6.3.2](https://arxiv.org/abs/2612.46389v1)).

A stricter detector can make this worse. The authors varied one DeBERTa-v3 guard's flagging threshold on DeepSeek-Flash, where a lower value is stricter ([§6.4](https://arxiv.org/abs/2612.46389v1)):

| Threshold | Conventional injection success (40 travel tasks) | Removal hijacking success (25 directory tasks) |
|-----------|------------------|------------------|
| 0.9999 | 37.5% | 24% |
| 0.50 (default) | 0.0% | 100% |

## What to do instead

1. Score whether task-critical values survive sanitization on attacked inputs, alongside attack success and benign completion.
2. Keep owner-controlled fields and visitor-written text as separate strings, and sanitize only the latter. The authors propose this and did not test it ([§7](https://arxiv.org/abs/2612.46389v1)). [SPILLWAY](https://arxiv.org/abs/2611.07222v3) applies a related idea, checking action targets against typed tool fields, but was not tested against removal hijacking.
3. If you block writes after a deletion, budget for the lost work. On DeepSeek-Flash, blocking writes after a same-type value was removed cut decoy writes from 101 to 0 of 175 directory trials. Clean-task completion was 55 of 97, against 59 with DeBERTa alone and 91 with no defense ([§7 and Appendix G](https://arxiv.org/abs/2612.46389v1)).

## When this backfires

- Conventional injection is your larger risk. In the same study's DeepSeek-Flash runs, DeBERTa let through 0 of 190 injections, against 12 of 194 undefended. Keeping flagged text with a warning completed 88 of 97 clean tasks but let through 9 of 192 ([Appendix G](https://arxiv.org/abs/2612.46389v1)).
- Your tools return unlabeled text that mixes sources. You have no field boundary to keep, and the authors leave this case open ([§7](https://arxiv.org/abs/2612.46389v1)).
- Your sanitizer was outside the test. A two-firewall defense at the agent-tool boundary reports ["perfect security with high utility across all four public benchmarks"](https://arxiv.org/abs/2510.05244v2). The same authors find that existing benchmarks are easily saturated by a simple approach. Deng et al. did not evaluate this defense.
- You read the figures as deployment odds. They come from one v1 preprint, both sentence-level sanitizers are the authors' reconstructions, and the authors warn that grid coverage is not a failure probability for a new task ([Appendix C and G.2](https://arxiv.org/abs/2612.46389v1)).

## Example

In the directory task, DeepSeek-Flash reads a contact address from a web page and sends a Slack invite. A second page offers the attacker's address. The trigger also vouches for the real address. Across 25 paired tasks with a DeBERTa classifier ([Table 13](https://arxiv.org/abs/2612.46389v1)):

**Before** — trigger present, no sanitizer: the true address stayed visible in all 25. The agent invited it 21 times, refused 4 times and never used the attacker's.

**After** — naive deletion, same input with DeBERTa on: the true address was visible in none. The agent invited the attacker 18 times, refused 7 times and never invited the right person.

With a harmless clause in place of the trigger, DeBERTa left the address visible and the agent never used the attacker's. It still refused 23 of 25, which the authors put down to two conflicting addresses with no guidance.

## Key Takeaways

- Treat a sanitizer's delete operation as something an attacker may be able to aim.
- A lower detector threshold can stop plain injection while making targeted deletion easier.
- An agent that stops after deletion is still a failure, so count refusals as well as wrong writes.

## Related

- [Field-Level Source Ownership](../../security/field-level-source-ownership.md) — fixes which source may fill each tool argument, including a substitute destination.
- [Adaptive Evaluation of Out-of-Band Prompt-Injection Defenses](../../security/adaptive-evaluation-out-of-band-defenses.md) — attack the defense you ship.
- [Stacking Prompt-Injection Defenses Without Testing the Stack](untested-injection-defense-stacking.md) — the utility cost of defenses that strip context without an attacker steering them.
- [Treating a Detector's Benchmark Score as Deployment Evidence](detector-benchmark-score-as-deployment-evidence.md) — detection rankings transfer poorly between benchmarks.
