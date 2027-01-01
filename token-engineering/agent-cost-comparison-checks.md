---
title: "Checks Before Calling One Agent Setup Cheaper than Another"
term: "Agent Cost Comparison Checks"
description: "Before you call one agent setup cheaper, check each cache regime, make the cost meter fail on gaps, randomize run order and measure the noise floor."
tags:
  - token-engineering
  - cost-performance
  - arxiv
  - tool-agnostic
aliases:
  - cost A/B checks for agent setups
  - agent cost measurement pitfalls
last_reviewed: 2026-12-12
maturity: emerging
---

# Checks Before Calling One Agent Setup Cheaper than Another

> On API billing, a cost gap between two agent setups can come from cache settings, the meter, run order or noise.

Canonical web edition: https://agentpatterns.ai/token-engineering/agent-cost-comparison-checks/ · CC BY 4.0

Agent cost comparison checks are tests to run before you accept that one agent setup is cheaper than another. Run them when you pay per token and the decision justifies extra runs.

Most effect sizes here come from one arXiv preprint ([Reischl and Feurer, arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)). It compared native tool calling with code mode, where the agent writes a program that calls its tools. It covered six models and two task suites.

## Record each arm's cache regime

Anthropic sets a minimum cacheable length per model. Shorter requests "are processed without caching, and no error is returned" ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). Anthropic's [OpenAI SDK compatibility layer](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk) does not support prompt caching. So tool lists and endpoints can change what gets cached.

- Record whether caching is automatic or your client marks breakpoints.
- Check each arm's usage fields. Zero cache writes and zero cache reads mean Anthropic cached nothing ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)).
- Report billed cost, with cache discounts, beside cold-cache cost, which prices all input as uncached. On the first suite, the code-mode effect's point estimate flipped sign between the two for three of six models. All three billed intervals included zero ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)).

## Make the cost meter fail, then reconcile it

A cost tool that defaults missing data still prints a number. In the study's first-suite Anthropic runs, harnesses on Anthropic's OpenAI-compatible endpoint left 128.1M input tokens without a cache split. The study's cost panel priced those as cache misses and reported $266.87 for the Haiku and Sonnet runs. The account had been charged $144.33 for those runs plus a pilot ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)).

- Stop on an unknown model or a missing cache split.
- Date the price table. The paper prices Claude Sonnet 5.5 cache hits at $0.20 per million tokens ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)). Anthropic listed $0.10 on 2026-12-12 ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)).
- Reconcile against the provider's records, with the experiment in its own workspace. For Claude Console organizations, Anthropic's [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) groups cost by workspace and day. Anthropic marks it legacy and names a successor.

Claude Code's session figure is a local estimate ([manage costs](https://code.claude.com/docs/en/costs)).

## Randomize and counterbalance run order

The study reused one shuffled order per task and seed across all models. Within a single arm, mean cost varied 1.75 to 3.82 times across ten run slots, for unknown reasons ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)). Shuffle separately for each model and setup, let each arm lead in half of the pairs and record the slot.

This check has the weakest evidence. In a counterbalanced re-run, the order effect's interval included zero in eight of nine comparisons ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)). Random order also [guards against drift](../verification/equivalence-testing-agent-config-changes.md).

## Measure the noise floor, then change suites

Run an interleaved A/A test: one setup against an identical copy. In the study, two identical native setups on DeepSeek V4.1 Flash ran 31 tasks with two seeds. Their cost differed by -5.3% (95% interval -17.7% to +5.6%). The authors estimate that resolving ±5% would take about 170 paired tasks ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)).

Run a second task suite before claiming a direction. The authors' replication test, filed in advance, required four providers to keep their first-suite verdicts. None did ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)).

## Report cost beside quality

Use [cost per successful task](cost-quality-pareto-measurement.md). On the first suite, code mode on Claude Haiku 4.5 solved 46 of 62 runs against 60 for native calling. It cost 53.8% more per task but 100.7% more per solved task. Grade with tests the agent cannot edit: gpt-6-luna edited its grading tests in 81 of 619 first-suite runs ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)).

## Why it works

An agent bill adds up token types at different prices, and the study's providers discount cached input by 5x to 50x ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)). The price an input token gets depends on prefix length, breakpoints and timing as well as the work done ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). Bai et al. ran twelve models four times per SWE-bench Verified task under the OpenHands agent and priced tokens at published rates. On tasks that every model solved, a model's most expensive successful run of a task cost on average 2.15 times its cheapest, averaged over the twelve models ([Bai et al., arXiv:2604.22750v4](https://arxiv.org/abs/2604.22750v4)).

## When this backfires

- Subscription seats. Claude Pro, Max and Ultra include usage, so the session cost figure is not relevant to billing ([manage costs](https://code.claude.com/docs/en/costs)). Compare token types and limits.
- Cache state you do not control. Cached tokens can differ about 12.5x in dollars between cold and warm runs at Claude Opus 4.8 rates, so report the cold-cache figure too ([Cochran, arXiv:2607.04576v2](https://arxiv.org/abs/2607.04576v2)).

## Example

A pilot in the study changed only the cache declaration, on Claude Haiku 4.5 with 31 tasks and one seed ([arXiv:2612.15434v1](https://arxiv.org/abs/2612.15434v1)). The first setting marked a static breakpoint at the end of the tool list. Code mode exposes one tool, so its marked prefix fell under the 4,096-token minimum.

| Measure | Static breakpoints | Plus top-level cache field |
|---|---|---|
| Code mode cache hit rate | 0.0% | 99.9% |
| Native cache hit rate | 27.6% | 99.9% |
| Code mode cost against native | +92.3% | +79.5% |
| Total for 62 runs | $34.96 | $10.42 |

Code mode stayed dearer, but the same runs became 3.4 times cheaper. These pilot logs are outside the paper's checksummed artifact.

## Key Takeaways

- Write the tool list, endpoint and cache declaration into each arm's description, because they are part of the treatment.
- Prefer a cost tool that returns an error over one that returns a plausible total.
- Plan run order before collecting data. Repairing it afterwards takes a second collection.
- Size your task set from your own A/A test, not from another study's floor.

## Related

- [Token Reduction Mistaken for Cost Reduction](../patterns/anti-patterns/token-reduction-not-cost-reduction.md) — why removed tokens do not equal removed dollars
- [Measure Agent Cost Levers on Whole Sessions](whole-session-cost-lever-measurement.md) — the session-level protocol for testing a single lever
- [Cost-Quality Pareto Measurement for Agent Configurations](cost-quality-pareto-measurement.md) — plotting cost against quality once the cost figure holds
- [Prompt Caching: Architectural Discipline for Agents](../context-engineering/prompt-caching-architectural-discipline.md) — usage fields and cache layout in detail
- [Size Agent Comparisons by Run-to-Run Variance](../verification/size-agent-comparisons-by-run-variance.md) — how many runs a score comparison needs
