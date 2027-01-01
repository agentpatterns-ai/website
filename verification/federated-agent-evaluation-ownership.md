---
title: "Federated Agent Evaluation with a Central Evaluator Contract"
term: "Federated Agent Evaluation"
description: "Each agent team owns its evals as code in its own repository; a central team owns the evaluator contract and harness. One vendor-hosted case study backs it."
tags:
  - evals
  - testing-verification
  - tool-agnostic
  - workflows
aliases:
  - team-owned evals
  - evals as code
  - evaluator contract
last_reviewed: 2026-12-15
maturity: emerging
---

# Federated Agent Evaluation with a Central Evaluator Contract

> Let each agent team own its evals as code, and have a central team own the contract, templates and harness they share.

Canonical web edition: https://agentpatterns.ai/verification/federated-agent-evaluation-ownership/ · CC BY 4.0

Federated agent evaluation splits ownership in two. Each agent team owns its datasets, LLM judges, thresholds and release gate, kept as code in its own repository. A central team owns the evaluator contract, shared templates, calibration standard and the harness that runs them, and it sits in the path of no single agent. Expedia Group describes this split in a case study that LangChain published on December 11, 2026 ([LangChain](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)).

The evidence is one vendor-hosted account. Its authors call all results directional, and it reports no baseline. Try the split only where several agent teams share one evaluation layer and a central team can maintain the contract; [When this backfires](#when-this-backfires) lists the cases where it does not pay.

## The problem it answers

Expedia's first version was a central evaluation service. It fetched datasets, called the agent, ran the evaluators, published results and drew its own dashboards. The authors name two costs. Onboarding a new agent or metric "meant going through that single shared layer, meaning the pace of evaluation was set by that layer instead of the speed of teams building the agents". And "judge prompts that were defined and implemented differently from one repository to the next drifted apart, and dataset management had no shared standard" ([LangChain](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)).

## Who owns what

| Owner | Owns |
|---|---|
| Each agent team | Datasets, LLM judges, thresholds, release gate, and the choice of which evaluators to run |
| Central evaluation team | Evaluator contract, shared templates, calibration standard, harness |

The post says the central team "no longer sits in the path of any single agent". The authors considered one central evaluator set for every agent and "could not align on one, since what counts as a good answer differs from one agent to the next. So each team chooses its own evaluators, and we standardized what could be standardized" ([LangChain](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)).

## Evals as code

"Everything a team needs to run an evaluation lives in its repository as code and configuration, so it is reviewed in pull requests, repeatable, and runnable in CI" ([LangChain](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)). Thresholds sit in the repository's configuration file (see the example below), so a threshold change appears as a diff in a pull request.

## What the contract fixes

The central team fixes the interface and leaves the content to each team. Four rules from the same post do the work ([LangChain](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)).

- Pure function: "A contract binds every evaluator as a pure function written to the openevals standard, which receives the agent's input and output and returns a score with an explanation. It never runs the agent, loads data or calls LangSmith, so the same function runs anywhere."
- Evaluator card: "Every evaluator, code or judge, carries an evaluator card (a description of what it measures and what inputs it needs, its known limitations, and its calibration status)."
- One feedback key: offline and online scores "come from the same evaluator code and the same rubric, written under the same feedback key". Online numbers come from a sample and are noisier, so the team treats "the offline test set as the source of truth for a release decision". Evaluators that need a reference answer "only ever see dataset rows", so the evaluators run in production are a subset of those run offline; [Reference Dependence Decides Which Evals Run in Production](reference-dependence-online-evals.md) covers that limit.
- Judges label, code counts: "Once an LLM judge is allowed to compute a rate or apply a threshold, the number is no longer auditable."

The post sets two rules for judges. A judge uses "a model at least one capability tier above the agent's own model, from a different model family". And: "Every judge is calibrated against human labels before it gates anything." Whether a chosen judge still favors some candidates is a separate measurement; see [Detecting Self-Preference in a Single LLM Judge](judge-self-preference-detection.md).

## Why it works

Two mechanisms from the post, neither tested against the alternative. Taking the shared layer out of every change's path removes the dependency that set the pace of evaluation: the team's evals run in its own repository, its own pull requests and its own CI. The post says offline and online scores stay comparable because the scoring logic and the feedback key are identical in both, and code does the arithmetic. The contract fixes that interface and leaves the choice of evaluators to each team.

Anthropic describes a similar division from its own practice: "dedicated evals teams to own the core infrastructure, while domain experts and product teams contribute most eval tasks and run the evaluations themselves" ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). That is a second practitioner reporting a similar split, not an experiment comparing ownership models.

