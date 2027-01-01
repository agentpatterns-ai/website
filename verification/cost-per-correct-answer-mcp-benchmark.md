---
title: "Cost per Correct Answer for Observability MCPs"
term: "Cost per Correct Answer"
description: "Divide the model spend of every attempt, wrong ones included, by the correct answers. In one vendor-run test the figure varied nearly 9x across four observability MCPs for Claude Code, and about 1.75x for Codex."
tags:
  - testing-verification
  - evals
  - cost-performance
  - tool-agnostic
  - mcp
aliases:
  - cost per task
  - spend per correct answer
  - cost per correct answer benchmark
last_reviewed: 2026-12-16
maturity: emerging
---

# Cost per Correct Answer for Observability MCPs

> Divide the model spend of every attempt, wrong ones included, by the correct answers to compare observability MCPs on what an investigation costs.

Canonical web edition: https://agentpatterns.ai/verification/cost-per-correct-answer-mcp-benchmark/ · CC BY 4.0

Braintrust ran this comparison, and it makes one of the four MCPs tested. In its benchmark the figure varied by nearly 9x for Claude Code with direct MCP tools and by about 1.75x ($0.12 to $0.21) for Codex with Code Mode. The two agents used different models. Read the numbers as one vendor's measurement, and reuse the metric and the method.

## What the benchmark measured

