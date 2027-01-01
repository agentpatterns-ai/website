---
title: "Accept Rules for Autonomous Experiment Loops"
description: "An accept rule that keeps a change when one run beats the incumbent's mean accepted 45.8% of identical candidates in one measured pipeline. Measure re-run spread on the loop's hardware, then gate on replicates."
tags:
  - testing-verification
  - workflows
  - tool-agnostic
  - arxiv
aliases:
  - single-run accept rule
  - replicate-gated acceptance
last_reviewed: 2026-12-25
maturity: emerging
---

# Accept Rules for Autonomous Experiment Loops

> An accept rule that keeps a change when one run beats the incumbent's mean accepted 45.8% of identical candidates in one measured pipeline.

Canonical web edition: https://agentpatterns.ai/verification/accept-rules-for-autonomous-experiment-loops/ · CC BY 4.0

An autonomous experiment loop proposes a change, runs it, and keeps the change if the number beats the incumbent. Jalaian and Dasari replayed that comparison over 480 re-executions of one LLM distillation-and-quantization pipeline ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1)). Measure the spread between re-runs of the same code before you trust a keep-or-discard step, then gate on replicates with a test that matches how the loop stops. The paper's own measurements below come from that one pipeline and carry its conditions. A follow-up by the same authors ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1)) adds a survey of loops and runs across GPUs. Below, "the paper" is the first and "the follow-up" the second.

## What the single-run rule does

Karpathy's autoresearch keeps the git commit when val_bpb improved. Its step 9 reads: "If val_bpb is equal or worse, you git reset back to where you started" ([program.md at commit 228791f](https://github.com/karpathy/autoresearch/blob/228791f/program.md)). The file gives an example use case: "approx 12/hour, for a total of about 100 over the duration of the average human sleep", at about 5 minutes per experiment. On that estimate the rule decides about 100 times a night.

The paper ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), §1) reports that "The words seed, variance, noise and significance appear nowhere in either document" it quotes. It calls single-run acceptance "a defensible default if and only if the effects being hunted are large relative to the noise of re-execution". The authors "did not measure" autoresearch's own spread (§8).

The follow-up did measure it ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1), Appendix C). It ran the unchanged code 30 times in sequence on one NVIDIA A40, changing only the PyTorch memory allocator. The SD was 0.00016 bits per byte. A keep-if-lower rule accepted a change that changed nothing in 50% of comparisons. The 0.001 gain that the loop's instructions use as an example is 6 SDs of that spread. On one card with steady throughput, one run separates gains of that size. On the H100 that the loop targets, the SD was 0.0001 to 0.0003 while throughput held.

The follow-up also read 26 systems, 18 of them deployed loops ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1), §4). Of those 18, 16 keep a change after a single run, and none computes a variance estimate in the accept path. Three state a noise-aware rule and do not enforce it in code. The sample is not exhaustive. The survey did not measure how often an agent follows a rule that only a prompt states.

## Measure the re-run spread first

The paper ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), §1) defines ρ as the typical true effect of a change divided by the standard deviation (SD) of re-executing the same code. "When ρ ≫ 1 the cheap rule is fine and statistics are a tax." When ρ ≲ 1, "a single run cannot separate an improvement from luck". Re-execute one fixed configuration before the loop searches (§7). The paper used 30 re-executions in each of 16 conditions (8 tasks, 2 optimizers). The follow-up asks for at least ten re-runs on the hardware the loop will use ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1), abstract and §7). In 6 of its 16 conditions, the SD of the first five runs fell outside the 95% interval of the 30-run estimate (§3).

Score the artifact the loop compares, after every post-processing step (§7). The paper's pipeline distilled a Llama 3.3-70B teacher into a Llama 3.2-3B student with LoRA, then quantized it to 4 bits with GPTQ. It scored the result on each task's benchmark with lm-eval on vLLM. One frozen synthetic training dataset was shared by all 480 runs. The two stages differ:

| Metric scored | Replicate SD range (accuracy points) | Median |
|---|---|---|
| Before quantization | 0.09 to 0.32 | 0.12 |
| After 4-bit GPTQ (the reported metric) | 0.21 to 0.89 | 0.55 |

After quantization the SD is 1.5 to 9.7 times larger (median 3.8 times) in every one of the 16 conditions. A fixed 0.5-point improvement is smaller than the replicate SD in 9 of 16 conditions after quantization and in none before (§4). A budget sized from the trained model instead of the scored artifact "under-spends by roughly the square of that factor".

The quantizer adds the extra noise. For the first three replicates of each condition, quantizing the trained model three more times gave a pooled within-model variance 1.13 times the across-replicate variance (F interval 0.87 to 1.48). The pipeline's llmcompressor 0.7.1 call redraws the GPTQ calibration order on every call by default. Turning that shuffle off made each model's weights reproducible. On four conditions it "does not detectably change the variance a loop compares" (§4). A sampler or an LLM judge between the edit and the score sits in the same position. That is this page's inference, and the paper did not test it.

## The score also moves with the GPU

