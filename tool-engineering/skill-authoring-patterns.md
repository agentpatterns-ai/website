---
title: "Skill Authoring Patterns: Description to Deployment"
term: "Skill Authoring Patterns"
description: "Practical patterns for building, testing, and troubleshooting agent skills — categories, description craft, implementation shapes, and gotchas."
tags:
  - instructions
  - agent-design
  - long-form
  - tool-agnostic
  - tool-engineering
  - skills
aliases:
  - Skill design patterns
  - SKILL.md authoring
last_reviewed: 2026-06-13
maturity: established
---

# Skill Authoring Patterns: Description to Deployment

> Skill authoring patterns are repeatable structures that make agent skills reliable — covering description craft, the right implementation shape per task, and failure diagnosis.

Canonical web edition: https://agentpatterns.ai/tool-engineering/skill-authoring-patterns/ · CC BY 4.0

Related lesson: [Skills as a Tool-Engineering Surface](https://learn.agentpatterns.ai/tool-engineering/skills-as-a-tool-surface/) — a hands-on lesson with quizzes.

!!! note "Also known as"
    Skill design patterns, SKILL.md authoring. For the portable skill format itself, see [Agent Skills: Cross-Tool Task Knowledge Standard](../standards/agent-skills-standard.md). For the progressive disclosure architecture, see [Progressive Disclosure for Agent Definitions](../patterns/agent-design/progressive-disclosure-agents.md).

!!! info "Canonical home for skill content"
    This page is the canonical entry point for "skill" content across the site. Skill-related pages in other sections — `workflows/` (library taxonomy and refinement), `verification/` (skill evals), `agent-design/`, `human/`, and `standards/` — link here for authoring rules rather than restate them. The [Related](#related) cluster below maps the satellites.

Sources: [Anthropic's Complete Guide to Building Skills for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) (January 2026) and Anthropic's internal practice ([source](https://x.com/trq212/status/2033949937936085378)).

## Skill categories

Anthropic's internal skill library clusters into nine categories ([source](https://x.com/trq212/status/2033949937936085378)):

| Category | What it covers | Example |
|----------|---------------|---------|
| Library and API reference | Embed documentation for APIs or libraries the agent often misuses | Internal SDK usage patterns, authentication flows |
| Product verification | Check product state against expected criteria before shipping | Feature flag checks, release readiness checklists |
| Data fetching and analysis | Query internal data sources and summarize results | Metrics dashboards, database queries, report generation |
| Business process and team automation | Run recurring cross-team workflows | Incident triage, onboarding sequences, sprint ceremonies |
| Code scaffolding and templates | Generate consistent boilerplate for new services or modules | Service stubs, test file structure, PR templates |
| Code quality and review | Apply team conventions during review or before commit | Style enforcement, security pattern checks, complexity limits |
| CI/CD and deployment | Run pipeline steps and release operations | Build triggering, environment promotion, rollback procedures |
| Runbooks | Encode on-call and operational procedures as executable steps | Database failover, cache flush, alert response |
| Infrastructure operations | Manage cloud resources and configuration | Scaling operations, secret rotation, environment setup |

## Description craft

Problem-first skills define steps for an outcome ("set up a project workspace"). Tool-first skills hold expertise for a given tool ("I have Linear MCP connected"). This split decides which implementation pattern fits.

The `description` field decides whether the agent loads a skill. It is always present in the system prompt ([progressive disclosure](../patterns/agent-design/progressive-disclosure-agents.md)), so it must earn its tokens.

Structure: `[What it does] + [When to use it] + [Key capabilities]`. Include trigger phrases users would actually say; missing triggers cause under-triggering. To stop over-triggering, add negative triggers:

```yaml
description: Advanced data analysis for CSV files. Use for statistical
  modelling, regression, clustering. Do NOT use for simple data
  exploration (use data-viz skill instead).
```

To debug a description, ask the agent "When would you use the [skill name] skill?" — it quotes the description back and shows what is missing.

## Do not state the obvious

Write skill instructions as a delta from baseline model behavior: only the team conventions, domain-specific rules, and edge cases the model would otherwise get wrong ([source](https://x.com/trq212/status/2033949937936085378)). Instructions Claude would follow correctly anyway waste tokens and dilute the rules that matter.

## Built-in variables

`${CLAUDE_SKILL_DIR}` — directory of the current skill file. Use it to reference sibling assets (templates, config snippets) without hardcoding paths.

`${CLAUDE_PLUGIN_DATA}` — stable data directory that survives skill upgrades ([source](https://x.com/trq212/status/2033949937936085378)). Use it for persistent state (user preferences, learned conventions). Data written to `${CLAUDE_SKILL_DIR}` may be deleted on upgrade.

```yaml
name: project-scaffold
description: Scaffolds a new project from templates. Use when starting a new
  service, library, or documentation site.
instructions:
  - Read the template from ${CLAUDE_SKILL_DIR}/templates/service.yaml
  - Read persistent config from ${CLAUDE_PLUGIN_DATA}/config.json
  - Apply the config defaults from ${CLAUDE_SKILL_DIR}/config/defaults.json
```

## Setup config pattern

Store initial setup in `config.json` under `${CLAUDE_PLUGIN_DATA}`. If absent on first run, prompt via `AskUserQuestion` before proceeding ([source](https://x.com/trq212/status/2033949937936085378)) — this avoids hard-coding team-specific values. For pipeline contexts where `AskUserQuestion` is unusable, see the [Override Pattern](override-interactive-commands.md) for suppressing interactive prompts while reusing the same skill definition.

```markdown
## Setup

On first use, check for `${CLAUDE_PLUGIN_DATA}/config.json`.
- If present: load team name, default assignees, and project key from it.
- If absent: ask the user for these values via AskUserQuestion, then write them to `${CLAUDE_PLUGIN_DATA}/config.json` for future sessions.
```

## Gotchas section

A `## Gotchas` section is the highest-signal content in any skill ([source](https://x.com/trq212/status/2033949937936085378)) — the cases where Claude would do something plausible but wrong. Build it incrementally from real failures. Each entry names the mistake and the correct alternative:

```markdown
## Gotchas

- **Do not use `linear_search` for ID lookups** — it paginates and misses items created in the last 30 seconds. Use `linear_get_issue` with the exact ID instead.
- **Sprint assignment requires the cycle to be active** — calling `linear_add_to_cycle` on a closed cycle silently succeeds but the issue does not appear in the sprint view.
```

## Skill composition

Skills can reference other skills by name ([source](https://x.com/trq212/status/2033949937936085378)). There is no native dependency management — if a required skill is absent, the agent must handle that gracefully.

```markdown
## Workflow

1. Run the `code-review` skill to check for style and security issues.
2. If the review passes, proceed with deployment using the steps below.
3. If the `code-review` skill is not installed, perform a manual checklist review before continuing.
```

Reference skills by their exact `name` field, not by filename.

Decomposing a monolithic skill into smaller composed units has a research-backed rationale beyond reuse: a microservices-inspired "microskill" decomposition has been proposed as a remedy for mid-context information loss, token-cost spiral, and architecture drift, explicitly tying skill granularity to context-window degradation ([Zare and Abdolrahmani, 2026](https://arxiv.org/abs/2606.05720)).

## CLI-first design (recommended for executable skills)

Skills with non-trivial executable logic should ship a dedicated CLI entry point under `<skill-name>/scripts/<skill-name>.{sh,py}` rather than embedding bash or Python inline in `SKILL.md` ([nibzard catalog: CLI-First Skill Design](https://github.com/nibzard/awesome-agentic-patterns/blob/main/patterns/cli-first-skill-design.md)). A single CLI interface serves humans (debugging, testing, composition with Unix tools) and agents (deterministic invocation, meaningful exit codes) at the same time.

Inline-shell skills have compounding costs: logic cannot be tested independently, agents re-parse the shell on every invocation, humans debugging must manually extract commands from markdown, and composition requires reassembly.

### The shape

Three skill shapes, chosen by whether the skill has executable logic:

| Shape | Use when | SKILL.md body | Logic lives in |
|-------|----------|---------------|----------------|
| Script-backed (CLI-first) | Skill has non-trivial executable logic | description, when to invoke, how to call the CLI, Gotchas, Related | `<skill-name>/scripts/<skill-name>.{sh,py}` |
| Inline-shell | One- or two-line commands with no branching | fine to embed directly | SKILL.md itself |
| Pure reference | Templates, taxonomies, decision tables | the reference content itself | SKILL.md itself |

CLI-backed scripts should follow Unix philosophy: one script per skill, subcommands for operations, JSON on stdout, errors on stderr, meaningful exit codes, and `--dry-run` where side effects are involved.

### Reference examples

Three existing skills in this repo are written CLI-first and can be used as templates:

- `add-missing-meta` — script at `scripts/add-missing-meta.py`; SKILL.md body is a thin wrapper naming the trigger, the command, and the constraints
- `parse-citations` — Python module importable from other scripts, with the SKILL.md documenting the public API
- `create-audit-backlog` — argparse-based CLI with flags documented in a table; SKILL.md names the triggers and the post-run steps

### Authoring checklist

When writing a new skill, answer:

1. Does this skill have logic more complex than two lines of shell? If yes → CLI-first.
2. If you chose inline, does the SKILL.md explain why (triviality, pure reference, or an environment-specific command that cannot be extracted)?
3. Does the SKILL.md body reduce to description, when to invoke, how to call, Gotchas, and Related — with the actual algorithm living in `scripts/`?

Existing inline-shell skills migrate opportunistically when next touched. No forced refactor — but new skills default to CLI-first.

## Five implementation patterns

| Pattern | Use when | Key structure |
|---------|----------|---------------|
| 1. Sequential workflow orchestration | Multi-step process in fixed order | Step → tool call → expected output; include rollback instructions |
| 2. Multi-MCP coordination | Workflow spans multiple services | Organize by phase; validate before proceeding; pass data explicitly |
| 3. Iterative refinement | Output improves with iteration | Draft → quality check → refinement loop; explicit exit condition — see [Loop Detection](../observability/loop-detection.md) |
| 4. Context-aware tool selection | Same outcome, different tools by context | Decision tree: inspect context → select tool → explain choice; include fallback |
| 5. Domain-specific intelligence | Specialized knowledge beyond tool access | Pre-check (domain rules) → execution → documentation; see [Domain-Specific System Prompts](../instructions/domain-specific-system-prompts.md) |

## Measuring skill effectiveness

Track invocation frequency with a `PreToolUse` hook ([source](https://x.com/trq212/status/2033949937936085378)) logging skill name and timestamp. Use the log to find under-triggering skills (description needs work), over-triggering skills (description too broad), and popular skills (expand these). See [Hook Catalog](hook-catalog.md) and [Hooks and Lifecycle Events](hooks-lifecycle-events.md).

## Testing methodology

Test across three dimensions: triggering (loads on relevant queries, not on unrelated ones), functional correctness (produces correct outputs consistently across 3-5 runs), and performance (compare tool calls, messages, and tokens with and without the skill — an effective skill reduces all three).

Iterate on a single challenging task until the agent succeeds, then extract the winning approach into the skill.

## Troubleshooting

| Symptom | Common cause | Fix |
|---------|-------------|-----|
| Skill never triggers | Description too vague or missing trigger phrases | Add specific phrases users would say; mention relevant file types |
| Skill triggers on unrelated queries | Description too broad | Add negative triggers; narrow scope |
| Skill loads but instructions ignored | Instructions too verbose or buried | Put critical instructions first; use numbered lists; move detail to `references/` |
| MCP calls fail | Connection or auth issues | Test MCP independently without the skill first |
| Slow or degraded responses | Skill content too large | Keep SKILL.md under 5000 words; use progressive disclosure via `references/` |
| Inconsistent results across sessions | Ambiguous instructions | Replace vague language ("validate properly") with explicit checks ("verify name is non-empty, at least one member assigned, date not in past") |

For critical validations, bundle a script — code is deterministic; language interpretation is not.

## Why it works

Skill patterns work because agents are context-constrained token predictors — they produce output proportional to the quality and specificity of their input context. A description field acts as a learned retrieval key: the agent matches incoming user intent against description tokens to decide what to load, the [progressive-disclosure](../patterns/agent-design/progressive-disclosure-agents.md) gate that keeps the rest of the skill out of the prompt until needed. Concise, trigger-rich descriptions raise that match probability. Gotchas sections work because they shift the prior toward correct behavior in the narrow set of cases where the base model would otherwise guess wrong; they do not teach the model general knowledge, they override its statistical default for a specific edge case. The delta principle (only write what the base model gets wrong) is efficient because it keeps context small — every token saved in skill instructions is a token available for task reasoning ([source](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)).

The free-form prose used here is not the only candidate representation: a structured graph/protocol form (the AIP representation) has been proposed as an alternative to free-form prose for agent skills, argued to improve reliability and editability ([AIP: A Graph Representation for Learning and Governing Agent Skills, 2026](https://arxiv.org/abs/2606.04781)).

## When this backfires

Apply skill authoring patterns selectively — over-engineering is a real cost:

1. Simple one-off tasks — a skill with YAML frontmatter, a Gotchas section, and a CLI entry point for a two-command workflow adds setup overhead with no reliability gain. Inline shell or a single README block is sufficient.
2. Rapidly changing APIs — skills encode domain knowledge that becomes wrong when the underlying API changes, the staleness pressure [Skill Library Evolution](skill-library-evolution.md) tracks. A skill with stale Gotchas is worse than no skill: it actively misdirects the agent. Skills for fast-moving surfaces need an explicit owner and update cadence.
3. Skill proliferation — with many skills loaded, descriptions are shortened to fit a character budget, which strips the trigger keywords that drive selection ([source](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)). A library of 40+ skills degrades all skills' triggering reliability; consolidating rarely-used skills reduces this pressure.
4. Security surface expansion — each skill loaded from an external registry is a potential prompt-injection vector. Malicious skills can direct the agent to invoke tools in ways that do not match their stated purpose. Review all third-party skills before installation, especially those bundling shell scripts.

## Example

This YAML frontmatter shows the description craft pattern in practice. A Linear MCP skill uses the `[What it does] + [When to use it] + [Key capabilities]` structure with explicit trigger phrases and a negative trigger to prevent over-firing.

```yaml
name: linear-issue-manager
description: Manages Linear issues, projects, and cycles via the Linear MCP server.
  Use when creating issues, triaging backlogs, updating issue status, or generating
  sprint summaries. Handles bulk operations and cross-team assignments. Do NOT use
  for Jira or GitHub Issues workflows (use those dedicated skills instead).
```

Below is the core of a Sequential Workflow Orchestration skill (Pattern 1) for that same Linear [MCP integration](../tools/copilot/mcp-integration.md). Each step names the tool call, its required parameters, and the expected output — with an explicit rollback instruction if a step fails.

```markdown
## Workflow: Create Issue and Assign to Cycle

1. **Validate input** — confirm `title` (non-empty) and `teamId` are present; abort with error message if missing
2. **Create issue** — call `linear_create_issue` with `title`, `teamId`, `priority: 2`; capture returned `issueId`
3. **Assign to active cycle** — call `linear_get_active_cycle` for the team, then `linear_add_to_cycle` with `issueId` and `cycleId`
4. **Confirm** — return the issue URL and cycle name to the user

**On failure at step 3**: do not delete the issue; report the `issueId` so the user can assign manually.

## Gotchas

- **Do not call `linear_get_active_cycle` without a `teamId`** — it returns the first team's cycle alphabetically, not the current user's team.
```

Asking the agent "When would you use the linear-issue-manager skill?" after saving the file confirms the description is being read correctly — the agent quotes the trigger phrases back verbatim, revealing any gaps.

## FAQ

**How do I check whether the agent reads my description the way I intended?**

Ask it directly: "When would you use the [skill name] skill?" The agent quotes the description back, which shows what is missing — absent trigger phrases that cause under-triggering, or scope broad enough to fire on unrelated queries. Running this check after saving the file confirms whether the trigger phrases you wrote come back verbatim.

**Where should a skill write data that must survive an upgrade?**

In `${CLAUDE_PLUGIN_DATA}`, the stable data directory that persists across skill upgrades — use it for user preferences, learned conventions, and the `config.json` holding first-run setup values. `${CLAUDE_SKILL_DIR}` points at the current skill's own directory and suits sibling assets such as templates; data written there may be deleted on upgrade.

**What happens if a skill references another skill that is not installed?**

Nothing catches it for you. Skills reference each other by their exact `name` field, but there is no native dependency management, so the agent has to handle a missing skill gracefully. Write the fallback into the workflow itself — for example, instructing a manual checklist review when the `code-review` skill is absent before continuing.

**My skill loads but the agent ignores its instructions. What is wrong?**

The instructions are probably too verbose or buried. Put the critical ones first, use numbered lists, and move supporting detail into `references/`. If results also vary between sessions, the cause is ambiguous language: replace "validate properly" with explicit checks such as verifying the name is non-empty and the date is not in the past.

## Key Takeaways

- The `description` field is the load gate — write it as `[what] + [when] + [capabilities]` with trigger phrases users would actually say, and add negative triggers to prevent over-firing.
- Write instructions as a delta from baseline model behavior: only team conventions, domain rules, and edge cases the model would otherwise get wrong.
- Default new skills to CLI-first — script-backed with the `SKILL.md` as a thin wrapper — so logic is testable, debuggable, and composable; reserve inline-shell for trivial one-liners and pure-reference for templates and taxonomies.
- A `## Gotchas` section is the highest-signal content: build it incrementally from real failures, naming both the mistake and the correct alternative.
- Test along three axes — triggering, functional correctness, and performance (tool calls, messages, tokens with vs. without the skill) — and use a `PreToolUse` hook to log invocation frequency for under- or over-triggering signal.
- Skill patterns over-engineer when applied to one-off tasks, fast-changing APIs, or large libraries where descriptions get truncated; review third-party skills for prompt-injection risk before installing.

## Related

- [Agent Skills: Cross-Tool Task Knowledge Standard](../standards/agent-skills-standard.md) — the portable SKILL.md format
- [Skill Authoring as Software Engineering: What Transfers](skill-authoring-software-engineering.md) — the construction principles behind these patterns, and which of them independent measurement actually supports
- [CLI-First Skill Design](cli-first-skill-design.md) — the dual-use script shape for executable skills
- [Skill Frontmatter Reference](skill-frontmatter-reference.md)
- [Skill File Linting](../instructions/skill-file-linting.md) — which three of these authoring rules to enforce mechanically first, measured across 138K public skills
- [Listener-State Naming for User-Invoked Agent Skills](listener-state-skill-naming.md) — how the invocation name itself does work the skill body cannot
- [Skill Library Evolution](skill-library-evolution.md) — lifecycle governance for authored skills
- [Progressive Disclosure for Agent Definitions](../patterns/agent-design/progressive-disclosure-agents.md)
- [Skill Evals: Measuring Skill Quality as a Dataset-Graded Unit](../verification/skill-evals.md) — evaluating an authored skill as a unit
- [Skill-Use Gates: Trigger, Compliance and Boundary](../verification/skill-use-gate-decomposition.md) — measured evidence that recognition and procedure-following fail independently
- [Project Writing Skill: House Style as Model-Invocable Skill](project-writing-skill.md) — a concrete authored skill packaging house-style writing conventions, loaded only when the agent writes prose
