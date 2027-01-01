---
title: "Write Tool Descriptions as Agent Onboarding Documents"
term: "Tool Descriptions as Onboarding Documents"
description: "Write tool descriptions assuming the agent has never seen the system — include implicit context, query syntax, domain terms, and resource relationships."
tags:
  - agent-design
  - instructions
  - tool-agnostic
  - tool-engineering
aliases:
  - Tool Engineering
  - Mistake-Proofing
  - Poka-Yoke
last_reviewed: 2026-12-21
maturity: adopted
---

# Write Tool Descriptions as Agent Onboarding Documents

> Write tool descriptions for an agent that has never seen the system — make implicit context, query formats, domain terminology, and resource relationships explicit.

Canonical web edition: https://agentpatterns.ai/tool-engineering/tool-descriptions-as-onboarding/ · CC BY 4.0

Related lesson: [Schema & Description Altitude](https://learn.agentpatterns.ai/tool-engineering/schema-and-description-altitude/) — a hands-on lesson with quizzes on this concept.

!!! info "Also known as"
    Tool Engineering, Mistake-Proofing / Poka-Yoke

## The new-hire analogy

A terse API reference is enough for a developer who already knows the system. An agent integrating for the first time has no background knowledge. It cannot infer what "user" means in your domain, whether a date parameter expects ISO 8601 or a timestamp, or how resource A relates to resource B.

Write as if training a competent new hire on their first day: not a tutorial, but explicit about the things documentation omits because experienced users already know them.

[Anthropic's writing tools for agents post](https://www.anthropic.com/engineering/writing-tools-for-agents) reports that small refinements to tool descriptions sharply reduced error rates in SWE-bench Verified evaluations. Description gaps are a leading cause of agent tool misuse. An agent cannot infer what it was never told.

## What implicit context looks like

Systems build up implicit knowledge over time:

- Specialized query syntax, for example `status:open assignee:me` in a search API
- Domain terminology, for example "sprint" versus "iteration" — which term does the API use?
- Resource relationships, for example projects contain issues and issues belong to sprints — what order do you need to traverse?
- Encoding conventions, for example IDs are strings, not integers, and dates are UTC, not local

None of this usually appears in terse API references. All of it is needed for an agent to use the tool correctly without trial and error. [Research on rewriting tool descriptions](https://arxiv.org/abs/2602.20426) finds that tool descriptions are often written for human developers and tolerate ambiguity that agents cannot resolve, and that targeted rewrites produce consistent accuracy gains on unseen tools.

## Unambiguous parameter names

Parameter names are the first point of failure. A parameter named `user` is ambiguous: is it a user ID, a username, an email, a display name? The agent will guess — and guess wrong at a rate proportional to the ambiguity.

Fix: `user_id` (integer), `username` (string, lowercase), `email` (string, RFC 5322). The name communicates the type and format; the description confirms it.

This applies to all parameters:

- `date` → `start_date`, `end_date`
- `id` → `project_id`, `task_id`, `user_id`
- `type` → `event_type`, `resource_type`

## Steering behavior through error messages

Error messages are part of the tool description in practice — they are what the agent reads when a call fails. Treat them as guidance, not just diagnostics:

- Instead of "Query too broad, returned 0 results" → "Query too broad. Consider narrowing by date range or adding a status filter. Use `status:open` to filter active items."
- Instead of "Invalid parameter" → "Invalid `user_id` format. Expected integer, received string. User IDs are numeric identifiers found in the users index."

An error message that tells the agent what to try next reduces retry failures and context waste.

## Iterating on descriptions

Description quality degrades silently. Accurate descriptions go stale as the system changes, and new use cases expose gaps. Treat description iteration as code maintenance:

- Review descriptions when the underlying API changes
- Log agent failures that trace to tool misuse and identify the description gap
- Update descriptions based on observed failure patterns, not anticipated ones

An [eBay team's report on its production MCP server](https://arxiv.org/abs/2612.21382v2) covers 1,200+ agent queries and 89 failures that operators selected. Execution success rose from 60% in the initial deployment to 85% at the end of a January to March 2026 period. That metric counts infrastructure failures as well as description failures, so the gain does not measure description edits alone. In a separate count of logged Spark SQL queries, partition-filter omission fell from 75% to 5% after a description rewrite. The authors state that execution success does not capture semantic correctness, and that per-phase causal attribution is not established.

## Example

The following pair shows a Jira MCP tool description before and after applying the new-hire framing. The terse version describes the interface; the onboarding version provides the context an agent needs to use it correctly.

```python
# Before: accurate but opaque — agent must guess date format, ID type, and query syntax
{
    "name": "get_sprint_issues",
    "description": "Get issues for a sprint.",
    "inputSchema": {
        "type": "object",
        "properties": {
            "sprint_id": {"type": "string"},
            "status": {"type": "string"}
        },
        "required": ["sprint_id"]
    }
}
```

```python
# After: written as onboarding — includes domain conventions, ID format, filter values, and traversal order
{
    "name": "get_sprint_issues",
    "description": (
        "Retrieve all issues assigned to a Jira sprint. "
        "sprint_id is a numeric string (e.g. '42'), not the sprint name. "
        "To find a sprint_id, first call list_sprints with the board_id. "
        "status filters to a single status; accepted values are: 'To Do', 'In Progress', 'Done'. "
        "Omit status to return issues in all statuses. "
        "Returns a list of objects with keys: id (string), summary, status, assignee (username string), story_points."
    ),
    "inputSchema": {
        "type": "object",
        "properties": {
            "sprint_id": {
                "type": "string",
                "description": "Numeric sprint ID (not name). Obtain from list_sprints."
            },
            "status": {
                "type": "string",
                "description": "Optional. One of: 'To Do', 'In Progress', 'Done'."
            }
        },
        "required": ["sprint_id"]
    }
}
```

The improved description makes explicit three things a new hire would learn on day one: sprint IDs are numeric strings, you must call `list_sprints` first to get one, and `status` only accepts the exact strings shown. None of this is in the terse version, so an agent using that version will guess — and fail — on each point.

## FAQ

**Why is an accurate API reference not enough for an agent?**

A terse reference assumes background an agent does not have — what "user" means in your domain, whether a date is ISO 8601, how one resource relates to another. [Research on rewriting tool descriptions](https://arxiv.org/abs/2602.20426) finds they are written for human developers and tolerate ambiguity agents cannot resolve, and that targeted rewrites produce consistent accuracy gains on unseen tools.

**How do I find which descriptions need fixing?**

Work from observed failures, not anticipated ones. Log the agent failures that trace back to tool misuse and identify the description gap behind each, review descriptions whenever the underlying API changes, and update from those patterns. Description quality degrades silently — accurate text goes stale as the system changes, and new use cases expose gaps nobody predicted.

## Key Takeaways

- Write as if training a new hire: explicit about implicit context, domain conventions, and resource relationships
- Use unambiguous parameter names that include type and context (`user_id`, `start_date`, not `user`, `date`)
- Treat error messages as guidance — tell the agent what to try next, not just what went wrong
- Minor description refinements produce dramatic accuracy improvements — iterate on descriptions the same way you would on code
- Keep descriptions current as the underlying system evolves; stale descriptions are a silent failure source

## When this backfires

Verbose descriptions consume context budget. A description that covers every edge case can add hundreds of tokens per tool call; in agents that invoke many tools per session, this compounds into measurable cost and latency increases, the budget [Token-Efficient Tool Design](../token-engineering/token-efficient-tool-design.md) protects. The right level of detail is the minimum needed to prevent misuse — not exhaustive documentation.

Over-specifying expected call sequences limits valid solution paths. If a description prescribes "always call `list_sprints` first," the agent cannot adapt when a sprint ID is already known from context. Describe what parameters require, not how to obtain them from scratch every time.

Description maintenance is ongoing cost. As the underlying API evolves, descriptions silently go stale — the decay [Tool Description Quality](tool-description-quality.md) scores for. An outdated description that contradicts current API behavior is worse than a terse one — it confidently misdirects the agent. Budget time for description review whenever the API changes.

[Microsoft Research on tool-space interference in the MCP era](https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/) adds that descriptions should publish runtime metadata — latency, token cost, tested model compatibility — alongside prose, and that flattening deeply nested parameter schemas lifts success rates.

## Related

- [Tool Description Quality](tool-description-quality.md) — scoring rubric for description completeness and clarity
- [Poka-Yoke for Agent Tools](poka-yoke-agent-tools.md) — mistake-proofing tools so agents cannot call them incorrectly
- [Consolidate Agent Tools](consolidate-agent-tools.md) — folding overlapping tools into single, well-described entry points
- [Machine-Readable Error Responses (RFC 9457)](rfc9457-machine-readable-errors.md) — structured errors that guide agents to the correct next action
- [Semantic Tool Output](semantic-tool-output.md) — designing tool output for agent readability
- [Typed Schemas at Agent Boundaries](../patterns/multi-agent/typed-schemas-at-agent-boundaries.md) — enforcing correct tool inputs through schema design
- [Token-Efficient Tool Design](../token-engineering/token-efficient-tool-design.md) — designing tools that minimize context consumption
- [The Implicit Knowledge Problem](../patterns/anti-patterns/implicit-knowledge-problem.md) — why implicit context that agents cannot find causes silent failures
