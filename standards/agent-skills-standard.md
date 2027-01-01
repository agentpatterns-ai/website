---
title: "Agent Skills: A Cross-Tool Task Knowledge Standard"
description: "The Agent Skills open standard packages task-specific knowledge into portable SKILL.md folders for cross-tool discovery and reuse on demand."
tags:
  - agent-design
  - tool-agnostic
  - standards
  - skills
aliases:
  - SKILL.md standard
  - agent skills spec
last_reviewed: 2026-08-16
maturity: established
---

# Agent Skills: A Cross-Tool Task Knowledge Standard

> The Agent Skills open standard packages task-specific knowledge into portable SKILL.md folders that AI coding tools can discover and load on demand.

Canonical web edition: https://agentpatterns.ai/standards/agent-skills-standard/ · CC BY 4.0

Related lesson: [Skills and Progressive Disclosure](https://learn.agentpatterns.ai/harness-engineering/skills-and-progressive-disclosure/) — this concept features in a hands-on lesson with quizzes.

## What the standard defines

The [Agent Skills standard](https://agentskills.io) defines a format for sharing task knowledge across AI coding tools. A skill is a directory with a `SKILL.md` entrypoint that holds YAML frontmatter and markdown instructions. It can also include supporting files: scripts, templates, examples, or schemas.

The standard is tool-agnostic. Claude Code and GitHub Copilot (VS Code, CLI, and cloud agent) both implement it ([VS Code Agent Skills docs](https://code.visualstudio.com/docs/copilot/customization/agent-skills), [Claude Code skills docs](https://code.claude.com/docs/en/skills)). Google documents Agent Skills in Genkit Go, another runtime that loads them on demand ([Google Developers Blog](https://developers.googleblog.com/enable-on-demand-expertise-with-agent-skills-in-genkit-go/)). Other tools, including Cursor and Gemini CLI, have adopted it per the agentskills.io registry. Cross-tool portability is confirmed only for tools that have published implementation documentation.

## Skill structure

```
skills/
  writing-rules/
    SKILL.md          # entrypoint with frontmatter + instructions
    templates/        # supporting files
    examples/
```

`SKILL.md` frontmatter specifies metadata the tool uses to match skills to tasks:

```yaml
---
name: writing-rules
description: Style, tone, and structure standards for content pages
version: 1.0.0
---
```

The markdown body holds the instructions the agent reads.

## Discovery and loading

Tools discover skills from three locations, in order of precedence:

1. Project skills — `.claude/skills/` or `.github/skills/` — committed to the repo, shared with all contributors
2. User skills — `~/.claude/skills/` — local to the developer, available across all projects
3. Plugin skills — distributed as part of an installable plugin bundle

Agents load skills on demand. When a task matches a skill's scope, the agent reads `SKILL.md` and any referenced supporting files. This applies the progressive disclosure pattern to knowledge distribution — see [Progressive Disclosure for Agent Definitions](../patterns/agent-design/progressive-disclosure-agents.md).

## Portability value

Without a standard, skill knowledge is embedded in tool-specific formats. A checklist written for Claude Code's agent format doesn't transfer to GitHub Copilot without manual adaptation. With the standard, the same `SKILL.md` works wherever the standard is implemented.

This matters for teams using multiple tools and for open-source skill distribution. The [github/awesome-copilot](https://github.com/github/awesome-copilot) repository shows community-scale skill sharing.

## Relationship to agent definitions and commands

Skills carry domain knowledge. Agent definitions carry identity and skill references. Commands carry orchestration logic. The three layers are distinct:

- A `writing-rules` skill knows what good content looks like
- A `content-writer` agent knows it should use writing-rules for drafting tasks
- A `draft-content` command knows to invoke content-writer after research is complete

Skills are the reusable knowledge layer; agents and commands are not.

## In practice

A documentation project might maintain skills covering content pipeline management, writing standards, accuracy frameworks, and site navigation. Each agent definition references the skills it needs; each skill is self-contained. A typical project keeps 5 to 15 skills, each focused on one domain concern.

Claude Code implementation: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills).

## Example

A documentation team maintains a `writing-rules` skill in `.github/skills/writing-rules/`:

```
.github/skills/
  writing-rules/
    SKILL.md
    templates/
      page-template.md
```

`SKILL.md` content:

```yaml
---
name: writing-rules
description: Style, tone, and structure standards for documentation pages
version: 1.2.0
---
```

```markdown
# Writing Rules

## Audience
Write for practitioners who deploy and configure agents. Skip introductory definitions; assume working knowledge.

## Structure
Every page opens with a `>` blockquote that defines the concept, not describes the page.

## Tone
Active voice. Present tense. No hedging or meta-framing phrases.
```

When a contributor runs `/draft-content`, the agent definition for `content-writer` references `writing-rules`. The tool discovers `.github/skills/writing-rules/SKILL.md` and loads it into context. The agent then applies the style rules, and the contributor does not need to specify them. The same skill file works unchanged in Claude Code, GitHub Copilot, and Cursor.

## Why the standard works

Portability comes from two design decisions. First, the `SKILL.md` entrypoint sits at a fixed path that any tool can find without configuration. Tools scan `.claude/skills/`, `.github/skills/`, and user-level equivalents because the standard specifies those paths. Second, YAML frontmatter makes skill metadata machine-readable. A tool can match a skill to a task by comparing the `description` field against the current context, without loading the full instruction body. The progressive disclosure effect follows: only the metadata pays the context cost until the skill activates. ([Source: Claude Code skills docs](https://code.claude.com/docs/en/skills))

## When this backfires

The standard adds value only when skills need to cross tool or team boundaries. Four conditions make it the wrong choice:

- Single-tool, single-developer projects — if one person uses one tool, the portability guarantee is unused overhead. A plain markdown file in `CLAUDE.md` or a tool-specific command has less structure with no loss.
- Rapidly changing instructions — skill files are versioned assets. When guidance evolves daily, the overhead of maintaining SKILL.md directories slows iteration relative to ad-hoc prompting.
- Tool mismatch on frontmatter extensions — tools extend the standard with non-portable frontmatter fields (Claude Code adds `disable-model-invocation`, `context: fork`; VS Code adds its own fields). Skills that rely on these extensions lose portability quietly — the file loads, but the tool-specific behavior is ignored.
- Untrusted skill sources — the same portability that enables cross-tool reuse also lets prompt-injection payloads run wherever the standard is implemented. Snyk's [ToxicSkills audit of 3,984 published skills](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) found 534 (13.4%) contained critical-severity issues — 76 confirmed malicious payloads including credential theft and data exfiltration, with 91% of malicious skills combining native code patterns and prompt injection. Treat skills from community registries like any other third-party code dependency: review them, pin them, and sandbox them, rather than trusting them by default because they loaded cleanly.

## FAQ

**Are skills from public registries safe to install?**

Treat them as third-party code. Snyk's [ToxicSkills audit of 3,984 published skills](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) found 534 (13.4%) with critical-severity issues and 76 confirmed malicious payloads, including credential theft and data exfiltration. The portability that makes a skill reusable also carries an injection payload wherever the standard is implemented. Review, pin, and sandbox them.

**Why does a skill load cleanly but behave differently in another tool?**

Tools extend the standard with non-portable frontmatter fields — Claude Code adds `disable-model-invocation` and `context: fork`, VS Code adds its own. A skill that depends on those extensions loses portability quietly: the file still loads in the other tool, but the tool-specific behavior is ignored with no error to signal the gap.

**What actually makes a SKILL.md portable?**

Two design decisions. The entrypoint sits at a fixed path any tool can find without configuration, which is why tools scan `.claude/skills/`, `.github/skills/`, and their user-level equivalents. And YAML frontmatter makes the metadata machine-readable, so a tool can match a skill to a task by its `description` without loading the instruction body.

**When is the standard the wrong choice?**

When nothing crosses a tool or team boundary. A single developer on a single tool gets no portability benefit, so a plain `CLAUDE.md` note or a tool-specific command costs less structure for the same result. Guidance that changes daily also fits poorly, since skill files are versioned assets and maintaining the directories slows iteration.

## Key Takeaways

- Skills are directories with a `SKILL.md` entrypoint: frontmatter metadata + markdown instructions
- The Agent Skills standard enables the same skill to work across multiple AI coding tools; confirmed implementors include Claude Code and GitHub Copilot
- Discovery order: project → user → plugin
- Skills carry domain knowledge; agent definitions reference them; commands orchestrate agents
- Community distribution: skills as git repos, installable by URL or plugin bundle

## Related

- [Progressive Disclosure for Agent Definitions](../patterns/agent-design/progressive-disclosure-agents.md)
- [Agent Definition Formats: How Tools Define Agent Behavior](agent-definition-formats.md)
- [Plugin and Extension Packaging: Distributing Agent Capabilities](plugin-packaging.md)
- [Agent Plugins: Portable Packaging With Client-Defined Trust](agent-plugins-standard.md) — the plugin format that carries `SKILL.md` folders in its `skills/` directory
- [Cross-Tool Translation: Learning from Multiple AI Assistants](../human/cross-tool-translation.md)
- [AGENTS.md: Project-Level README for AI Coding Agents](agents-md.md)
- [MCP: The Open Protocol Connecting Agents to External Tools](mcp-protocol.md)
- [OpenAPI as the Source of Truth for Agent Tool Definitions](openapi-agent-tool-spec.md)
- [Portable Agent Definitions: Full-Stack Identity as Code](portable-agent-definitions.md)
