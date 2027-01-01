---
title: "Plan Files as Resumable Artifacts"
description: "Committed plan files externalize agent state across sessions — a qualified pattern that pays for multi-session, recurring, or cross-functional work and backfires without a supersession discipline."
term: "Plan Files"
tags:
  - context-engineering
  - workflows
  - human-factors
  - tool-agnostic
  - frameworks
last_reviewed: 2026-08-20
maturity: established
---

# Plan Files as Resumable Artifacts

> A plan committed to the repo is a resumable, version-controlled artifact that pays for multi-session, recurring, or cross-functional work, and backfires without a supersession discipline.

Canonical web edition: https://agentpatterns.ai/frameworks/team-os/plan-files-resumable-artifacts/ · CC BY 4.0

## What a persisted plan file is

A persisted plan lives in the repo at a stable path, tracked in git. It is the mutable companion to the [frozen spec](../../instructions/frozen-spec-file.md): the spec fixes goals and done-when, the plan tracks approach and progress. Claude Code's in-session plan mode defaults `plansDirectory` to `~/.claude/plans`, outside the repo ([Claude Code settings](https://code.claude.com/docs/en/settings)). Committing the plan turns session memory into a team-visible hand-off.

## When it pays

The pattern is qualified. Treat these as prerequisites:

- Multi-session work. The plan [externalizes state](../../patterns/agent-design/externalization-in-llm-agents.md) the context window cannot retain ([Anthropic harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
- Recurring workflows with template value. Stulberg reports that reusing plan files lets the next run "start at 80% done" ([Aakash x Stulberg](https://www.news.aakashg.com/p/claude-code-team-os)).
- Cross-functional review. When a PM, designer, or domain expert must approve the approach, the plan PR is the review surface ([Stulberg podcast transcript](https://www.aakashg.com/hannah-stulberg-podcast/)).

Outside these conditions, a disposable in-session plan is cheaper.

## Three canonical shapes

No single convention has won. Three are in active use:

- Ralph single-root. One `IMPLEMENTATION_PLAN.md` at the repo root, one task per iteration, one commit per update. The author "throws it out often", so durability is not the goal ([Huntley on Ralph](https://ghuntley.com/ralph/); [how-to-ralph-wiggum](https://github.com/ghuntley/how-to-ralph-wiggum)).
- Codex `.agent/PLANS.md`. Referenced from `AGENTS.md`, with the invariant that "it should always be possible to restart from only the ExecPlan." The plan is "fully self-contained": progress, decision log, surprises, and outcomes ([Codex cookbook](https://developers.openai.com/cookbook/articles/codex_exec_plans)). OpenAI's cookbook publishes one worked layout of this shape: `AGENTS.md`, `GOALS.md`, `PLANS.md`, and `PROMPTS.md` at the repo root. A `harness/build/` directory holds one file per development phase, and a `context/` directory collects the context record each phase writes as it runs ([Iterating development workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex)).
- Manus tripartite. Split across `task_plan.md`, `findings.md`, and `progress.md`. Rewriting the todo list ["recites objectives into the end of the context"](../../context-engineering/goal-recitation.md), so the plan doubles as attention bias ([Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus); [planning-with-files](https://github.com/OthmanAdi/planning-with-files)).

Pick by team size: Ralph for solo iteration, Codex for long-horizon runs, Manus for phase and findings separation.

## Resumption mechanic

The next session reads the plan as context. It does not reconstruct reasoning. Anthropic frames resumption as "engineers working in shifts, where each new engineer arrives with no memory of what happened on the previous shift": read the git log and progress files, then pick the highest-priority unfinished feature ([Anthropic harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). In Claude Code, accepting a plan auto-names the session from its content, which ties `claude --resume <name>` to the artifact ([common workflows](https://code.claude.com/docs/en/common-workflows)). The filesystem persists across sessions; the context window does not ([planning-with-files](https://github.com/OthmanAdi/planning-with-files)).

## The supersession discipline

Persistence without invalidation is actively harmful. Claude Code issue [#13740](https://github.com/anthropics/claude-code/issues/13740) reports plan mode "repeatedly displaying stale plans" instead of fresh analysis, and Cursor generates [dozens of `.plan.md` snapshots per plan](https://forum.cursor.com/t/plan-mode-creates-many-plan-md-snapshots-in-home-user-cursor-plans-for-a-single-plan-2-2-36-linux/146772). Make supersession first-class:

- Archive completed plans under a dated path; do not leave them active.
- Use `supersedes:` / `superseded-by:` frontmatter for a machine-readable chain.
- Add a CI staleness check that fails when a plan references missing code paths.
- Treat drift as a pager event. Prassanna's "chain-of-thought that was correct at turn ten becomes actively misleading at turn sixty" applies to persisted plans ([Agent Drift](https://prassanna.io/blog/agent-drift/)).

The tooling will not do this for you. OpenAI's Codex cookbook notes that only `AGENTS.md` is recognized by Codex, and the rest of its file layout is convention ([Iterating development workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex)). Files Codex ignores go stale silently, so archiving stays a team habit.

## When not to use

- Single-session work inside one context window. The PR round-trip is pure latency, so regenerate per task instead.
- Teams without an invalidation discipline. The plan becomes a retrieval hazard, because outdated context creates mismatches the agent may rationalize rather than surface ([Tacnode](https://tacnode.io/post/your-ai-agents-are-spinning-their-wheels)).
- High-churn exploratory sessions. A speculative plan written before investigation is always wrong.
- Regulated domains. A committed plan is a discoverable record. In legal, HR, or finance it may surface pre-decisional reasoning the team did not intend to preserve.

## Example

A Codex-shape plan at `.agent/PLANS.md`, referenced from `AGENTS.md`:

```markdown
# Plan: Migrate auth to OIDC

## Goals (frozen — see SPEC.json)
- Replace password auth with Auth0 OIDC on /login and /signup.
- Preserve existing session cookies during rollout.

## Phases
- [x] Phase 1: Add Auth0 provider, feature-flagged off.
- [ ] Phase 2: Dual-write sessions from OIDC callback.
- [ ] Phase 3: Flip flag for 10% of traffic, monitor error budget.

## Decision Log
- 2026-04-09: Chose Auth0 over Cognito — existing SSO contract.
- 2026-04-11: Kept legacy cookie name to avoid client churn.

## Surprises
- `/api/v1/me` implicitly depended on the password hash in the session blob.

## Next Action
Implement Phase 2 callback handler in `auth/oidc.ts`.
```

The self-contained invariant holds: a fresh session can resume from this file alone.

## Key Takeaways

- The persisted plan is a mutable, version-controlled artifact — the companion to the frozen spec, not a replacement for in-session plan mode.
- The pattern pays for multi-session, recurring, or cross-functional work and costs negative value for single-session or undisciplined teams.
- Pick a shape (Ralph, Codex, or Manus) by team size and review surface; none has won.
- Supersession discipline is non-negotiable — stale plans are more dangerous than missing ones.

## Related

- [Plan mode as a knowledge artifact](plan-mode-knowledge-artifacts.md) — the posture half of the pair; this page is the persisted artifact
- [Plan mode](../../tools/claude/plan-mode.md) — the in-session thinking posture
- [Plan-first loop](../../workflows/plan-first-loop.md) — the general workflow the artifact is written into
- [Frozen spec file](../../instructions/frozen-spec-file.md) — the immutable sibling that fixes goals and done-when
- [Trajectory logging and progress files](../../observability/trajectory-logging-progress-files.md) — the status companion read on resumption
- [Context compression strategies](../../context-engineering/context-compression-strategies.md) — what the plan file survives
- [Natural-Language Git](natural-language-git.md) — how non-engineers submit changes for pull request review
- [Team OS](index.md) — the framework this module composes into
