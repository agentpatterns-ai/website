---
title: "Claude Code Sub-Agents for Delegating Complex Tasks"
description: "Sub-agents are ephemeral, isolated agents that execute focused tasks and return results to a parent agent in Claude Code."
aliases:
  - child agents
  - delegated agents
tags:
  - agent-design
  - claude
  - multi-agent
applies_to: "claude-code@2.x"
last_reviewed: 2026-05-27
status: current
---

# Claude Code Sub-Agents

> Ephemeral, isolated agents that execute focused tasks and return results to the parent.

Canonical web edition: https://agentpatterns.ai/tools/claude/sub-agents/ · CC BY 4.0

Learn it hands-on with the [Sub-Agents & Orchestration](https://learn.agentpatterns.ai/harness-engineering/sub-agents-and-orchestration/) guided lesson, which includes quizzes.

## How they work

You define a [sub-agent](https://code.claude.com/docs/en/sub-agents) as a Markdown file with YAML frontmatter. Put it in `.claude/agents/` for project scope or `~/.claude/agents/` for user scope. Each sub-agent runs in its own context window. That window starts fresh, except in a [fork](https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation), which inherits the parent conversation. Only the final result returns to the parent. The parent never sees the sub-agent's intermediate reasoning or tool calls.

## Definition format

```yaml
---
name: reviewer
description: Reviews code changes for quality issues
tools:
  - Read
  - Grep
  - Glob
model: sonnet
---

Review the provided code changes for...
```

The example sets `name`, `description`, `tools` (restrict which tools are available), and `model`. Only `name` and `description` are required, and the [frontmatter reference](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields) lists the other optional fields. The `model` field takes an alias such as `opus`, `sonnet`, `haiku`, or `fable`, a full model ID, or `inherit`.

## Agent tool `model` parameter

The `Agent` tool accepts a `model` parameter to select a model per invocation. The parameter takes a model alias (`sonnet`, `opus`, `haiku`, or `fable`), [not a full model ID or `inherit`](https://code.claude.com/docs/en/sub-agents#choose-a-model).

The `model` field in the sub-agent definition sets the default. The per-invocation parameter overrides it. While [`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`](https://code.claude.com/docs/en/sub-agents#run-every-subagent-on-one-model) is on (Claude Code v2.1.257 or later), Claude Code ignores the definition field and Claude cannot pass a model.

## Properties

Sub-agents give you:

- context isolation: a non-fork sub-agent starts without the parent's conversation history
- parallelization: multiple sub-agents run concurrently
- error isolation: each sub-agent's failure stays within its own context, so a failed sub-agent does not cancel sibling sub-agents running in parallel
- specialized instructions: a system prompt tailored to each agent
- tool restrictions: limit access to reduce unintended actions
- worktree isolation: an optional `isolation: "worktree"` setting for filesystem-level isolation, described in [Worktree Isolation](../../workflows/worktree-isolation.md)

## SDK sub-agents

The [Agent SDK](https://platform.claude.com/docs/en/agent-sdk/subagents) supports programmatic sub-agents defined inline through the `agents` option, with no filesystem dependency. Claude spawns them through the `Agent` tool.

## When to use

Use sub-agents for quick, focused tasks that report back: code review, research, file search, and test execution. When a task needs agents to coordinate, use [agent teams](agent-teams.md) instead.

## Example

A parent agent delegates a focused code-review task to a sub-agent defined in `.claude/agents/reviewer.md`:

```markdown
---
name: reviewer
description: Reviews a single file for correctness and style issues
tools:
  - Read
  - Grep
  - Glob
model: sonnet
---

Read the file at the path provided by the caller. Check for:
1. Correctness — logic errors, off-by-one mistakes, unhandled edge cases
2. Style — naming conventions, dead code, overly complex expressions

Return a structured list of findings with line numbers.
```

The parent invokes this sub-agent via the `Agent` tool:

```
Agent(subagent_type: "reviewer", prompt: "Review src/parser.ts for correctness and style issues.")
```

The sub-agent runs in its own context window with access only to `Read`, `Grep`, and `Glob`. The parent receives only the final findings, never the sub-agent's intermediate tool calls or reasoning.

## Why it works

A non-fork sub-agent stays isolated because it starts in a fresh context window. It gets no conversation history, parent reasoning, or sibling tool outputs. Its [initial context](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup) holds its system prompt and the task message, plus items such as CLAUDE.md files, git status, and preloaded skills where they apply. A [fork](https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation) is the exception and inherits the whole parent conversation. For both kinds, the parent receives the final result, not the intermediate tool calls. Parallelization follows from the separate context windows, so several sub-agents can run at once.

## When this backfires

Sub-agents add overhead that outweighs the benefit for small tasks. When the work takes fewer tokens to finish than it takes to describe and delegate, a sub-agent is slower and more expensive than doing the work inline. Anthropic's research-system retrospective reports that [multi-agent systems use roughly 15× more tokens than a single-thread chat](https://www.anthropic.com/engineering/built-multi-agent-research-system), so the value of the delegated task has to justify that cost.

Debugging is harder because the parent only sees the final result. If a sub-agent quietly misunderstands the task or returns a wrong output, the parent cannot see the steps that led there. The isolation that prevents context pollution also prevents inspection.

Coordination between sub-agents is limited. In a session started with agent teams enabled, [Claude can name a sub-agent](https://code.claude.com/docs/en/sub-agents#subagent-names), and named sub-agents can [message each other](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup) when they have the `SendMessage` tool. In an interactive session, a named sub-agent spawned from the main conversation launches as a teammate instead, unless it is a fork or the call passes `isolation`. Claude can [resume](https://code.claude.com/docs/en/sub-agents#resume-subagents) a finished sub-agent. When workers need to share findings, challenge each other, and coordinate on their own, [agent teams](agent-teams.md) are the right model.

## FAQ

**When does a sub-agent cost more than doing the work inline?**

When the work takes fewer tokens to finish than it takes to describe and delegate. Anthropic's research-system retrospective reports that [multi-agent systems use roughly 15× more tokens than a single-thread chat](https://www.anthropic.com/engineering/built-multi-agent-research-system), so the value of the delegated task has to justify that multiplier. For small edits, delegation is both slower and more expensive.

**Can sub-agents coordinate or hand work to each other?**

Partly. In a session started with agent teams enabled, [Claude can name a sub-agent](https://code.claude.com/docs/en/sub-agents#subagent-names), and named sub-agents can [message each other](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup) when they have the `SendMessage` tool. In an interactive session, a named sub-agent spawned from the main conversation launches as a teammate instead, unless it is a fork or the call passes `isolation`. By default a sub-agent can also [spawn sub-agents of its own](https://code.claude.com/docs/en/sub-agents#let-subagents-spawn-their-own-subagents), up to three layers below the main conversation. When workers need to share findings and coordinate on their own, use [agent teams](agent-teams.md).

**Which frontmatter fields does a sub-agent definition require?**

Only `name` and `description`. The `tools` field restricts which tools are available and `model` routes the sub-agent to a specific Claude model, but both are optional. Definitions live in `.claude/agents/` for project scope or `~/.claude/agents/` for user scope; the Agent SDK also supports inline definitions through the `agents` option, with no filesystem dependency.

## Key Takeaways

- Sub-agents run in isolated context — the parent only sees the final result
- Restrict tools and model per sub-agent for focused, cost-efficient execution — the `Agent` tool `model` parameter takes an alias only and overrides the sub-agent definition's `model` field for that invocation
- Use worktree isolation for filesystem-level separation in parallel workflows
- SDK sub-agents can be defined inline for programmatic use

## Related

- [Agent Teams](agent-teams.md)
- [Agent SDK](agent-sdk.md)
- [Batch and Worktrees](batch-worktrees.md)
- [Extension Points](extension-points.md) — where sub-agents sit among Claude Code's extension surfaces
- [Code Review](code-review.md) — common sub-agent use case for scoped review tasks
- [Hooks Lifecycle](hooks-lifecycle.md) — how sub-agent invocations interact with PreToolUse / PostToolUse / SessionStart events
- [Agent Composition Patterns](../../patterns/multi-agent/agent-composition-patterns.md)
- [Orchestrator-Worker](../../patterns/multi-agent/orchestrator-worker.md)
