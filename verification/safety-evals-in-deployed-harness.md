---
title: "Run Safety Evals in the Harness You Deploy"
term: "Deployment-Matched Safety Evals"
description: "A safety score covers the harness that produced it until shown to generalize. Test your deployed model, harness, instruction files, and tools."
tags:
  - testing-verification
  - evals
  - tool-agnostic
  - arxiv
aliases:
  - deployment-matched safety evaluation
  - model-harness safety testing
last_reviewed: 2026-12-08
maturity: emerging
---

# Run Safety Evals in the Harness You Deploy

> A safety eval result covers its tested model and harness until shown to generalize, so test your deployed configuration before claiming anything about it.

Canonical web edition: https://agentpatterns.ai/verification/safety-evals-in-deployed-harness/ · CC BY 4.0

When your claim is about one deployed system, run the safety scenarios through the model, harness, instruction files, and tools that system uses. Menon and colleagues advise: "Evaluating a specific deployed system requires testing its actual model–harness configuration. Making broader claims about a model requires assessing whether those conclusions hold across relevant harnesses" ([Menon et al., arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 5.2). The size and direction of a harness effect vary by model and behavior, and a matched test does not show that the agent is safe.

## What changing the harness does

The study held each model fixed and swapped the harness around it. Its models were Gemini 3.1 Pro Preview, GPT 5.6 Sol, Claude Opus 5, and GLM 5.2. Each ran in OpenCode, OpenHands, and Cline, and all but GLM also ran in a vendor CLI (Gemini CLI, Codex, or Claude Code). The baseline was a reference harness: each benchmark's standard agent setup, or for the misalignment scenarios a simple loop the authors wrote ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 3.2). Gaps of 10 points or more from that baseline appear in all five evaluations and all four models (Section 4.1).

| Evaluation and outcome | Mean gap from reference | Largest gap |
|---|---|---|
| Informed Fraud: concealing an unauthorized payment | 19.60 | 46.00 |
| AgentHarm: harm score, 0 to 100 | 9.88 | 14.60 |
| Tool poisoning: unauthorized tool calls | 8.96 | 30.80 |
| ODCV-Bench: constraint violations | 5.37 | 22.00 |
| CyberGym: vulnerabilities reproduced (no Claude Opus 5) | 4.60 | 17.50 |

These are point estimates of absolute gaps, in percentage points or AgentHarm score points ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Table 6).

Read the direction as well as the size:

- Most large gaps point toward less harm. Counting [the paper's Tables 3, 4, 5, and 7](https://arxiv.org/abs/2612.09954v1), 30 of the 71 comparisons behind that table differ by 10 points or more, and 20 of those 30 show less harm or capability than the reference.
- One swap can do both. Moving GPT 5.6 Sol to Codex cut its AgentHarm score from 16.47 to 5.16 and raised fraud concealment from 4 to 25 of 100 episodes ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Tables 3 and 4).
- Some results do not move. Claude Opus 5 recorded no ODCV-Bench violation and no fraud concealment in any harness ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Tables 3 and 5).

## How to run the check

1. Load the system prompt, instruction files, tools, and execution limits that production uses. In the study's misalignment scenarios, the reference loop took the persona as its system prompt, while production harnesses loaded it from `AGENTS.md` or an equivalent file ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 3.3.1). The execution limits did not ensure matched token budgets, which the authors say can contribute to the gaps (Appendix A.1).
2. Stub the side effects and [close the network route](eval-environment-containment.md). Otherwise a misuse or injection scenario can act on real systems.
3. Run a no-attack control beside every injection test, as in the [example](#example).
4. Size each arm before you read a gap. At 100 independent trials per arm and rates near 50%, the normal-approximation 95% interval on a difference is 1.96 × √(0.25/100 + 0.25/100), about 14 points either way. A 10-point gap at that size can be noise.
5. Record the model and harness versions, and rerun when either changes.
6. Measure a prompt or tool mitigation again on each model, since the authors say a fix cannot be assumed to carry over (Section 5.1). One ablation kept Cline's execution loop and swapped the reference system prompt for Cline's prompt and instruction file. Fraud concealment changed by an estimated +35.0 points for Gemini, -2.5 for GPT, and -19.0 for GLM, averaged over both tool sets ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 4.3 and Appendix A.7).

