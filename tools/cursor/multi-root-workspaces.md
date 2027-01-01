---
title: "Cursor Multi-Root Workspaces for Cross-Repo Agent Edits"
description: "Cursor multi-root workspaces let one agent edit several repositories in the same session. Use one when a schema change affects both the frontend and backend."
tags:
  - cursor
  - workflows
aliases:
  - cursor multi-root workspaces
  - cursor cross-repo agent edits
applies_to: "cursor@3.x"
last_reviewed: 2026-08-08
status: current
---

# Cursor Multi-Root Workspaces

> A multi-root workspace gives one agent session several repository folders, for edits whose intent crosses repo boundaries.

Canonical web edition: https://agentpatterns.ai/tools/cursor/multi-root-workspaces/ · CC BY 4.0

Cursor 3.2 (2026-04-24) added multi-root workspaces to the Agents Window: one agent session targets a reusable workspace of multiple folders "without retargeting the agent every time it moves between repos" ([Cursor changelog 3.2](https://cursor.com/changelog/04-24-26)). The same release shipped `/multitask` async subagents and revised worktrees, though worktrees and cloud agents are currently disabled inside multi-root sessions (see below).

The mechanism is inherited from VS Code: a `.code-workspace` file lists folder roots and the editor treats them as one window with folder-scoped settings ([VS Code multi-root workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces)). Cursor 3.2 lifts that surface to the agent.

## When should I use Cursor multi-root workspaces?

Choose a Cursor multi-root workspace when one agent needs to edit several repositories in the same session. For example, changing `Order.id` from `int` to `UUID` affects the shared schema, backend, and frontend. Use the scope of the change to choose between one session and separate sessions.

| Use multi-root when | Use per-repo sessions when |
|---|---|
| Change spans 2+ repos and cannot be sequenced | Change is contained to one repo |
| Repos share schemas/types/contracts being edited together | Repos are coupled only by deployment |
| Review wants one coherent diff narrative | Reviewers prefer narrow per-repo PRs |

Cross-repo review is a separate surface from the cross-repo edit. OpenAI's Codex added "Review changes across repositories" on 2026-07-30, one view of the diffs from every repo in a multi-folder project ([Codex changelog](https://developers.openai.com/codex/changelog/#codex-2026-07-30-app)).

For narrow work inside one service of a monorepo, the opposite isolation usually wins — see [Sparse-Checkout Worktrees for Monorepo Agent Isolation](../claude/sparse-paths-monorepo-isolation.md).

## Instruction-file scoping across roots

Cursor's rule precedence is Team Rules, then Project Rules, then User Rules. `AGENTS.md` files in subdirectories "are automatically applied" when working in those areas ([Cursor docs — Rules](https://cursor.com/docs/context/rules)). The published docs do not specify how Project Rules from each root combine inside a multi-root session. They say only that nested AGENTS.md activate when the agent works in their subtree.

So anything that must always apply belongs at workspace scope (User Rules or workspace-level config), not in a single root's `.cursor/rules`. Root-specific build, lint, and framework conventions belong in that root's `AGENTS.md`, so they activate only when the agent edits inside that root.

```mermaid
graph TD
    U[User Rules] --> S[Multi-root session]
    P1[Repo A .cursor/rules + AGENTS.md] --> S
    P2[Repo B .cursor/rules + AGENTS.md] --> S
    P3[Repo C AGENTS.md] --> S
    S --> E[Agent edit loop]
```

## Settings and variable precedence

Multi-root inherits VS Code semantics. Settings precedence is folder, then workspace, then user. Only resource (file or folder) settings apply at folder level. UI and editor settings collapse to workspace or user scope ([VS Code multi-root workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces)). Folder-scoped settings that do not qualify show grayed out in the Settings editor.

Per-folder paths in tasks and launch configs need explicit qualification with `${workspaceFolder:FolderName}`. Bare `${workspaceFolder}` resolves against whichever folder is active. This is a frequent source of "ran the test in the wrong repo" failures.

## Composition with worktrees and multitask

The 3.2 release ships three features that nominally compose: multi-root (one session, N folders), worktrees ([Cursor docs](https://cursor.com/docs/configuration/worktrees)), and `/multitask` async subagents ([Cursor changelog 3.2](https://cursor.com/changelog/04-24-26)).

One current limitation cuts that short: worktree and cloud-agent surfaces are disabled inside multi-root workspaces. Cursor shows a "Disabled in multi-root workspaces" tooltip on Cloud Agents. An open request asks for sub-workspace selection so they can target one root inside a multi-root session ([Cursor forum](https://forum.cursor.com/t/support-worktree-and-cloud-features-in-multi-root-workspaces-with-sub-workspace-selection/154911)). A separate report covers SIGSEGV crashes on source-control actions in multi-root worktree windows ([Cursor forum](https://forum.cursor.com/t/sigsegv-crash-on-source-control-actions-broken-git-ui-state-when-cursor-worktree-window-is-open-multi-root-workspace-3-machines/161315)).

So composition is partial. `/multitask` fans steps across the roots in one session, but you have to arrange worktree isolation per subagent outside the multi-root session by opening a single-root window for the worktree. See [Cursor /multitask](multitask-subagents.md) and [Cursor 3 Agents Window](agents-window.md).

## When multi-root backfires

- Filename and symbol collisions: two repos with `auth.py`, `User`, or `package.json` force per-retrieval disambiguation, and multi-root inflates the collision surface
- Asymmetric build and test commands: Cursor's published rule precedence does not specify how Project Rules from each root combine inside one session ([Cursor docs — Rules](https://cursor.com/docs/context/rules)), so drift between root tooling lands on the agent
- Single-repo work inside a monorepo: per [sparse-paths monorepo isolation](../claude/sparse-paths-monorepo-isolation.md), narrow service refactors benefit from less surface, not more
- Sensitive credential boundaries: a session reading both a credential-bearing repo and an open-source repo widens the blast radius, and VS Code's per-folder settings cover only resource settings ([VS Code multi-root workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces)), so per-folder credential isolation is not a built-in guarantee
- Mixed VCS or read-only mounts: multi-root assumes each folder is a usable checkout, so mixed Git or Hg checkouts and read-only mounts break the symmetry the workspace presents

If most apply, prefer per-repo agent sessions coordinated through PRs, or a single root with [orchestrator-worker](../../patterns/multi-agent/orchestrator-worker.md) handoffs.

## Multi-root vs adjacent patterns

| Approach | When it fits |
|---|---|
| Multi-root workspace | Cross-repo edits sharing one semantic intent |
| [Sparse-paths worktree](../claude/sparse-paths-monorepo-isolation.md) | One service inside a monorepo — restrict, don't expand |
| [Orchestrator-worker](../../patterns/multi-agent/orchestrator-worker.md) | Per-repo agents with a coordinator; narrow per-PR diffs |
| Monorepo migration | Repos are constantly co-edited and deployment absorbs the merge |
| [Central repo for shared standards](../../workflows/central-repo-shared-agent-standards.md) | Cross-repo concern is *standards drift*, not co-editing |

## Example

A `.code-workspace` file targeting three repos for a coordinated `Order.id` migration:

```json
{
  "folders": [
    { "name": "frontend", "path": "../shop-frontend" },
    { "name": "backend",  "path": "../shop-backend" },
    { "name": "schema",   "path": "../shop-shared-schema" }
  ]
}
```

Open in Cursor, attach the Agents Window session to the workspace, and run a single prompt:

> Rename `Order.id` from `int` to `UUID` across all three folders. Update the schema package first, then the backend (regenerate types), then the frontend.

Folder roots are explicit (`frontend`, `backend`, `schema`), so the agent can address them by name. Each root's `AGENTS.md` still sets root-specific build and test commands — `pnpm build` in `frontend`, `uv run pytest` in `backend`, `pnpm changeset` in `schema` — without the session retargeting.

## Key Takeaways

- Multi-root workspaces in Cursor 3.2 give one agent session N folder roots — useful when a change shares one semantic intent across repos
- The mechanism is inherited from VS Code: `.code-workspace` files, folder/workspace/user settings precedence, only resource settings at folder level
- Per-root `AGENTS.md` activates when the agent works in that subtree; cross-root rule combination is not specified in Cursor's published docs — keep workspace-wide rules at User scope
- The pattern backfires for narrow per-repo work, asymmetric tooling, or when credential boundaries matter — prefer per-repo sessions, sparse paths, or orchestrator-worker
- Multi-root composes with `/worktree` (per-task isolation) and `/multitask` (async subagents) from the same release

## Related

- [Cursor 3 Agents Window](agents-window.md)
- [Cursor /multitask](multitask-subagents.md)
- [Cursor Self-Hosted Cloud Agents](self-hosted-cloud-agents.md)
- [Sparse-Checkout Worktrees for Monorepo Agent Isolation](../claude/sparse-paths-monorepo-isolation.md)
- [Architecting a Central Repo for Shared Agent Standards](../../workflows/central-repo-shared-agent-standards.md)
- [Encode Project Conventions in Distributed AGENTS.md Files](../../instructions/agents-md-distributed-conventions.md)
- [Orchestrator-Worker](../../patterns/multi-agent/orchestrator-worker.md)
