---
title: "Agent-Driven Greenfield Product Development from Scratch"
description: "Build a new product agent-first: define skills and AGENTS.md, decompose work to context-window-safe tasks, and execute with human review at PR boundaries."
term: "Agent-Driven Greenfield Product Development"
aliases:
  - Greenfield Agent Bootstrap
  - Bootstrapping an Agent-Driven Project
tags:
  - workflows
  - agent-design
  - human-factors
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: emerging
---

# Agent-Driven Greenfield Product Development

> Build a new product agent-first: define skills and instructions, decompose work to context-safe tasks, and execute through agent loops reviewed at PR boundaries.

Canonical web edition: https://agentpatterns.ai/workflows/agent-driven-greenfield/ · CC BY 4.0

## Why greenfield is different

Most agent workflows assume an existing codebase. Greenfield projects offer a different opportunity. You design the project structure, conventions, and workflow around agent collaboration from the start, rather than retrofitting it.

In a greenfield agent-first project, the agent topology is the architecture. The agents you define, the skills they carry, and the boundaries between them shape how the codebase is structured. This mirrors the way team structure shapes system architecture ([Conway's Law](https://en.wikipedia.org/wiki/Conway%27s_law)).

## The workflow

```mermaid
graph TD
    A[Define agent roles and skills] --> B[Create AGENTS.md and standards]
    B --> C[Shape epics interactively with agent]
    C --> D[Decompose to context-safe tasks]
    D --> E[Execute via agent loops]
    E --> F[Review at PR boundaries]
    F --> G{Quality signal?}
    G -->|Good| H[Merge and continue]
    G -->|Poor| I[Refine task granularity or agent definitions]
    I --> D
```

### Phase 1: define agents before code

!!! warning "Deprecated in Claude 5.x"
    Anthropic now advises against fixed sub-agent roles ([Overall guidance](https://claude.dev/blog/unhobbling-agent-harnesses/#overall-guidance)), because a single agent using skills often outperformed a pre-defined team of specialists ([Mis-calibrated sub-agents](https://claude.dev/blog/unhobbling-agent-harnesses/#mis-calibrated-sub-agents)).

Start by identifying what agents will do, not what code they will produce. Map discrete task types to [agent definitions](../patterns/agent-design/agent-first-software-design.md):

- Which agent handles feature implementation?
- Which agent handles tests?
- Which agent handles documentation?
- Which agent reviews output?

Each role maps to a separate agent definition with the scoped tools, specific instructions, and bounded context of a single-purpose [agent harness](../patterns/agent-design/agent-harness.md).

Write AGENTS.md, standards files, and skill definitions before writing a single line of product code. These files serve as both human documentation and agent instructions. The [AGENTS.md standard](https://agents.md) gives the format for expressing project-level context.

### Phase 2: shape epics interactively

Use an agent interactively to break product requirements into epics. The agent surfaces questions, trade-offs, and dependencies that a solo developer might miss or defer.

Example prompt:

```text
I want to build a CLI tool that manages Kubernetes deployments
with rollback support. Help me break this into epics.
For each epic, identify dependencies on other epics,
the key technical decisions, and acceptance criteria.
```

Capture decisions and trade-offs as [issue comments](../patterns/agent-design/agent-memory-patterns.md), not just in conversation history. Conversation history is ephemeral. Issue comments persist and seed future agent sessions with context about why you made each decision.

### Phase 3: recursive decomposition to context-safe tasks

Break epics down until each work item fits within an agent's effective context window. The [context window dumb zone](../context-engineering/context-window-dumb-zone.md) sets the constraint. Output quality drops beyond a model-specific token threshold, and tasks that push into that zone produce unreliable results.

A task is agent-safe when:

- It touches a bounded set of files (typically 3–5)
- The full context of those files plus instructions fits within the model's effective context range — see [context window dumb zone](../context-engineering/context-window-dumb-zone.md) for per-model thresholds
- Success criteria can be verified without understanding the entire system
- The task has no ambiguous dependencies on concurrent work

If a task fails this test, break it down further. A feature that requires reading 20 files to understand is not one agent task. It is four or five.

### Phase 4: execute through agent loops

Point agents at backlog items in a continuous loop. Each cycle follows the [Ralph Wiggum Loop](../loop-engineering/ralph-wiggum-loop.md) pattern: read state from disk, complete a bounded task, write results, restart with fresh context.

For parallel execution, assign independent tasks to separate agent sessions using [worktree isolation](worktree-isolation.md). Each session works on its own branch without file conflicts. The developer's role shifts from writing code to [making decisions and reviewing PRs](parallel-agent-sessions.md).

```text
# Session 1: implements user auth
claude -w auth-feature

# Session 2: implements data models
claude -w data-models

# Session 3: implements API endpoints
claude -w api-endpoints
```

### Phase 5: feedback integration

Agent output quality is a signal about your decomposition and instructions, not just about agent capability. When output quality drops:

- Tasks too large: agent output degrades toward the end of implementation. [Decompose further](../context-engineering/context-window-dumb-zone.md).
- Tasks too vague: agent makes wrong assumptions. Add explicit acceptance criteria and reference files.
- Missing context: agent reinvents patterns that exist elsewhere in the codebase. Add references to AGENTS.md pointing to example implementations.
- Wrong patterns: agent follows conventions that differ from your intent. Add or refine standards files.

Treat each quality issue as a signal to improve the infrastructure (agent definitions, task templates, standards) rather than just fixing the output.

## Design issue templates as agent intake forms

GitHub issue templates (or equivalent) define the structured input agents receive. Design them to capture what agents actually need:

- Problem statement with enough context to start research
- Acceptance criteria phrased as verifiable outcomes
- Labels that route issues to the correct agent role
- References section — known sources relevant to the task

Issue templates that are human-friendly but agent-hostile force a translation step. Templates that capture structured context remove that step and reduce misinterpretation.

## Dog-food the pipeline

Use the pipeline you just built to build the project itself. This is the most effective validation step. If agents cannot use the pipeline to produce project content, the pipeline has problems you should fix before adding complexity — the [repository bootstrap checklist](repository-bootstrap-checklist.md) is the minimum that has to work first.

For a code project, use the pipeline to generate the initial scaffold. For a documentation project, generate the first content pages using the content agents. Issues that surface during dog-fooding reveal gaps in standards, missing skills, or unclear pipeline stage definitions. Dog-fooding also produces the pipeline's first real history: commit logs that show agent behavior under the actual conventions.

## Minimum viable agent project

Before adding commands, multiple agents, or CI gates, a project needs:

1. `AGENTS.md` — project purpose, conventions, what agents should and should not do
2. One standards file referenced from AGENTS.md
3. One agent definition for the first task type
4. One pipeline command that invokes that agent
5. A pre-commit hook or CI check that validates output format

This is enough to produce validated output from day one. Add complexity only when the minimum proves insufficient.

## Greenfield vs brownfield agent integration

| Dimension | Greenfield (this workflow) | Brownfield (adding agents to existing code) |
|-----------|---------------------------|---------------------------------------------|
| Starting point | Agent definitions and standards | Existing codebase and conventions |
| Architecture driver | Agent topology shapes code structure | Code structure constrains agent roles |
| Convention source | Written before code exists | Extracted from existing patterns |
| Primary challenge | Getting decomposition right | Getting context loading right |
| Key reference | This page | [Repository Bootstrap Checklist](repository-bootstrap-checklist.md) |

## When this backfires

The agent-first greenfield approach is worse than conventional development in several specific conditions:

- Domain uncertainty outweighs delivery speed. Agent topology commits early to a division of responsibilities. If you are still discovering the product's domain model, those role boundaries will likely be wrong and force rework of AGENTS.md, standards, and agent definitions rather than code alone.
- Comprehensive AGENTS.md files hurt more than help. Recent research evaluating repository-level context files found that LLM-generated AGENTS.md files did not significantly change task success compared with no context at all (−0.5% on SWE-bench Lite, −2% on CTXbench), while increasing inference cost by over 20% and adding 2–4 extra steps per task; developer-written files gave a 2.4% gain that was not statistically significant ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988v3)). Write only non-inferable tooling, commands, and constraints, not architectural overviews the agent can reconstruct.
- The team is still learning the codebase patterns. Agent-first workflows shift humans toward reviewing PRs rather than writing code. On a greenfield project with no existing conventions, that review loop becomes the primary source of architectural learning — and newcomers lose the manual coding experience that traditionally builds foundational skills and intuition ([Rao, 2026](https://www.cio.com/article/4120168/is-ai-eradicating-the-junior-developer.html)).
- Decomposition cost exceeds implementation cost. For very small projects (a single service, a CLI with fewer than ~10 commands), the overhead of defining agents, writing standards, and authoring issue templates outweighs the benefit. A solo developer writing the code directly often ships faster.
- Acceptance criteria cannot be mechanically verified. [Agent loops](../loop-engineering/ralph-wiggum-loop.md) depend on verifiable success signals. Research prototypes, UX-heavy frontends, and code whose quality is judged subjectively produce weak feedback and push quality work back onto human review at every iteration.
- Model or tool capabilities are in flux. The topology you pick encodes today's context windows, tool budgets, and reliability; if any of those shift substantially, an elaborate agent layout must be reworked, while a thin codebase with minimal agent scaffolding absorbs the change more easily.

If several of these conditions apply, start with a thin agent stack — one agent, one standards file, one command — and grow it only when the minimum proves insufficient, or retrofit agent support into a code-first repo in dependency order via the [Repository Bootstrap Checklist](repository-bootstrap-checklist.md).

## Example

A team builds a Kubernetes deployment CLI with rollback support using the agent-first greenfield workflow.

Step 1 — define agents. Before writing code, the team creates three agent definitions: `implement` (feature code), `test` (test suites), and `review` (PR review). Each agent has scoped tools and a standards file reference. They write `AGENTS.md` describing project conventions: Go modules, Cobra CLI framework, table-driven tests.

Step 2 — shape epics. An interactive agent session breaks the product into four epics: CLI scaffold, deployment commands, rollback logic, and status reporting. The team captures each epic's trade-offs and dependencies as GitHub issue comments.

Step 3 — decompose to context-safe tasks. The "deployment commands" epic splits into five tasks: `deploy create` subcommand, Kubernetes client wrapper, deployment status polling, configuration validation, and integration test harness. Each task touches 3–4 files and stays well within the model's effective context range.

Step 4 — execute in parallel.

```text
claude -w deploy-create    # implements deploy create subcommand
claude -w k8s-client       # implements Kubernetes client wrapper
claude -w deploy-status    # implements status polling
```

Each session reads `AGENTS.md`, picks up its assigned issue, and produces a PR. The developer reviews PRs, not code-in-progress.

Step 5 — iterate on infrastructure. The first round of PRs reveals that the `implement` agent reinvents error handling patterns. The team adds an `errors.go` reference to the standards file. Later tasks produce consistent error handling without per-task instructions.

## Key Takeaways

- In greenfield projects, define skills and AGENTS.md before writing product code; see the Claude 5.x notice under Phase 1 before fixing agent roles in advance
- Shape epics interactively with agents and persist decisions in issue comments, not conversation history
- Decompose tasks until each fits within the model's effective context range — the [dumb zone](../context-engineering/context-window-dumb-zone.md) makes oversized tasks unreliable
- Execute through [fresh-context loops](../loop-engineering/loop-strategy-spectrum.md) with human review at PR boundaries, not mid-implementation
- Treat agent output quality as feedback on your decomposition and instructions, not just agent capability
- Design issue templates as agent intake forms — capture structured context, not just human-readable descriptions
- Dog-food the pipeline immediately; issues surface faster under real use than inspection
- Start with the minimum viable stack (AGENTS.md, one standards file, one agent, one command, one hook); add complexity only when the minimum proves insufficient

## Related

- [Repository Bootstrap Checklist](repository-bootstrap-checklist.md)
- [Lay the Architectural Foundation by Hand Before Delegating to Agents](architectural-foundation-first.md)
- [Agent-First Software Design](../patterns/agent-design/agent-first-software-design.md)
- [The Ralph Wiggum Loop](../loop-engineering/ralph-wiggum-loop.md)
- [Parallel Agent Sessions](parallel-agent-sessions.md)
- [Context Window Management: The Dumb Zone](../context-engineering/context-window-dumb-zone.md)
- [Skeleton Projects as Agent Scaffolding](skeleton-projects-as-scaffolding.md)
