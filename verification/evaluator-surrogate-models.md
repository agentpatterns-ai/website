---
title: "Surrogate Models Over Eval Scores: Reading What Drives an Evaluator"
term: "Evaluator Surrogate Models"
description: "Train a classic ML model to copy an evaluator's pass or fail from trace features, check it on unseen conversations, then test each finding before you act."
tags:
  - testing-verification
  - evals
  - observability
  - tool-agnostic
aliases:
  - "evaluator surrogate"
  - "surrogate model over eval scores"
last_reviewed: 2026-12-24
maturity: emerging
---

# Surrogate Models Over Eval Scores: Reading What Drives an Evaluator

> A surrogate model trained on eval scores suggests what drives an evaluator, provided it ranks unseen failures better than random and you test each finding.

Canonical web edition: https://agentpatterns.ai/verification/evaluator-surrogate-models/ · CC BY 4.0

A surrogate is a standard ML model, such as a gradient-boosted tree, that predicts one evaluator's pass or fail from the trace. "It learns to copy the evaluator, not to judge whether an answer is good, so anything the evaluator gets wrong, the surrogate learns too" ([LangChain, 2026](https://www.langchain.com/blog/machine-learning-eval-scores)). Use it to form hypotheses about the agent and the evaluator, then test them.

## When to use it

Check these conditions first:

- You have scored at least a few hundred traces. A [vendor quickstart](https://github.com/langchain-samples/evaluator-surrogates-quickstart) says to treat numbers below that as a first look.
- The scored traces are preferably a random sample of production. Scores on a curated offline dataset work too, but random production traces work better, because they match the traffic and show how often each failure happens ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)).
- The surrogate predicts its evaluator on conversations held out from training. A weak model can rank an important feature as unimportant ([scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html)).
- You have already compared plain pass rates for errored traces and empty answers. The [quickstart](https://github.com/langchain-samples/evaluator-surrogates-quickstart) reports each evaluator's pass rate on both.

## Build the surrogate

Turn each trace into one row of numbers: tool calls, documents retrieved, conversation turns, errors, token usage, run time, and question and answer length. None needs an LLM call. For evaluators that judge meaning, such as relevance, add an embedding of the question and answer ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)).

The labels are scores you already have, from an online evaluator, a decision model, or a human annotation queue ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)). Train one model per evaluator.

Then test it on whole conversations it never saw. A working surrogate puts more of the evaluator's failures at the top of its ranking than random picking would ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)). The quickstart reports how many more failures you find by reviewing in that order than at random, beside the maximum possible. When a third of traces fail, even a perfect ranking finds failures only about three times as fast as random review ([quickstart](https://github.com/langchain-samples/evaluator-surrogates-quickstart)).

## Read it three ways

The LangChain post reads each surrogate through three views ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)):

| View | What it shows |
|------|---------------|
| [Permutation importance](https://scikit-learn.org/stable/modules/permutation_importance.html) heatmap | How much the surrogate's failure ranking drops when one feature is shuffled, compared across evaluators |
| Accumulated local effects (ALE) curve | How the predicted pass chance moves as one feature rises, and where it levels off |
| [SHAP](https://shap.readthedocs.io/en/latest/) plot | Which features pushed each trace toward a pass or a fail |

ALE is the safer curve when features are strongly correlated. Partial dependence plots then have to extrapolate, and ALE plots do not ([Apley and Zhu](https://arxiv.org/abs/1612.08468v2)).

## Why it works

The surrogate is fitted to the evaluator's recorded verdicts. A pattern that predicts held-out verdicts from trace features is therefore a pattern in what the evaluator does. The agent, the evaluator, or both may cause it ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)). An importance score says how much this model relies on a feature, not what the feature is worth by itself ([scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html)). Trust a reading about the evaluator only as far as the surrogate predicts it well.

## When this backfires

- The surrogate predicts its evaluator poorly. The evaluator may judge something the features miss, such as factual accuracy, or may score similar traces inconsistently ([quickstart](https://github.com/langchain-samples/evaluator-surrogates-quickstart)).
- Features are correlated. Shuffle one and the model still reads it through the other, so both look less important than they may be ([scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html)).
- You read a plot as cause. SHAP shows the correlations a model picked up, and that does not make them causal ([SHAP docs](https://shap.readthedocs.io/en/latest/example_notebooks/overviews/Be%20careful%20when%20interpreting%20predictive%20models%20in%20search%20of%20causal%20insights.html)).
- You tune the agent to the finding. On Chat LangChain, links may help, or the evaluator may only reward them ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)). Run the agent with and without the change.
- Traffic is low enough to read every failure. Read them instead of building the model.

A surrogate cannot tell you how often the evaluator is wrong, because it only copies it. To measure that, [compare the judge with human labels](meta-evaluate-llm-judge-rubric-verification.md).

## Example

LangChain trained a surrogate for each evaluator on Chat LangChain, its documentation assistant, using traffic from 10 September to 10 October 2026 ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)). The post's text gives no surrogate fidelity figures, so read these findings as leads:

- On answer length, completeness leveled off at about 400 characters, and conciseness fell after about 700.
- Beyond about six assistant messages, the chance of a complete answer dropped from about half to under a third. Hard questions may cause both long loops and incomplete answers.
- Conciseness passed almost every trace that ended in an error with no answer, while completeness failed nearly all of them, probably because an empty answer counts as concise. That points at the evaluator.
- Task completion failed nearly three in four requests answered without a search, against about a third of searched ones. Most of those requests were greetings, test messages, and off-topic requests, so the open question is how to score them.

Each finding is an association. Add the traces behind it to your golden dataset (the fixed examples every agent version is tested on) as regression tests. Change one thing at a time, and run the dataset before you ship ([LangChain](https://www.langchain.com/blog/machine-learning-eval-scores)).

## Key Takeaways

- Decide for every finding whether it is about the agent, the evaluator, or both, before you edit either.
- Do not report a surrogate's plots without its held-out ranking score beside them.
- Fix defects that a plain pass-rate split shows, such as errored traces passing an evaluator, without waiting for a model.

## Related

- [Meta-Evaluate the LLM Judge Before Trusting Rubric Verdicts](meta-evaluate-llm-judge-rubric-verification.md)
- [Macro Evals for Agentic Systems](macro-evals-agentic-systems.md)
- [Learned Prefix Monitors for Agent Traces](learned-prefix-monitors-agent-traces.md)
- [Corpus-Level Trace Diagnostics for LLM Agents](../observability/corpus-level-trace-diagnostics.md)
- [Traces Need Feedback to Power Learning](../observability/traces-need-feedback-to-power-learning.md)