Braintrust gave Codex and Claude Code the same 20 questions over 4,000 traces from τ²-bench, through the Braintrust, Datadog, Langfuse, and LangSmith MCPs. Each question ran in a new agent session. It calculated cost per correct answer "by dividing the total estimated model spend across all 20 attempts by the number of correct answers" ([Braintrust, 2026](https://www.braintrust.dev/blog/optimizing-cost-per-task-in-our-mcp)).

A wrong answer still adds its spend to the numerator. The follow-up eval says so directly: "If an agent spent money on a question and got it wrong, that spend still counted. The estimate covers model usage and excludes harness subscriptions" ([Braintrust follow-up eval, 2026](https://www.braintrust.dev/evals/gemini-4-neon-trace-investigations)).

Codex ran GPT-6.2 Sol with Code Mode, and Claude Code ran Opus 5.5 with direct MCP tools, both at `xhigh` ([benchmark repository](https://github.com/braintrustdata/mcp-trace-query)).

| MCP | Codex with Code Mode | Claude Code with direct MCP |
|---|---|---|
| Braintrust | $0.12 (20/20 correct) | $0.78 (20/20 correct) |
| LangSmith | $0.13 (20/20) | $2.53 (19/20) |
| Langfuse | $0.15 (20/20) | $4.32 (18/20) |
| Datadog | $0.21 (20/20) | $6.97 (18/20) |

For Claude Code "both cost and accuracy varied by provider", so its gap mixes price with misses. For Codex "accuracy was the same across all four MCPs" ([Braintrust, 2026](https://www.braintrust.dev/blog/optimizing-cost-per-task-in-our-mcp)).

## Run it on your own traces

1. Fix the agent, model, tool access, and question set. Change only the MCP between arms.
2. Score each answer against a key computed from the source data.
3. Add the spend of every attempt, including wrong ones, and divide by the correct count.
4. Report correct answers and MCP calls beside the dollar figure, so a cheap arm that missed questions shows.

The repository lets you "Reproduce the cost-per-task MCP benchmark with Codex, Claude Code, and your own observability services" ([benchmark repository](https://github.com/braintrustdata/mcp-trace-query)). To size the repeats, see [run-to-run variance](size-agent-comparisons-by-run-variance.md).

## Why it works

Anthropic states the general cost: "as the number of connected tools grows, loading all tool definitions upfront and passing intermediate results through the context window slows down agents and increases costs" ([Anthropic, 2025](https://www.anthropic.com/engineering/code-execution-with-mcp)). Braintrust describes the same effect for trace data. It writes that "Part of the difference is how much of the work the agent does itself, one query when the database can answer the question or pages of fetched spans and code to combine them when it can't" ([Braintrust, 2026](https://www.braintrust.dev/blog/optimizing-cost-per-task-in-our-mcp)). The agent-side version of the fix is [filtering and aggregating in the execution environment](../context-engineering/filter-aggregate-execution-env.md).

"Part of" is the source's hedge. The post does not split the Claude Code gap between this mechanism, tool descriptions, accuracy, and model pricing.

## What moved the numbers

Code Mode. Braintrust writes that "The cost gap between MCPs was smaller with Codex" and that the runs "used different models, so this comparison does not isolate Code Mode's effect on cost." A same-model follow-up ran Gemini 4 Neon in Pi with Code Mode and in Antigravity with direct MCP, on the Braintrust MCP, the one both harnesses used. Neon in Pi cost 45% less than in Antigravity ($0.97 against $1.78 per correct answer) while making more MCP calls (1,249 against 783). The follow-up adds that "Pi and Antigravity are different harnesses as well as different ways of calling tools, so the 45% cannot be attributed to Code Mode alone" ([Braintrust follow-up eval, 2026](https://www.braintrust.dev/evals/gemini-4-neon-trace-investigations)).

Tool descriptions. After Braintrust moved the tips Codex needed most into its own tool descriptions and added a "before the skill is loaded" guideline for each skill, "median MCP calls fell from 4 to 2, and spend per correct answer dropped 52% from $0.1002 to $0.0481" on basic SQL tasks ([Braintrust, 2026](https://www.braintrust.dev/blog/optimizing-cost-per-task-in-our-mcp)). The post gives no run count for these internal runs.

The ranking held in all three setups (Codex, Claude Code, and Neon in Antigravity): "Braintrust lowest, followed by LangSmith, Langfuse, and Datadog". The size of the gap changed. With Neon in Antigravity the other three cost 2.5x to 6.8x as much as Braintrust ([Braintrust follow-up eval, 2026](https://www.braintrust.dev/evals/gemini-4-neon-trace-investigations)).

## When this backfires

- The source has a stake. Braintrust builds the Braintrust MCP and its own database, Brainstore, and argues that cost per task "should be the primary benchmark in agent observability". The questions, scorer, and fixture sit in its own repository. Every figure on this page comes from Braintrust's posts and repository.
- The sample is small. There are 20 questions. For the 4,000-trace benchmark, the first post reports one cost per correct answer for each MCP and agent, and it does not mention repeated runs. The follow-up states "We did not repeat the full benchmark to measure run-to-run variation."
- One miss moves the metric. For the same total spend, dividing by 19 correct answers instead of 20 gives a figure about 5% higher. At 100,000 traces the Langfuse miss "was caused by a phrase-search bug involving curly quotes", which Braintrust reported as [Langfuse issue 21192](https://github.com/langfuse/langfuse/issues/21192) ([Braintrust, 2026](https://www.braintrust.dev/blog/optimizing-cost-per-task-in-our-mcp)).
- The agent setup moves the number. Both the model and the harness changed between Claude Code and Neon in Pi, and Braintrust writes that "we can't isolate how much each contributed to the difference in spend" ([Braintrust follow-up eval, 2026](https://www.braintrust.dev/evals/gemini-4-neon-trace-investigations)).
- The figures are estimated model spend, priced at rates Braintrust sets (for Neon, $3 per million uncached input tokens), and they exclude harness subscriptions.
- The benchmark label reads "20 analytical questions", so the figures say nothing about simple lookups.

## Example

One question asked the agent to find telecom conversations where a speed test returned "Speed test failed: No Connection.", count them, and calculate how much the support agent spent across them. The failure and the cost sit on different spans, and "Joining each failure to its root can count the same cost several times when a conversation contains repeated failures." Through Braintrust, the agent answered both parts in one SQL query, using `shape => 'traces'` and `ANY_SPAN(...)`, which the post says Braintrust supports natively. Through the other MCPs the agent fetched matching spans, then wrote and ran code to combine them. The post gives these figures for that one question and does not name the agent behind them ([Braintrust, 2026](https://www.braintrust.dev/blog/optimizing-cost-per-task-in-our-mcp)):

| MCP | Model spend | MCP calls |
|---|---|---|
| Braintrust | $0.079 | 7 |
| Langfuse | $0.113 | 65 |
| LangSmith | $0.118 | 22 |
| Datadog | $0.136 | 19 |

Calls range from 7 to 65 while spend ranges from $0.079 to $0.136. On this question the call count separates the MCPs far more than the dollar figure does.

## Key Takeaways

- Count failed attempts in the numerator. A cheap arm that misses questions then scores worse.
- Name the agent setup with every figure. The same four MCPs spanned about 1.75x with Codex and Code Mode and nearly 9x with Claude Code.
- Treat a vendor-run result as a hypothesis, and rerun it on your own traces before choosing an MCP.
- Read calls and accuracy beside dollars, because on the speed-test question calls differed far more than spend.

## Related

- [Head-to-Head Evaluation of Competing MCP Servers](head-to-head-mcp-server-evaluation.md) — how to hold the agent fixed while you compare servers
- [Size Agent Comparisons by Run-to-Run Variance](size-agent-comparisons-by-run-variance.md) — how many repeats a comparison like this needs
- [Filter and Aggregate Data in the Execution Environment](../context-engineering/filter-aggregate-execution-env.md) — the agent-side version of keeping raw results out of context
- [Agent Cost Comparison Checks](../token-engineering/agent-cost-comparison-checks.md) — checks before trusting a cost comparison between agents
- [MCP Server Design](../tool-engineering/mcp-server-design.md) — the interface choices a cost benchmark ends up scoring
