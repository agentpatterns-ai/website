---
title: "SKILL.md Frontmatter Reference: All Fields Explained"
term: "SKILL.md Frontmatter Reference"
description: "All SKILL.md frontmatter fields: invocation control, subagent delegation, tool restriction, hooks, and argument handling in Claude Code."
tags:
  - instructions
  - agent-design
  - tool-agnostic
  - tool-engineering
  - skills
aliases:
  - "skill configuration"
  - "SKILL.md headers"
last_reviewed: 2026-05-27
maturity: established
---

# SKILL.md Frontmatter Reference

> SKILL.md frontmatter controls how a skill is discovered, invoked, and executed — each field governs one aspect of that lifecycle: invocation control, subagent delegation, tool restriction, lifecycle hooks, and argument handling.

Canonical web edition: https://agentpatterns.ai/tool-engineering/skill-frontmatter-reference/ · CC BY 4.0

Related lesson: [Skills as a Tool-Engineering Surface](https://learn.agentpatterns.ai/tool-engineering/skills-as-a-tool-surface/) — this concept features in a hands-on lesson with quizzes.

!!! note "Also known as"
    Skill configuration, SKILL.md headers. See [Skill Authoring Patterns](skill-authoring-patterns.md) for authoring guidance; [Agent Skills Standard](../standards/agent-skills-standard.md) for the portable format.

Most fields are optional. The [Agent Skills standard](https://agentskills.io) defines only `name`, `description`, `license`, `compatibility`, `metadata`, and `allowed-tools`; all other fields are Claude Code extensions.

## Field reference

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `name` | No | Directory name | Slash-command name; lowercase, numbers, hyphens; max 64 chars. |
| `description` | Recommended | First paragraph | What the skill does and when to use it. Drives automatic loading. |
| `argument-hint` | No | — | Hint in the `/` autocomplete menu, e.g. `[issue-number]`. |
| `disable-model-invocation` | No | `false` | `true` prevents Claude from triggering the skill; user-only. |
| `user-invocable` | No | `true` | `false` hides from `/` menu; Claude can still load automatically. |
| `allowed-tools` | No | — | Tools usable without per-use approval during skill execution. |
| `model` | No | `inherit` | Model override for skill execution. |
| `context` | No | — | `fork` runs skill in an isolated subagent. |
| `agent` | No | `general-purpose` | Subagent type when `context: fork`. |
| `hooks` | No | — | Lifecycle hooks scoped to this skill. |

## Invocation control

| Configuration | User can invoke `/name` | Claude can invoke | In context |
|---|---|---|---|
| (default) | Yes | Yes | Yes |
| `disable-model-invocation: true` | Yes | No | No |
| `user-invocable: false` | No | Yes | Yes |

Use `disable-model-invocation: true` for side-effect workflows (deploys, commits) where timing matters. Use `user-invocable: false` for background knowledge Claude should auto-load.

```yaml
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
---
```

```yaml
---
name: api-conventions
description: REST API design patterns for this codebase. Load automatically when writing API endpoints.
user-invocable: false
---
```

## allowed-tools

Tools that may run without per-use approval while this skill is active. Unlisted tools follow normal permissions.

```yaml
---
name: safe-reader
description: Read and analyze files without making changes
allowed-tools: Read, Grep, Glob
---
```

Skills specifying `allowed-tools` or `hooks` require user approval before first use — the runtime treats them as elevated-permission requests ([Claude Code changelog, 2.1.19](https://code.claude.com/docs/en/changelog)).

The Agent Skills standard marks `allowed-tools` as experimental; support varies across implementations.

## model

Model to use when this skill is active. Accepts aliases (`sonnet`, `opus`, `haiku`), full model IDs, or `inherit` (default — matches the main conversation's model).

```yaml
---
name: quick-lookup
description: Fast keyword search across the codebase
model: haiku
---
```

## context and agent

`context: fork` runs the skill in an isolated subagent. The skill body becomes the task prompt; the agent type provides tools and permissions.

```yaml
---
name: deep-research
description: Research a topic thoroughly across the codebase
context: fork
agent: Explore
---

Research $ARGUMENTS:

1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

Built-in `agent` values:

| Agent | Model | Tools | Use for |
|-------|-------|-------|---------|
| `Explore` | Haiku | Read-only | Fast codebase search and analysis |
| `Plan` | Inherits | Read-only | Pre-planning research |
| `general-purpose` | Inherits | All tools | Complex multi-step tasks |

[Custom agents](../tools/copilot/custom-agents-skills.md) in `.claude/agents/` can also be referenced by name.

## hooks

Lifecycle hooks scoped to this skill. They use the same format as `.claude/settings.json` hooks and support all four types: `command`, `http`, `prompt`, and `agent`.

Hooks are scoped to the skill's execution and cleaned up on exit ([Claude Code hooks docs](https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents)).

```yaml
---
name: secure-operations
description: Run operations with pre-flight security validation
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/security-check.sh"
---
```

With `context: fork`, `Stop` hooks convert to `SubagentStop` events at runtime ([Claude Code hooks docs](https://code.claude.com/docs/en/hooks)). Skills defining `hooks` require user approval before first use.

## argument-hint

Display-only hint shown in the `/` autocomplete menu; does not affect parsing.

```yaml
---
name: fix-issue
description: Fix a GitHub issue
argument-hint: "[issue-number]"
disable-model-invocation: true
---

Fix GitHub issue $ARGUMENTS following our coding standards.
```

The value must be a string. YAML arrays or non-string types are coerced to strings ([Claude Code changelog, 2.1.51](https://code.claude.com/docs/en/changelog)).

## Arguments in skill body

Substitution variables in the skill body:

| Variable | Description |
|----------|-------------|
| `$ARGUMENTS` | All arguments as a single string |
| `$ARGUMENTS[N]` | Argument at 0-based index N |
| `$N` | Shorthand for `$ARGUMENTS[N]` |
| `${CLAUDE_SKILL_DIR}` | Directory containing the skill's `SKILL.md` |
| `${CLAUDE_SESSION_ID}` | Current session ID |

If `$ARGUMENTS` is not present in the skill body, arguments are appended as `ARGUMENTS: <value>`.

## Caveats

`context: fork` with reference-only content produces no output. The subagent receives the knowledge but no task. Use `context: fork` only for skills with explicit step-by-step instructions.

`allowed-tools` does not restrict tools. It grants pre-approval for the listed tools but does not block others. Use project permission deny rules to block specific tools.

Setting both `user-invocable: false` and `disable-model-invocation: true` leaves the skill unreachable. The skill is then hidden from `/` and from Claude's automatic loading. Use one or the other.

A `model` override lasts for the rest of the current turn and is not saved to settings. The session model resumes when you send your next prompt ([skills reference](https://code.claude.com/docs/en/skills.md#frontmatter-reference)). From v2.1.330, when Claude runs the skill, the override leaves subagents, forks, compaction and `/recap` on the session model, except for `context: fork` skills. See [Claude Code Skill Model Override: What Stays on Session](../tools/claude/skill-model-override-scope.md).

## Key Takeaways

- Only `name`, `description`, `license`, `compatibility`, `metadata`, and `allowed-tools` are defined by the [Agent Skills standard](https://agentskills.io); all other SKILL.md fields are Claude Code extensions.
- Use `disable-model-invocation: true` for side-effect workflows where timing matters, and `user-invocable: false` for background knowledge Claude should auto-load — setting both makes the skill unreachable.
- `allowed-tools` grants pre-approval but does not block other tools; pair it with project permission deny rules when restriction is the goal.
- `context: fork` only produces output when the skill body contains explicit step-by-step instructions — reference-only content silently no-ops.
- Skills declaring `allowed-tools` or `hooks` are treated as elevated-permission requests and require user approval before first use.

## Related

- [Skill Authoring Patterns](skill-authoring-patterns.md)
- [Listener-State Naming for User-Invoked Agent Skills](listener-state-skill-naming.md)
- [Skill Tool as Enforcement: Loading Command Prompts at Runtime](skill-tool-runtime-enforcement.md)
- [Agent Skills: Cross-Tool Task Knowledge Standard](../standards/agent-skills-standard.md)
- [Hook Catalog: Guardrails, Sandboxing, and CLI Enforcement](hook-catalog.md)
- [Hooks and Lifecycle Events: Intercepting Agent Behavior](hooks-lifecycle-events.md)
- [On-Demand Skill Hooks](on-demand-skill-hooks.md)
- [Skill as Knowledge](skill-as-knowledge.md)
- [Permission-Gated Custom Commands](../security/permission-gated-commands.md)
