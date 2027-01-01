---
title: "Fine-Tuning an Open Model on Your Agent's Production Traces"
description: "Turn an agent's production traces into tasks, train an open model on one split, score it on a held-out one, and check quality and latency online before cutover."
aliases:
  - fine-tuning on agent traces
  - trace-derived fine-tuning
tags:
  - workflows
  - agent-design
  - cost-performance
  - evals
  - tool-agnostic
last_reviewed: 2026-12-03
maturity: emerging
---

# Fine-Tuning an Open Model on Your Agent's Production Traces

> Fine-tuning an open model on production traces suits a narrow, stable task. The traces build the tasks and held-out benchmark; online evals decide the cutover.

Canonical web edition: https://agentpatterns.ai/workflows/fine-tune-open-model-on-agent-traces/ · CC BY 4.0

Fine-tuned small models are "most effective for structured generation tasks with stable schemas and well-defined semantics" ([arXiv 2604.09952v1](https://arxiv.org/abs/2604.09952v1)), and training on traces assumes logged traffic is large enough to build training data ([Predibase](https://github.com/predibase/llm_distillation_playbook)). LangChain fine-tuned GLM 5.3 Flash for its docs agent, Chat LangChain. The fine-tune scored 0.735 on a 128-question held-out benchmark, against 0.679 for the base model and 0.748 for GPT-6.1 Sol, and costs 83% less than GPT-6.1 Sol ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

In that example the traces defined what the agent is asked to do and what it is graded on. The training targets came from a larger teacher's trajectories, the model's own trajectories and scored attempts, and judged pairs of the base model's answers ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)). The post is a vendor case study, and it closes by offering to help readers fine-tune on their own traces.

## The hosted-model cost problem

Frontier models answered LangChain's docs questions well but cost too much per question. Sonnet 5.5 cost $192 per 1,000 questions and Opus 5.5 cost $330, against $20 for Gemini 3.5 Flash Lite, the production model at the time. Base GLM 5.3 Flash cost $9 but scored well behind GPT-6.1 Sol ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)). LangChain wanted to know whether training on the agent's own traffic could close that gap.

## When the task qualifies

A production study of SLMs fine-tuned for natural-language-to-DSL generation found that "fine-tuned SLMs are most effective for structured generation tasks with stable schemas and well-defined semantics, while larger LLMs or RAG-based systems remain preferable for open-ended reasoning or rapidly evolving domains" ([arXiv 2604.09952v1](https://arxiv.org/abs/2604.09952v1)). The Predibase distillation playbook agrees on task shape: "for tasks that are straightforward and narrowly defined, out-of-the-box imitation learning may be entirely adequate for attaining competitive student models" ([Predibase](https://github.com/predibase/llm_distillation_playbook)).

Two more conditions decide whether to start:

- Traffic is large enough to log. Predibase advises synthetic data otherwise: "If logs are limited due to low traffic, PII, or other constraints, synthetic data generation may be a viable option for bootstrapping a dataset for fine-tuning."
- Retrieval keeps holding the facts. In a closed-book QA study, the more facts new to the model it learned in fine-tuning, the more it hallucinated ([arXiv 2405.05904v3](https://arxiv.org/abs/2405.05904v3)). Train the behavior and leave the docs in the index.

## Five workflow stages

```mermaid
flowchart LR
    T[Production traces] --> K[Tasks with verifiers]
    K --> B[Held-out benchmark]
    K --> S[Training split]
    S --> M[Train open model]
    B --> E[Offline evals]
    M --> E
    E --> O[Online evals on split traffic]
    O --> C[Cutover]
    C -->|new traces| T
```

### Stage 1: Turn traces into tasks

LangChain grouped production traces into usage patterns and built tasks from those groups. Each task has an answer key, and automated graders called verifiers score the agent's answer against it. It then split the tasks into a training set and a held-out set of 128, which became the benchmark ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

Scrub personal data from the inputs, not only from the answers. One study examines "the exposure of PII that appears only in model inputs, not in training targets" ([arXiv 2601.17480v1](https://arxiv.org/abs/2601.17480v1)). On one of its datasets, fine-tuning "suppresses the leakage of highly structured priors (such as Post codes)" while it "simultaneously increases the memorization of specific unstructured data (such as Names)". The authors note that names "defy rule-based detection using regular expressions", so a regex pass over traces is not enough.

### Stage 2: Build a benchmark with headroom

- Leave headroom. LangChain chose 78 of the 128 held-out tasks because the base model struggled with them, so the set is harder than production traffic on purpose ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).
- Calibrate it. LangChain checked that the benchmark ranks stronger models above weaker ones and that verifiers give the same score twice on the same run. It kept fixing task and verifier errors until a run turned up none ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).
- Mock the environment to match production, so "a change in score comes from the model rather than from the environment" ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).
- Change the test set rarely, so scores stay comparable across models and iterations ([Predibase](https://github.com/predibase/llm_distillation_playbook)).

LangChain scored each answer 1 if correct and complete, 0 if short, and -0.5 if confidently wrong, averaged over 8 attempts per question ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

### Stage 3: Pick the training signal by what it trains

The three methods LangChain tried "differ in which parts of a trajectory get a training signal, and that decided how much extra research each one taught the model" ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)):

| Method | Training target | Score change | Side effect |
|---|---|---|---|
| SFT from a teacher | Trajectories from the larger GLM 5.3 | +0.052 | 14.5 tool calls per question against 5 for the base model; median offline latency rose from 17 to 75 seconds |
| Self-distillation (SFT) | The base model's own trajectories | +0.014 | Behavior changed much less |
| GRPO | The model's own scored attempts | +0.037 | 42% more tool calls and 40% more turns; hard caps and strong efficiency weights pushed the score below the base model |
| Answer-only DPO | Judged pairs of the base model's answers | +0.056 | 33% more tool calls and 25% more turns; deployed |

DPO drew its candidate answers from the base model because the best of its four attempts at each question scored 0.914, against about 0.7 for one attempt. Some hand annotation and a council of judge models picked the better answer in each pair. About one in five rejected answers was a confident claim that something does not exist, made after a shallow search. LangChain offers a hypothesis for what DPO taught: "Our best explanation is that learning to avoid them taught the model not to stop searching early" ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

Track tool calls and latency next to the score. The teacher SFT run raised the score and still produced a model "too slow for chat" ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

### Stage 4: Run online evals on split traffic

LangChain split Chat LangChain's traffic evenly between the fine-tune, base GLM 5.3 Flash, and Gemini 3.5 Flash Lite, and scored every response with online evals. The fine-tune led on groundedness every day of the test. Users asked a follow-up in 36% of its threads against 41% for Gemini ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

Online evals also caught a latency problem. In the first days, 18.7% of the fine-tune's runs took longer than 30 seconds. After LangChain added an instruction to keep answers concise, that share fell to 5.9% over the next six days, close to base GLM's 5.4% ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).

### Stage 5: Re-check on every retrain

For a fixed level of performance on knowledge, reasoning, math, and software engineering benchmarks, frontier-model prices fell about 5x to 10x per year, while the price of running frontier models rose 3x to 18x per year ([arXiv 2511.23455v2](https://arxiv.org/abs/2511.23455v2)). Re-price the cheapest hosted model that clears your benchmark before each retrain.

## Triggers and constraints

LangChain plans to keep feeding new production traces and online eval results back into the fine-tune's training data. The offline benchmark put the fine-tune in front of a share of users, and online evals on that share built confidence before it became the main model ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)). The workflow is tool-agnostic.

The retrain loop has a limit. Once the fine-tune is the main model, most new traces record its own outputs. Model-collapse research concludes that "to avoid model collapse, access to genuine human-generated content is essential" ([arXiv 2305.17493v3](https://arxiv.org/abs/2305.17493v3)). That result covers repeated generations of training on generated data. The questions in new traces stay human-written but the answers do not, so keep verifiers and judges between the fine-tune's answers and its next training set.

## Why it works

Narrow task distributions are where small-model training transfers. Imitation models "improve on evaluation tasks that are heavily supported in the imitation training data" ([arXiv 2305.15717v1](https://arxiv.org/abs/2305.15717v1)). Production traces record that distribution directly, and LangChain built its tasks from them "so the benchmark covers how people actually use the agent" ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)). Trained behavior also replaces few-shot examples in the prompt. FireAct compared fine-tuned and prompted GPT-3.5 agents on HotpotQA and found "the inference time is reduced by 70% (9.0s to 2.7s per trial)", while noting that these costs vary by conditions ([arXiv 2310.05915v1](https://arxiv.org/abs/2310.05915v1)).

## When this backfires

- The judge does not prefer the fine-tune over its base model. Where answers differed in substance, LangChain's judge picked a GLM model 82% of the time across 119 comparisons, "split evenly between the fine-tune and the base model". Base GLM costs $9 per 1,000 questions and the fine-tune $12, against $20 for Gemini. The fine-tune answers about twice as slowly as Gemini ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).
- The task moves faster than retraining. Fine-tuned models "may quickly become stale or misaligned without retraining" when domains evolve ([arXiv 2604.09952v1](https://arxiv.org/abs/2604.09952v1)).
- Queries leave the trained distribution. Imitation models "do not improve (or even decline in accuracy) on evaluation datasets for which there is little support" ([arXiv 2305.15717v1](https://arxiv.org/abs/2305.15717v1)).
- The benchmark has no headroom, so a training gain cannot show in the score ([LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)).
- Hosted prices fall before the fine-tune pays back its build cost. For a fixed benchmark level, frontier-model prices fell 5x to 10x per year ([arXiv 2511.23455v2](https://arxiv.org/abs/2511.23455v2)).

## Key Takeaways

- Use traces to define tasks and the benchmark; take training targets from a teacher, scored rollouts, or judged answer pairs.
- Compare the fine-tune to its own base model as well as to the hosted model it replaces, on cost and judged quality.
- Weight the held-out set toward tasks the base model struggles with, or a training gain will not register.
- Scrub names from trace inputs with more than regular expressions.
- Watch tool calls and latency per training method; the teacher SFT run raised the score and was too slow for chat.

## Related

- [Closed-Loop Agent Training from Tool Schemas](closed-loop-agent-training.md) — fine-tunes on synthetic trajectories built from tool schemas instead of production traffic
- [Frozen Task Sets for Affordable Agent A/B Testing](frozen-task-set-agent-ab-testing.md) — keeping a benchmark fixed across a tuning series
- [Cost-Driven Model Routing Without Quality Monitoring](../patterns/anti-patterns/cost-routing-without-quality-monitoring.md) — the failure the online-eval stage guards against
- [Continual Learning for AI Agents](../patterns/agent-design/continual-learning-layers.md) — where a fine-tune sits among the model, harness, and context layers
- [Agent-Trace Data Layer](../observability/agent-trace-data-layer.md) — storing the traces this workflow starts from