## When this backfires

- You run one or two agents. No queue exists to remove, and the contract, evaluator cards and harness are overhead.
- No central team has capacity to maintain the templates, calibration standard and harness. The post reports v1 judge prompts drifting apart across repositories; a federated setup with no maintained templates or calibration standard leaves that condition in place.
- A team holds both its threshold and its release gate. Thresholds live in the team's repository, where the post says evaluation code and configuration are reviewed in pull requests, and it names no outside check on them. It calls the CI gate the automated part of a broader risk-tiered release process, and the post does not detail that process.
- Your agents are in unrelated domains and nobody compares their scores. The post's shared templates cover "the metrics that matter across agents"; with no metric shared across agents, they have nothing to cover.
- Teams lack evaluation skill. The post's closing warns: "Without calibration against human labels, an LLM judge can produce confident-looking scores that do not reliably reflect quality." It also says the platform "cannot tell us whether that evaluator measures the right thing".
- A narrower fix may be enough. The v1 service coupled running evaluations to defining them. The post does not test a central service that only runs team-defined evals.

## Example

Expedia's agent repository holds one configuration file that names datasets, evaluators and thresholds. This is the post's own sample, and the post marks the threshold values as illustrative ([LangChain](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)).

```yaml
datasets:
  grounded_answers:
    name: "travel-agent/grounded-answers"
    source:
      path: "datasets/grounded_answers.jsonl"
      split_by: "split"  # each row tagged dev or test
    evaluators:
      - "evals.judges:answer_faithfulness"
      - "evals.checks:cites_only_retrieved_sources"
    thresholds:  # illustrative values
      answer_faithfulness: 0.90
      cites_only_retrieved_sources: 0.98
```

In the post, the central harness reads this file, syncs the datasets, runs the real agent, calls the evaluators, applies the thresholds and fails the GitHub Actions check when one is breached. Every evaluator carries a card of this shape (abridged in the post):

```yaml
name: answer_faithfulness
description: Does the answer make only claims supported by the retrieved sources?
inputs: question, answer, retrieved sources
output: PASS or FAIL, with the unsupported claim quoted
method: LLM judge, structured output, reasoning before verdict
limitations: cannot judge claims that need knowledge outside the sources
calibration:
  status: trusted
  last_checked: 2026-08
  metrics: Cohen's kappa, true positive rate, true negative rate, each with a 95% lower bound
```

## Key Takeaways

- Check the preconditions first: several agent teams, a staffed central team, and scores someone compares across agents.
- Give teams a shared template for writing new judges and a card format for every evaluator. Expedia says a shared skill keeps judge prompts consistent across teams without a central team owning them.
- Decide who reviews a team's own threshold before you give that team its release gate; the Expedia post does not say.
- Let judges return labels and compute every rate and threshold check in code, so offline and online numbers mean the same thing.

## Related

- [Evaluator Templates: Portable Primitives for Agent Eval Suites](evaluator-templates.md)
- [Golden Query Pairs as Continuous Regression Tests for Agents](golden-query-pairs-regression.md)
- [Reference Dependence Decides Which Evals Run in Production](reference-dependence-online-evals.md)
- [Detecting Self-Preference in a Single LLM Judge](judge-self-preference-detection.md)
- [Central Repo for Shared Agent Standards](../workflows/central-repo-shared-agent-standards.md)