The follow-up re-scored fixed weights in one container image on 7 NVIDIA GPU models ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1), §6). The 3,627 evaluations covered 3 small models and 3 benchmarks, with no training or quantization between repeats. Only Llama-3.2-1B ran on all 7 cards.

- In 13 of 39 model, task and GPU combinations, every repeat gave the same count of correct answers. The others drifted over a band of at most 30 questions.
- Two cards with no variation of their own disagreed. On Gemma-2-2B HellaSwag (10,042 questions), a B200 scored 7,271 correct in all 93 repeats. An RTX PRO 6000 scored 7,291 in all 101. That gap of 20 questions (0.199 accuracy points) was the widest of six such cross-architecture pairs, counted in questions.
- Batched evaluation was necessary for the drift in the arms tested. Running one sequence at a time made four drifting arms (two models on two cards) bit-exact, at 1.9 to 3.1 times the wall-clock time. A bit-exact score can still differ from the batched one.

On the autoresearch loop, the card and its load matter more than the run-to-run spread (Appendix C). Its five-minute budget lets a faster card train more steps. One A40 landed 0.0020 bits per byte below another on unchanged code. One H100 card landed 0.0037 bits per byte apart between runs that shared its node and runs that had the node to itself. Both gaps exceed the 0.001 example gain.

The follow-up asks you to state the hardware and report correct-answer counts (§7). This page infers one more step: score the incumbent and the candidate on the same physical card under the same load. Matching the GPU model is not enough, because two A40s differed by 0.0020 on unchanged code.

## Pick the gate by how the loop stops

The paper ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), §5) replayed accept rules over its real pre-quantization runs. The incumbent was 5 runs, the candidate up to 8, α = 0.05, with 60,000 replays per cell and effects in units of each pool's own σ. Rules that use a σ were given the true one, and Welch estimates its own. An e-process is a sequential test built to stay valid at every stopping time.

| Accept rule | False accepts on identical code | Candidate runs used on identical code | Power at 0.5σ | Power at 1σ |
|---|---|---|---|---|
| Best-of-one (one run against the incumbent mean) | 0.458 | 1.0 | 0.672 | 0.833 |
| Fixed-sample Welch test, 5 runs | 0.046 | 5.0 | 0.180 | 0.422 |
| Welch test with peeking after every run | 0.114 | 3.2 | 0.319 | 0.594 |
| e-process, plug-in incumbent mean | 0.038 | 7.9 | 0.181 | 0.487 |
| e-process, information clock | 0.002 | 8.0 | 0.019 | 0.108 |

On the post-quantization pools the rates moved by at most a few points: best-of-one 48.7%, Welch 4.5%, peeking 11.4%, information-clock e-process 0.2%.

- Best-of-one's power is not a benefit: "a rule that accepts nearly half of everything will of course accept most true effects."
- Peeking runs a one-sided Welch test after every run from the second, accepting at p < α and giving up at p > 0.40. It "inflates the false-accept rate to 11.4%, more than double its nominal 5%".
- The plug-in e-process looks valid at 8 runs (3.8%) and drifts to 14.9% at 32 and 28.0% at 128. The information-clock version stays at 0.2%, 0.3% and 0.4% at those horizons.

The paper's rule: "If the loop can fix its horizon, use a fixed-sample test ... Never peek at a fixed-sample test. If the stopping time cannot be fixed, use an e-process on the information clock, not the plug-in one, and expect it to confirm only large effects."

A gate that divides by σ needs a measured σ. For the information-clock e-process on this pipeline, 9 calibration runs (8 on the post-quantization metric) was the smallest budget tested without detectable inflation, "with no margin to spare". That figure belongs to this gate and this pipeline. On the pre-quantization pools, three calibration runs inflated the false-accept rate in 11 of 16 conditions, and reusing the incumbent's own five runs inflated it in 5, worst 9.2% (§5.1). On a discrete metric, 13% of five-run draws on OBQA/adam returned σ̂ = 0, and a gate that divides by it accepts almost anything.

The follow-up tested 3, 5, 10 and 20 calibration runs, and 10 was the first with no inflated condition for the information-clock gate ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1), §5.1). The plug-in e-process still inflated 10 of 16 conditions at 20 runs. Its advice is to use a test that estimates the noise from its own runs, such as Welch or a permutation test (§7). If you must supply σ, the threshold has to pay for the error in σ. Keep the ten re-runs to see the spread and size the experiment.

## Check the proxy and the statistic

The search in the paper ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), §4.1) minimized validation loss, and the pipeline reported benchmark accuracy. Per task the correlation between validation loss and pre-quantization accuracy ran from −0.64 (MMLU) to +0.62 (HS). A working proxy gives a negative r. After Holm correction the paper finds it "significantly the wrong way on 2 tasks and the right way on 1". "A proxy whose sign depends on the task cannot carry an accept decision."

The statistic matters too. If a loop accepts on maxima, "its log must report maxima for the incumbent too" (§7). The table under Example shows the failure in the authors' own earlier preprint, which they disclose.

## Why it works

