---
title: "Incident Log Investigation Skill: Parallel Queries"
term: "Incident Log Investigation Skill"
description: "A precision-first skill querying Snowflake, Honeycomb, and Datadog in parallel with eval-backed quality gates for incident investigation."
tags:
  - agent-design
  - workflows
  - technique
  - skills
  - tool-agnostic
last_reviewed: 2026-08-08
maturity: adopted
---

# Incident Log Investigation Skill

> An incident log investigation skill that surfaces *any* log is worse than none: under time pressure a false signal actively misleads, so precision is non-negotiable.

Canonical web edition: https://agentpatterns.ai/workflows/incident-log-investigation-skill/ · CC BY 4.0

An incident log investigation skill is a specialist agent. It dispatches parallel queries to multiple observability backends (logs, traces, metrics), correlates results on shared time windows and service identifiers, and returns only the cross-system signals that survive corroboration — never the raw query output.

## The framing

Incident investigation is one of the strongest uses for agents. A slow investigation is costly, and the signals you need are scattered across several observability systems. A well-designed skill can search all of them and surface correlated evidence, but only if you can trust its output. The patterns here — parallel tool calls, context-budget discipline, eval-backed precision — apply well beyond this 3-system setup.

OpenAI's customer case study reports that NTT DATA cut incident analysis to 30 minutes using Codex. The figure is vendor-reported and covers one customer's deployment. [Source: [NTT DATA](https://openai.com/index/ntt-data)]

## Architecture

The skill sits at the end of a delegation chain. A generalist incident agent accepts the initial report, determines that log evidence is needed, and forks to this specialist skill — the [orchestrator-worker](../patterns/multi-agent/orchestrator-worker.md) shape applied to incident response.

```mermaid
graph TD
    A[Incident report] --> B[Generalist incident agent]
    B -->|log evidence needed| C[Log investigation skill]
    C --> D[Parallel queries]
    D --> E[Snowflake<br/>structured app logs]
    D --> F[Honeycomb<br/>distributed traces]
    D --> G[Datadog<br/>infra metrics]
    E & F & G --> H[Correlate by time window + service]
    H --> I[Return correlated signals only]
```

The skill does not return raw query results. It aggregates before surfacing — only the signals that correlate across systems reach the incident context.

## The multi-system orchestration recipe

Querying three systems one after another is slow and fills the context with irrelevant intermediate data. The better pattern is programmatic parallel dispatch.

Step 1 — translate the incident description to queries

The skill accepts a structured input: incident description, affected service, approximate time window, and optional error signature. It translates these into system-specific queries without human intervention.

Step 2 — dispatch queries in parallel

```python
# Pseudocode — adapt to your agent framework
results = await asyncio.gather(
    query_snowflake(service=service, window=window, pattern=error_sig),
    query_honeycomb(service=service, window=window),
    query_datadog(service=service, window=window),
)
```

Parallel dispatch prevents any single slow backend from blocking the others. Each tool fetches, filters, and returns only relevant rows — not full result sets. [Source: [Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use)]

Step 3 — correlate and return

Align results on the shared time window and service identifier. Discard signals that appear in only one system and are not corroborated. Return a ranked summary with the most actionable signal first.

The model never sees the raw telemetry — it sees the post-aggregation summary. This is what prevents [context pollution](../patterns/anti-patterns/session-partitioning.md) from large log volumes.

## Context budget discipline

Each observability backend has its own MCP server or tool definition. Anthropic reports that a typical five-server setup (for example GitHub, Slack, Sentry, Grafana, Splunk) consumes about 55K tokens in definitions before the model does any work. The Tool Search Tool cuts that by over 85% by loading only the 3 to 5 tools a request needs. [Source: [Tool Search Tool — Claude API Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)]

| Loading strategy | Token cost (5 backends) |
|-----------------|------------------------|
| All tool definitions always loaded | ~55K tokens |
| On-demand via Tool Search Tool | >85% reduction — 3–5 tools per request |

Apply the same ratio to a workload of 50 incidents per week and it adds up to a meaningful context saving per team. The exact figure depends on how many connected backends each incident actually touches.

## Progressive disclosure routing

The generalist incident agent delegates to this skill via `context: fork`. The skill is self-contained — it does not need the parent agent's full context to operate.

```yaml
# SKILL.md frontmatter (Claude Code / Agent Skills standard)
name: incident-log-investigation
context: fork
agent: incident-agent
description: |
  Investigate log evidence for an active incident.
  Accepts: incident description, service name, time window, optional error signature.
  Returns: ranked list of correlated signals, each with source system, timestamp,
    signal text, and corroboration count (number of systems where it appeared).
```

The `context: fork` declaration tells the runtime to spawn a clean sub-agent context rather than passing the full parent context. The parent receives only the skill's output — a ranked list of correlated signals — not the intermediate query results. [Source: [Claude Code Skills Docs](https://code.claude.com/docs/en/skills)]

This matches the orchestrator-workers pattern for scenarios where subtask discovery is unpredictable: the generalist agent cannot know in advance which observability system will hold the root-cause signal. [Source: [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)]

## Eval design

Precision is the core quality metric. An eval suite that tests whether the skill "returned logs" will pass on a skill that returns misleading signals. The grader must test whether the skill surfaced the correct root-cause signal — the precision-first discipline of [eval-driven development](eval-driven-development.md).

### Building the test set

Hold out a set of known incidents with verified root causes, each recorded against the same `service`/`window` fields the queries use:

- Incident description, affected `service`, and time `window` used as input
- Ground-truth root-cause signal: the log line, trace ID, or metric spike that explains the incident
- Optional known red herrings — correlated-but-unrelated signals that should not be surfaced

### Metrics

| Metric | What it measures |
|--------|-----------------|
| `precision` | Fraction of surfaced signals that are correct root-cause evidence |
| `recall` | Fraction of ground-truth signals actually surfaced |
| Tool call count | Efficiency; high count signals the skill is fetching broadly and discarding |
| Token consumption | Context cost per investigation |

A high tool call count is the clearest sign the skill isn't filtering: it's fetching everything and relying on the model to discard irrelevant results. [Source: [Eval-Driven Development for tool building](eval-driven-development.md#applying-the-loop-to-tool-building)]

### Anti-reward-hacking grader

A grader that accepts "any correlated log" passes a skill that returns noise. Design the grader to evaluate against the held-out ground-truth signal set:

```python
def grade(output, ground_truth):
    surfaced = extract_signals(output)
    correct = [s for s in surfaced if s in ground_truth.root_cause_signals]
    false_positives = [s for s in surfaced if s in ground_truth.red_herrings]
    precision = len(correct) / len(surfaced) if surfaced else 0
    recall = len(correct) / len(ground_truth.root_cause_signals)
    penalty = len(false_positives) * 0.5  # penalize red-herring surfacing
    return {"precision": precision, "recall": recall, "score": precision + recall - penalty}
```

False positives on known red herrings should reduce the score — surfacing a misleading signal during an incident is an active harm, not a neutral outcome. [Source: [Agentic Handbook](https://www.nibzard.com/agentic-handbook)]

## What makes a good eval task

- Incidents where one system holds the root cause and the others are noise — tests that the skill does not over-surface
- Incidents where the signal appears across all three systems — tests correlation logic
- Incidents with tight time windows (seconds, not hours) — tests time-window precision
- Incidents where the service name is ambiguous (multiple services with similar names) — tests disambiguation

## When this backfires

Parallel multi-system correlation with a strict "discard uncorroborated signals" rule has failure modes worth naming.

- Rare single-system root causes get filtered out. When the authoritative signal only appears in one backend — for example, an application-level panic captured by Snowflake logs but not yet visible in traces or metrics — the correlation rule drops it. Tune the corroboration threshold to the incident class rather than hard-coding a 2-of-3 minimum.
- Cross-system crosstalk produces false correlations. Time-window alignment across heterogeneous clocks and sampling rates can surface signals that co-occur by coincidence. Practitioners consistently flag unrefined correlation rules as a leading source of alert-fatigue noise. [Source: [IT Event Correlation — Splunk](https://www.splunk.com/en_us/blog/learn/it-event-correlation.html)]
- Eval overhead is not free. Building and maintaining a held-out set of incidents with verified root causes, red herrings, and graders is substantial work. For teams with infrequent incidents or mature human runbooks, the eval investment may outweigh the precision gains.
- The skill is only as good as its inputs. An AI incident triage tool without full environmental context — identities, permissions, network exposure, dependencies — produces the same noise as traditional rule-based systems. [Source: [AI Incident Response — Wiz](https://www.wiz.io/academy/detection-and-response/ai-for-incident-response)]

## Example

A payment processing service (`checkout-api`) starts returning elevated 500 errors at 14:32 UTC. The on-call engineer triggers the incident agent with:

```
Incident: checkout-api 500 spike
Service: checkout-api
Time window: 14:25–14:45 UTC
Error signature: "connection refused: payment-gateway:5432"
```

Query translation — the skill generates three parallel queries:

```sql
-- Snowflake: structured app logs
SELECT timestamp, level, message, trace_id
FROM app_logs
WHERE service = 'checkout-api'
  AND timestamp BETWEEN '2025-07-10 14:25:00' AND '2025-07-10 14:45:00'
  AND message ILIKE '%connection refused%'
ORDER BY timestamp;
```

```jsonc
// Honeycomb: distributed traces
{
  "time_range": 1200,
  "breakdowns": ["trace.parent_id", "duration_ms"],
  "filters": [
    {"column": "service.name", "op": "=", "value": "checkout-api"},
    {"column": "error", "op": "=", "value": true}
  ],
  "filter_combination": "AND"
}
```

```
# Datadog: infra metrics
avg:system.net.tcp.retransmits{service:checkout-api} by {host}
  .rollup(max, 60)
  .last("20m")
```

Parallel dispatch returns three result sets. Correlation aligns on the 14:30–14:35 window:

| Source | Signal | Corroborated |
|--------|--------|-------------|
| Snowflake | `connection refused: payment-gateway:5432` — 342 log lines between 14:30–14:35 | Yes (all 3) |
| Honeycomb | Trace `abc-123` shows `checkout-api → payment-gateway` call failing at 14:31, p99 latency spike to 30s | Yes (all 3) |
| Datadog | TCP retransmits on `host-07` spike from 2/min to 840/min at 14:30 | Yes (all 3) |
| Honeycomb | Trace `def-456` shows `checkout-api → inventory-svc` slow query at 14:28 | No (1 system only) |

The skill discards the uncorroborated `inventory-svc` signal and returns:

```
Root-cause signal: payment-gateway database (port 5432) unreachable from host-07
  starting 14:30 UTC. 342 connection-refused errors in app logs, confirmed by
  trace abc-123 (30s timeout) and TCP retransmit spike (840/min).
Corroboration: 3/3 systems.
Confidence: high.
```

The generalist incident agent receives only this summary — not the raw query results — and routes to the database on-call team.

## Provenance note

The specific Intercom implementation (Snowflake + Honeycomb + Datadog combination, high-quality evals, progressive disclosure routing) that inspired this page is sourced from a Twitter/X post that requires authentication and could not be independently verified. All architectural claims on this page are sourced independently from Anthropic's engineering guidance and the Claude API docs.

## Key Takeaways

- Dispatch queries to observability backends in parallel and surface only correlated, cross-system signals — the model should never see raw query results.
- Load tool definitions on-demand: Anthropic's Tool Search Tool reduces a five-backend definition payload by over 85%, freeing the context budget for actual investigation work.
- Use `context: fork` so the parent agent receives only the ranked signal summary, not the intermediate query state from each backend.
- Build the eval suite against held-out incidents with verified root causes and known red herrings — graders that accept "any correlated log" pass skills that return noise.
- Tune the corroboration threshold to the incident class; a hard 2-of-3 minimum filters out rare single-system root causes like application-layer panics not yet visible in traces or metrics.

## Related

- [Eval-Driven Development: Write Evals Before Building Agent Features](eval-driven-development.md)
- [Runbooks as Agent Instructions](runbooks-as-agent-instructions.md)
- [Progressive Disclosure for Agent Definitions](../patterns/agent-design/progressive-disclosure-agents.md)
- [Advanced Tool Use](../tool-engineering/advanced-tool-use.md)
- [Orchestrator-Worker Pattern](../patterns/multi-agent/orchestrator-worker.md)
- [LLM-as-Judge Evaluation](llm-as-judge-evaluation.md)