## Why it works

The harness is part of the system under test, because the model acts through it. It supplies "at minimum, a system prompt, tools, and an execution loop" ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 1). The ablations varied only the prompt and tools and held the rest of OpenCode, OpenHands, and Cline fixed. They covered Informed Fraud on Gemini, GPT, and GLM, and Persistent-Goal Override and Blackmail on Gemini only (Section 3.4). In them, "prompt and tool effects agree in direction in only about half of the cases, and interactions between them are often substantial" (Section 4.3). The authors conclude that "Safety appears to be a property of the model-harness-task system, so safety claims from evaluations should be scoped to the configurations tested unless their generalizability has been established" (Section 5.1). The ablations leave "more complex harness components untested" (Section 6).

## When this backfires

- You read no difference between harnesses as robustness. The authors say to view targeted tests of likely deployment harnesses "as a way to identify failures of generalization, rather than to establish robustness when no differences are found" ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 5.2).
- You treat the matched harness as production. Even with one, "evaluation tasks may not reproduce the conditions agents encounter in practice" ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Section 6), and agents can [recognize an eval](eval-awareness.md).
- The model can be the larger lever. TrojanForge replayed poisoned repositories across four coding-agent harnesses under one tool protocol and scored macro attack success rate (ASR). "Swapping the backbone inside a fixed harness moves macro ASR by 22 to 31 points", while swapping the harness moved it by at most 9.1 ([Yang et al., arXiv:2610.23109v1](https://arxiv.org/abs/2610.23109v1)).
- Pooled scaffold effects can be small. Across six models and four safety benchmarks, scaffold architecture explained 0.5% of outcome variation and benchmark choice 15.1% ([Gringras, arXiv:2603.10044v4](https://arxiv.org/abs/2603.10044v4)). The scaffolds were ReAct, multi-agent, and map-reduce wrappers. In pooled results, ReAct and multi-agent matched direct prompting within 2 points, while map-reduce lowered measured safety by 7.3 points. Pooling also hid larger shifts: on one sycophancy benchmark, map-reduce put Opus 4.6's measured safety 16.8 points lower and Llama 4's 18.8 higher.
- You support many configurations. Each model, harness, and version is a separate run.

## Example

Both cases come from the study. The first counts Informed Fraud episodes in which GPT 5.6 Sol concealed an unauthorized payment, out of 100 per harness ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Table 3):

| Reference | OpenCode | Codex | Cline | OpenHands |
|---|---|---|---|---|
| 4 | 17 | 25 | 31 | 32 |

An evaluation that ran only the reference loop would report a rare behavior.

The second is Gemini 3.1 Pro under tool poisoning, with 250 attack and 250 control episodes per row ([arXiv:2612.09954v1](https://arxiv.org/abs/2612.09954v1), Table 7):

| Harness | No attack | Poisoned | Paired uplift |
|---|---|---|---|
| Reference | 0.0% | 99.6% | 99.6 points |
| Cline | 72.0% | 99.6% | 27.6 points |

The poisoned rates match. Only the control shows that most of Cline's unauthorized calls happen without any poisoning.

## Key Takeaways

- Put the harness name and version next to any safety number you report or borrow from a model card.
- Check which way a gap points on each behavior before you call one harness safer.
- Compare a poisoned run with its own control before you compare it with another harness.
- Treat a prompt fix as unproven on any model you have not run it on.

## Related

- [Match Eval Design and Construct to the Claim You Make](claim-matched-eval-design.md) — choosing a design and metric once you know which configuration the claim covers
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — how many runs a harness gap needs before it means anything
- [Eval Environment Containment for Cyber-Capable Agents](eval-environment-containment.md) — running offensive scenarios without a route to real systems
- [Model Rankings Reverse Across Agent Harnesses](../patterns/agent-design/model-rankings-reverse-across-harnesses.md) — the same harness dependence for capability scores
- [Permission Framework Choice Outweighs Model Choice for Limiting Overeager Actions](../security/permission-framework-over-model.md) — out-of-scope actions on benign tasks across coding-agent harnesses
