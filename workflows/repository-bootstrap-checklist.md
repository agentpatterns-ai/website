---
title: "Repository Bootstrap Checklist: Wiring Agent Support"
term: "Repository Bootstrap Checklist"
description: "A sequenced checklist for wiring agent support into an existing repository — from project instructions through CI gates, built in dependency order."
tags:
  - workflows
  - agent-design
  - instructions
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: adopted
---

# Repository Bootstrap Checklist: Wiring Agent Support

> Repository bootstrapping wires agents into an existing codebase in dependency order — project instructions first, then skills, then agent definitions, commands, hooks, and CI gates.

Canonical web edition: https://agentpatterns.ai/workflows/repository-bootstrap-checklist/ · CC BY 4.0

Related lesson: [Snapshot and Roll Back](https://learn.agentpatterns.ai/workflows/snapshot-and-roll-back/) — this concept features in a hands-on lesson with quizzes.

## Why order matters

Each layer in the checklist is a dependency for the next. Instructions define what correct output looks like. Without them, agents cannot know which patterns to follow or avoid. Skills package the domain knowledge that agent definitions draw on, so an agent definition that references a missing skill quietly falls back to generic behavior. Commands invoke agents by name — in Claude Code, the Markdown files under `.claude/commands/` — so agent definitions must exist before you can wire commands. Hooks and CI gates enforce correctness criteria that only make sense once instructions have established what correct means.

Skipping ahead breaks this chain. Adding CI gates before instructions creates enforcement rules with no defined standard to enforce against. Adding hooks before skills means hooks may reject output that would have been correct with domain context in place.

## Instructions, standards, and skills (steps 1-3)

### Step 1: Project instructions file

Create `AGENTS.md` in the repository root. This file is the entry point for any agent that opens the project. It tells the agent what the repo is, how it is structured, and what conventions it must follow. The [AGENTS.md open format](https://github.com/agentsmd/agents.md) is a cross-tool convention — a dedicated, predictable place for coding-agent instructions that multiple tools read from the same file.

The `AGENTS.md` convention uses standard Markdown with any headings you need. Include at minimum:

- Project purpose and architecture overview
- Build and test commands
- Coding conventions (naming, formatting, file layout)
- Commit message format
- What agents should and should not modify

For Claude Code, the equivalent is `CLAUDE.md` at the repo root or `.claude/CLAUDE.md`. [Claude Code loads CLAUDE.md files hierarchically](https://code.claude.com/docs/en/memory#claude-md-files). You share the project file with the team through version control, and it applies to every session.

Keep the file under 200 lines. Longer files use more context window and reduce adherence. Claude Code's own documentation states that files over this threshold produce lower instruction-following rates ([source](https://code.claude.com/docs/en/memory#claude-md-files)).

### Step 2: Standards file

Create a `STANDARDS.md` (or equivalent) that captures conventions too detailed for `AGENTS.md`:

- Code style rules with examples
- Review checklist items
- Accepted patterns and anti-patterns specific to this codebase

Reference `STANDARDS.md` from `AGENTS.md` using an import or a direct mention so agents can locate it.

### Step 3: Skills for domain knowledge

Skills are Markdown files that package repeatable knowledge — domain conventions, workflows, research patterns — that agents load on demand rather than on every session.

Place skills under `.github/skills/` (Copilot convention) or `.claude/skills/` (Claude Code convention). Use one skill per topic. For example:

- `conventions.md` — naming rules, file structure decisions
- `testing.md` — how to run tests, what to test, test data setup
- `release.md` — release process, versioning rules

Skills reduce `AGENTS.md` size and improve targeting. An agent working on tests loads only the testing skill, not the full project context.

## Agent definitions, commands, hooks, and CI gates (steps 4-7)

### Step 4: Agent definitions

Define agents as named configurations that compose a role from skills. An agent definition specifies the agent's task, which skills it can access, and what tools it may use.

In Copilot, agent definitions live under `.github/agents/`. In Claude Code, you configure subagents in `.claude/agents/`. Keep each agent scoped to one task — a content agent, a review agent, a test-writing agent — rather than building a general-purpose agent that does everything.

### Step 5: Commands

Commands are user-facing pipeline triggers that orchestrate agents through a task. A command like `review-pr` or `run-tests` invokes a specific agent with specific inputs.

In Copilot, commands live under `.github/copilot-instructions.md` or as prompt files. In Claude Code, commands are Markdown files under `.claude/commands/`. Commands are the interface between the human and the agent layer, and they translate intent into structured agent invocations.

### Step 6: Hooks

Hooks run deterministic checks on agent output before it lands in the codebase. They enforce things the instruction files ask for but cannot guarantee.

Add hooks for:

- Linting — agents often produce code that passes logic checks but fails style checks
- Secret detection — agents may echo back test credentials or example tokens
- Link validation — agents writing documentation may include broken URLs
- Commit message format — verify conventional commit shape before push

In Claude Code, you configure hooks in `.claude/settings.json` under the `hooks` key. Use pre-commit hooks through Git or CI for cross-tool coverage.

### Step 7: CI gates

CI validates what hooks catch locally, plus long-running checks that hooks cannot run synchronously:

- Full test suite
- Build verification
- Agent-generated file schema validation (if agents produce structured output)

CI gates create a trust boundary: output that passes CI is safe to merge whether or not a human reviewed every line.

## Minimum viable agent infrastructure

Start here before adding anything else:

1. `AGENTS.md` with build commands and key conventions
2. One skill covering the domain knowledge agents need most
3. A pre-commit hook that runs the linter

One instruction file and one skill is more useful on day one than a full framework that takes a week to build.

## When this order does not apply

The checklist assumes a greenfield setup — starting from a repo with no agent infrastructure. Several conditions change the calculus:

- Existing CI already in place: most repos already have CI before agents arrive. Do not remove or delay CI to match the checklist sequence. Instead, add instructions (Step 1) and point agents at the existing CI workflow rather than treating Step 7 as future work.
- Small teams or solo projects: the full seven-step sequence is too much for a one-person project. Steps 2, 4, and 5 (standards file, agent definitions, commands) are optional until the project grows enough to need them. Jumping straight from instructions to hooks is defensible.
- Tool-specific adoption: if you are onboarding only one tool, for example Claude Code, skip the `.github/`-convention steps entirely. The Copilot-specific paths for skills and agent definitions do not matter until Copilot is also in scope.

## When this backfires

The instructions-first sequence has a strong steelman against it. Instructions are advisory and hooks are deterministic, so for teams whose main failure mode is non-compliance with written rules, inverting the order — hooks and CI gates first, instructions last — may work better. The sequence above can backfire under three specific conditions:

- Compliance is the bottleneck, not context. If your agents already produce structurally sound output but fail review for repeatable, mechanically detectable reasons (formatting, secrets, broken links), spending the first sprint writing `AGENTS.md` adds latency without addressing the failure. Add the relevant hooks first; the documentation can follow. Claude Code's own documentation makes this contrast explicit: instruction files are "context, not enforced configuration," whereas hooks "execute as shell commands at fixed lifecycle events and apply regardless of what Claude decides to do" ([source](https://code.claude.com/docs/en/memory#troubleshoot-memory-issues)).
- The instruction file grows beyond its useful window. The instructions-first sequence creates an incentive to put every standard into `AGENTS.md` because that is the layer being built. ETH Zurich's evaluation — spanning SWE-bench tasks with LLM-generated context files plus CTXbench, a set of 138 issues drawn from 12 repositories with developer-committed context files — found that context files did not significantly improve task success rates and increased inference cost by over 20% on average ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988v3)). An `AGENTS.md` that grows past the size the model can actually attend to adds cost without a significant gain.
- CI already exists and works. Teams adopting agents into a mature repo already have linters, type checks, and test gates. Treating Step 7 as future work is wasted motion. In that environment the right sequence is "point agents at the existing CI" first, then add domain context where the agent demonstrably needs it.

The order above assumes a greenfield repository where context is genuinely missing. Where enforcement is the missing piece, walk the sequence backwards.

## Bootstrap sequence

```mermaid
graph TD
    A[AGENTS.md] --> B[STANDARDS.md]
    B --> C[Skills]
    C --> D[Agent Definitions]
    D --> E[Commands]
    E --> F[Hooks]
    F --> G[CI Gates]
```

## Example

The following shows a minimal but complete bootstrap for a TypeScript project, covering Steps 1, 3, and 6 from the checklist above.

`AGENTS.md` (Step 1 — project instructions file):

```markdown
# Project: payments-service

## Architecture
TypeScript monorepo. Services under `src/services/`, shared types under `src/types/`.

## Commands
- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint`

## Conventions
- camelCase for variables and functions, PascalCase for types and classes
- All commits must follow Conventional Commits: `feat:`, `fix:`, `chore:`, etc.
- Do not modify `src/types/generated/` — these files are auto-generated
```

`.claude/skills/testing.md` (Step 3 — one skill covering the most-needed domain knowledge):

```markdown
# Testing Skill

Use Vitest for unit tests. Test files live alongside source files as `*.test.ts`.
Run a single test file: `npx vitest run src/services/payments.test.ts`
Mock external HTTP calls with `vi.mock('../http-client')`.
Do not use `describe` blocks for single-assertion tests.
```

`.claude/settings.json` (Step 6 — pre-commit lint hook):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint -- --max-warnings 0"
          }
        ]
      }
    ]
  }
}
```

This is the minimum viable agent infrastructure described above. Add agent definitions (Step 4), commands (Step 5), and CI gates (Step 7) only after agents are producing useful output through the instruction file and skill.

## Key Takeaways

- Add project instructions before anything else — agents without context produce output without context
- Skills reduce instruction file bloat by loading domain knowledge on demand
- Hooks provide deterministic enforcement where instructions only provide guidance
- Start with one instruction file, one skill, and one hook — not the full stack

## Related

- [Agent Environment Bootstrapping](agent-environment-bootstrapping.md)
- [Getting Started: Setting Up Your Instruction File](../instructions/getting-started-instruction-files.md)
- [Architecting a Central Repo for Shared Agent Standards](central-repo-shared-agent-standards.md)
- [Codebase Readiness for Agents](../patterns/agent-design/codebase-readiness.md)
- [Headless Claude in CI](headless-claude-ci.md)
- [Lay the Architectural Foundation by Hand Before Delegating to Agents](architectural-foundation-first.md)
- [Skeleton Projects as Agent Scaffolding](skeleton-projects-as-scaffolding.md)
- [Team Onboarding for AI Agent Workflows](team-onboarding.md)