Two runs of identical code differ by a random amount. A keep-if-better rule keeps the candidate whenever that amount is positive, which symmetry puts near half of neutral candidates, and the replay measured 45.8%. The loop commits the kept change and proposes the next one on top of it. When ρ is near or below 1, the incumbent drifts upward on noise while the log shows a rising curve ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), §1, §5).

A fixed-sample test fixes the number of looks. Peeking adds looks, and each is another chance to cross the threshold on noise alone. The plug-in e-process fails for a different reason. The error in the incumbent's mean is shared by every term, so the variance of its running sum grows as t + t²/m rather than t (§5).

Earlier work makes the same general point. Agarwal et al. note that most published deep RL results use point estimates, "ignoring the statistical uncertainty implied by the use of a finite number of training runs" ([arXiv:2108.13264v4](https://arxiv.org/abs/2108.13264v4), abstract). The paper adds that this literature "addresses a human author", while a loop "needs a decision rule with a stated error guarantee" (§2).

## When this backfires

- The effect is large. When ρ ≫ 1 the paper calls the cheap rule fine, so measure the floor to learn which case you are in.
- Runs are expensive. A five-run Welch gate spends five runs per candidate where one run was spent, and accepts 18.0% of candidates with a true 0.5σ effect ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), Table 2). At fixed compute you test fewer candidates.
- Confirming only the final winner is a cheaper design that the paper does not evaluate. It warns that an agent conditioning each proposal on the accepted history "faces a compounding error problem that per-decision control does not solve" (§8).
- The loop's own log overstates the gain. The follow-up replayed 100 decisions with no real improvement, and five-run Welch still accepted at least once in 0.53 of loops ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1), §5). Report gain only from runs taken after the loop stops (§7).
- The metric is discrete, so σ̂ can collapse to zero.
- You replicate the wrong stage. Replicates of this pipeline's training step alone would measure an SD 1.5 to 9.7 times smaller than the reported metric's (median 3.8 times).
- The evidence comes from one pair of authors, and both papers report the same 480-run spread figures. The accept-rule replays use one pipeline, one 3B student, one quantizer, one frozen dataset, 8 benchmarks and one GPU type for evaluation (B200). The first paper says "the numbers in Figure 1 should not be transplanted" (§8).
- The follow-up widens two of those limits in part ([arXiv:2612.36359v1](https://arxiv.org/abs/2612.36359v1)). The pipeline rerun with a Gemma-2 2B student and a different evaluation backend had a median SD of 0.22 points before quantization against 0.12 for Llama, and 0.52 against 0.55 after (Appendix B). The 7-GPU runs score fixed weights, so they do not re-measure the pipeline's spread on each card.

## Example

Table 3 of the paper recomputes the headline claim of the authors' earlier preprint from that manuscript's own published figures ([arXiv:2612.15967v1](https://arxiv.org/abs/2612.15967v1), §6). Baseline is a single run. Each pipeline column comes from the better of the manuscript's two arms, over the same five replicates. The claim compares the maximum of five search replicates with one baseline run.

| Task | Mean minus baseline | Maximum minus baseline |
|---|---|---|
| ARC-e | +0.72 | +1.39 |
| CQA | +0.00 | +0.49 |
| HS | −0.27 | +0.31 |
| MMLU | −7.28 | +0.99 |
| OBQA | +1.16 | +2.40 |
| PIQA | +0.18 | +0.82 |
| SIQA | −0.13 | +0.46 |
| WG | −0.01 | +0.87 |

The claim holds on 8 of 8 tasks on maxima (+0.97 points on average) and on 3 of 8 on means (−0.70). The gap between the two is 0.73 points over the 7 tasks other than MMLU.

## Key Takeaways

- Before the loop searches, re-execute one fixed configuration at least ten times on the hardware it will use. Score the artifact the loop reports, not the model it trains.
- Two GPUs can each repeat exactly and still score the same weights differently. This page infers that candidate and incumbent belong on the same physical card under the same load.
- Choose the gate from the stopping rule: a fixed-sample test for a fixed horizon, an information-clock e-process otherwise, and never a peeked fixed-sample test.
- At a fixed horizon, use a test that estimates its own noise, such as Welch. Do not copy the 9-run calibration figure or the 0.55-point median SD, which belong to one pipeline.
- Correlate any proxy the loop optimizes with the reported metric before it carries an accept decision.
- Log the same statistic for the incumbent that the loop accepted on.

## Related

- [Autonomous Research Loops: Loops That Know When to Stop](../training/foundations/autonomous-research-loops.md) — the keep-or-discard loop this page gates, with its termination and grounding design.
- [Loop Strategy Spectrum: Accumulated vs Fresh Context](../loop-engineering/loop-strategy-spectrum.md) — where autoresearch sits among loop strategies.
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — sizing run counts when you rank agents, rather than gate each candidate.
- [Seed-Variance Reporting and Measurable-Range Eval Design](seed-variance-reporting.md) — reporting the spread once you have measured it.
- [Audit the Noise Floor Before Trusting a Benchmark Gap](benchmark-noise-floor-audit.md) — measuring more than one noise floor under a benchmark score.
