---
title: "Prompt File Libraries for Reusable Agent Instructions"
term: "Prompt File Libraries"
description: "Version-controlled prompt templates invoked on demand via slash commands, reducing variation and embedding real project file context into repeatable agent workflows."
tags:
  - instructions
  - tool-agnostic
aliases:
  - "prompt templates"
  - "reusable prompts"
last_reviewed: 2026-06-13
maturity: established
---

# Prompt File Libraries

> Store reusable, parameterized prompt templates as version-controlled files that team members invoke on demand, reducing prompt variation and embedding file-based context into repeatable workflows.

Canonical web edition: https://agentpatterns.ai/instructions/prompt-file-libraries/ · CC BY 4.0

## The concept

Prompt files are Markdown files (`.prompt.md`) stored in a repository. They encode repeatable agent tasks: generating tests, reviewing code, creating components, or migrating patterns. Unlike always-on repository instructions, you invoke them by hand. They sit in the task-specific, on-demand layer of the instruction hierarchy.

The value is standardization. Five developers writing their own "add unit tests" prompt produce five different results. A shared prompt file with embedded file references and structured conventions produces consistent output across the team.

## Anatomy of a prompt file

In GitHub Copilot, prompt files live in `.github/prompts/` and use YAML frontmatter plus Markdown body content ([VS Code: Prompt Files](https://code.visualstudio.com/docs/copilot/customization/prompt-files)).

```markdown
---
description: "Generate unit tests following project conventions"
name: "unit-tests"
argument-hint: "Describe the module to test"
agent: "agent"
model: "o4-mini"
tools:
  - "githubRepo"
  - "codebase"
---

Follow the testing conventions in `../../docs/testing.md`.

Use the patterns established in `../../tests/example.test.ts`.

Generate tests for the specified module using Arrange-Act-Assert pattern.
Ensure coverage of edge cases and error paths.
```

### Frontmatter fields

| Field | Purpose |
|-------|---------|
| `description` | Brief explanation shown in slash command picker |
| `name` | Display name after typing `/` (defaults to filename) |
| `argument-hint` | Guidance text shown in chat input |
| `agent` | Execution mode: `ask`, `agent`, `plan`, or a custom agent name |
| `model` | Override the current model selection |
| `tools` | Array of available tools; overrides agent defaults |

Source: [VS Code Prompt Files documentation](https://code.visualstudio.com/docs/copilot/customization/prompt-files)

### File references

Prompt files embed workspace context through two mechanisms:

- Markdown links: `[label](../../relative/path)` inject the referenced file's content
- Hash references: `#file:../../relative/path` are an alternative syntax for the same purpose

File references are the feature that sets prompt files apart. They ground a generic prompt in the project's actual schemas, conventions, and examples. A test-generation prompt that references real test files produces output matching the team's patterns rather than the model's defaults.

### Variable substitution

Prompts support dynamic values ([VS Code: Prompt Files](https://code.visualstudio.com/docs/copilot/customization/prompt-files)):

| Variable | Resolves to |
|----------|-------------|
| `${selection}` | Current editor selection |
| `${input:name:placeholder}` | User-provided value at invocation |

## Where prompt files fit in the instruction hierarchy

Copilot uses three instruction layers, each with different scoping and activation ([GitHub Docs: Custom Instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)):

| Layer | File | Activation | Scope |
|-------|------|------------|-------|
| Repository-wide | `.github/copilot-instructions.md` | Automatic on every request | Global conventions |
| Path-specific | `.github/instructions/*.instructions.md` | Automatic when file path matches glob | Domain-specific rules |
| Task-specific | `.github/prompts/*.prompt.md` | Manual invocation via `/` command | On-demand workflows |

Applicable layers combine rather than replace each other. When you invoke a prompt file, it receives repository-wide instructions, matching path-specific instructions, and the prompt file content together. Because the repository-wide file loads on every request regardless of task, GitHub's own generation guidance caps it at two pages of instructions ([GitHub Docs: Custom Instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)) — the same discipline prompt files avoid needing, since they only load when invoked.

### Tool priority resolution

When a prompt file specifies `tools` in frontmatter, the resolution order is: prompt file tools > referenced agent tools > default agent tools ([VS Code: Prompt Files](https://code.visualstudio.com/docs/copilot/customization/prompt-files)).

## Cross-tool equivalents

| Tool | Mechanism | Location | Invocation |
|------|-----------|----------|------------|
| GitHub Copilot | Prompt files (`.prompt.md`) | `.github/prompts/` | `/` slash commands |
| Claude Code | Skills (`SKILL.md`) | `.claude/skills/<name>/` | `/` slash commands |
| Cursor | Project Rules | `.cursor/rules/` | Auto-apply or glob-matched |

Claude Code Skills follow the [Agent Skills open standard](https://agentskills.io) — see [Agent Skills: Cross-Tool Task Knowledge Standard](../standards/agent-skills-standard.md). They support `$ARGUMENTS` substitution, subagent execution via `context: fork`, and dynamic shell injection.

Cursor Rules activate based on context via glob-pattern scoping, offering 4 rule types (Always Apply, Apply Intelligently, Apply to Specific Files, Apply Manually) and a documented ceiling of 500 lines per rule file ([Cursor: Rules](https://cursor.com/docs/context/rules)). Unlike prompt files, you do not invoke them by hand.

## Library organization

Organize prompt files by workflow stage or domain:

```
.github/prompts/
  generate-tests.prompt.md
  review-pr.prompt.md
  add-api-endpoint.prompt.md
  migrate-to-async.prompt.md
  create-component.prompt.md
```

Each file references the relevant project artifacts — test conventions, API schemas, component templates — giving the agent tight, grounded context instead of broad codebase scanning.

## Example

A backend team maintains a prompt file for scaffolding new API endpoints:

```markdown
# .github/prompts/add-api-endpoint.prompt.md
---
description: "Scaffold a new REST endpoint with validation, tests, and OpenAPI spec"
name: "add-endpoint"
argument-hint: "Resource name (e.g., 'invoices')"
agent: "agent"
tools:
  - "codebase"
---

Follow the routing conventions in `../../src/routes/README.md`.

Use the validation patterns from `../../src/middleware/validation.ts`.

Match the test structure in `../../tests/routes/users.test.ts`.

For the given resource:
1. Create the route handler in `src/routes/`
2. Add request/response validation schemas
3. Generate integration tests covering happy path and 400/404/409 error cases
4. Update the OpenAPI spec in `docs/openapi.yaml`
```

A developer invokes `/add-endpoint` in Copilot Chat, enters "invoices" as the argument, and receives scaffolded code that follows the team's existing routing, validation, and test patterns — because the prompt file references those real project files rather than relying on the model's generic knowledge.

## When this backfires

Prompt file libraries degrade in several predictable conditions:

- Stale file references: embedded paths to test examples, schemas, or convention docs go silently wrong when the source files are renamed, moved, or updated, leaving the prompt to generate output from outdated context.
- Single-workspace scope: files in `.github/prompts/` apply only to that workspace, so teams sharing conventions across repos must copy and synchronize, reintroducing the variation the library was meant to solve.
- Silent tool unavailability: tools declared in `tools:` frontmatter that are not installed or authorized at invocation are ignored without warning, producing different results with no signal that capabilities are missing.
- Overhead on small teams: PR-driven creation and review adds process, so for teams under three developers or with infrequent task repetition, the overhead exceeds the consistency benefit of inline prompting.

## Key Takeaways

- Prompt files are manually-invoked, version-controlled task templates — the on-demand layer beneath always-on repository-wide and path-specific instructions
- Embedded file references (`[label](path)` or `#file:path`) are the differentiating feature: they ground a generic prompt in the project's real schemas, conventions, and examples
- A shared prompt file replaces five developers' five different ad-hoc prompts with one consistent, reviewable workflow
- Tool resolution is prompt-file `tools` > referenced agent tools > default agent tools, and applicable instruction layers combine rather than replace each other
- Stale file references and single-workspace scope are the main failure modes — embedded paths break silently when source files move

## Related

- [Instruction File Ecosystem](instruction-file-ecosystem.md)
- [Shared Context Bundle Registry for Agent Teams](shared-context-bundle-registry.md)
- [Layered Instruction Scopes](layered-instruction-scopes.md)
- [Prompt Governance via PRs](prompt-governance-via-pr.md)
- [Specification as Prompt](specification-as-prompt.md)
- [Custom Agents and Skills (Copilot)](../tools/copilot/custom-agents-skills.md)
- [GitHub Copilot App Slash Commands and What They Change](../tools/copilot/slash-commands-copilot-app.md)
- [Example-Driven vs Rule-Driven Instructions](example-driven-vs-rule-driven-instructions.md)
- [@import Composition Pattern](import-composition-pattern.md)
- [Prompt Transpilation: Instructions as Build Artifacts](prompt-transpilation.md)
- [Standards as Agent Instructions](standards-as-agent-instructions.md)
