---
title: "Query-History Precedent Library for Analytics Agents"
term: "Query-History Precedent Library"
description: "Mine the queries people already run, offline, into a searchable library an analytics agent reads before writing SQL, and gate each write path separately."
tags:
  - agent-design
  - context-engineering
  - memory
  - tool-agnostic
aliases:
  - query history library for analytics agents
  - precedent library from warehouse query history
last_reviewed: 2026-12-24
maturity: emerging
---

# Query-History Precedent Library for Analytics Agents

> A query-history precedent library gives an analytics agent filtered past queries as examples, built offline where enough people query a stable warehouse.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/query-history-precedent-library/ · CC BY 4.0

We judge that the pattern fits when many people query a stable enough warehouse and an eval set can show whether the library helps. GitHub built one for Qubot, its internal analytics agent, from "queries that Hubbers already write" ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)). The library is built between requests.

## What runs between requests

Qubot has two offline loops. "These automations run separately from Qubot's user-driven tasks, allowing them to search through more history than Qubot could while responding to a user request" ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)).

| Loop | Learns from | Writes | Gate on each write |
|------|-------------|--------|--------------------|
| Nightly | Queries in the warehouse history | Rows in a daily partitioned table the agent searches | Filtering and ranking; the post describes no per-entry review |
| Weekly | The agent's session logs | A pull request against skills, instructions, or the data catalog | Pull request merge |

The weekly loop is a form of [memory synthesis from execution logs](memory-synthesis-execution-logs.md). The nightly loop differs from agent memory because its examples come from queries people wrote, rather than from the agent's own runs.

## Build the library

GitHub's nightly job works in this order ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)):

1. Keep successful, human-initiated ad hoc queries with analytical structure such as joins, grouping, CTEs, or window functions. Drop queries from orchestration tools like Airflow.
2. Normalize each query so that different dates, limits, literals, comments, or formatting collapse into one fingerprint. Keep one representative per fingerprint.
3. Rank by multi-user and multi-day adoption, recency decay, analytical richness, and cost penalties.
4. Cap results per user and per schema, so one heavy user or domain does not dominate.
5. Have an agent describe what each query answers, so search works on intent. Store descriptions by engine, fingerprint, prompt version, and model, to avoid paying for them again each night.

The trust signal is an assumption, and GitHub says so: "a query that several people ran on several days probably encodes an important query pattern" ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)).

GitHub reports that "accuracy on hard questions rose by about 20 percentage points, with no meaningful increase in response time". This is a vendor's own measurement against the feature switched off. The post gives no absolute accuracy, test set size, or result for easy and medium questions ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)).

OpenAI's in-house data agent also ingests historical queries, which help it learn "which tables are typically joined together", and runs a daily offline pipeline that aggregates table usage, human annotations, and Codex-derived enrichment ([OpenAI, 2026](https://openai.com/index/inside-our-in-house-data-agent/)).

## Why it works

When Qubot finds a past query that answers a similar question, the example shows it which tables to use, how to join them, and how to aggregate the results. In some cases, Qubot can adapt the query with only minor changes ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)). A study of agent memory found that "high similarity between a task input and the input in a retrieved memory record often results in highly similar agent outputs" ([Xiong et al., 2025](https://arxiv.org/abs/2505.16067v2)). The same study reports that errors in retrieved records can influence the current task ([Xiong et al., 2025](https://arxiv.org/abs/2505.16067v2)), so the filter in front of the library matters.

## Gate each write path

GitHub says it uses its offline evaluation framework for every Qubot change, and tested the query library with it ([GitHub, 2026](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)). Its earlier post says every change to the context layer or agent configuration is evaluated before it ships ([GitHub](https://github.blog/ai-and-ml/github-copilot/how-we-built-an-internal-data-analytics-agent/)). Neither post says that individual nightly entries are evaluated or reviewed.

The controls below are our recommendation and do not come from either post:

- Keep dated partitions so you can point the agent back at yesterday's library.
- Record which entry the agent used in each answer, so a wrong number traces to its precedent.
- Give a named owner a way to block a fingerprint.
- Apply the warehouse's access rules to query text and literals before indexing them.

## When this backfires

Storing everything can do worse than storing nothing new. In tests on four agents that stored their own runs, adding every run scored below a fixed memory. Strict selection, simulated by checking outputs against ground truth, scored above it ([Xiong et al., 2025](https://arxiv.org/abs/2505.16067v2)). The study does not test SQL query libraries.

The conditions below are our inference, not reported results:

- Few users or a young warehouse. Adoption scoring cannot separate a signal from one person's habit.
- Fast-changing schemas or metric definitions. Old queries stay popular and teach retired tables until recency decay catches up.
- A widely copied query that omits a mandatory filter. Adoption scoring promotes it, and a query that ran successfully can still answer wrongly.
- Mostly simple lookups. The one reported gain is for hard questions.
- Restricted data. Without access filtering, one user's query literals can reach another user.
- Weekly pull requests with no reviewer time. They queue, or get merged unread.

An agent may store rules, summaries, and skills that it infers from its own runs. Errors in them can spread to later decisions through retrieval and reuse ([Wang et al., 2026](https://arxiv.org/abs/2610.27406v1)). The study does not test query descriptions, but we would re-check generated ones.

The alternative is a small set of owned metric definitions and example queries, each reviewed and tested. We expect it to cost more human time, in exchange for an owner and a diff on each entry. Query history alone is also incomplete. OpenAI notes that schemas and query history describe a table's shape and usage, while "its true meaning lives in the code that produces it" ([OpenAI, 2026](https://openai.com/index/inside-our-in-house-data-agent/)). [Governed sources of truth](governed-sources-of-truth-analytics-agents.md) treats a query corpus as raw material for curation rather than direct retrieval.

## Key Takeaways

- Put hard questions in the eval set before you build, or you cannot tell whether the library earns its pipeline.
- Treat adoption as a weak proxy for correctness, and test popular queries for mandatory filters.
- A direct table write and a pull request are different gates. Decide what each one needs before the first nightly run.

## Related

- [Governed Sources of Truth for Analytics Agents](governed-sources-of-truth-analytics-agents.md) — where a query corpus sits below semantic models and lineage
- [Memory Synthesis from Execution Logs](memory-synthesis-execution-logs.md) — the weekly loop's technique, lessons from the agent's own runs
- [Steering Agent Memory with Dreaming](salience-steered-memory-with-dreaming.md) — offline correction of the agent's own notes against transcripts
- [Dual-Polarity Procedural Memory](dual-polarity-procedural-memory.md) — separate success and failure pools built from the agent's episodes
