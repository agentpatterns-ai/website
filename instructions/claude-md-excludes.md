---
title: "claudeMdExcludes: Selective Ancestor Instruction-File Exclusion"
term: "claudeMdExcludes"
description: "Use claudeMdExcludes to skip matching CLAUDE.md files in parent directories or in packages Claude visits during a session."
tags:
  - instructions
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2027-01-01
maturity: emerging
---

# claudeMdExcludes: Selective Ancestor Instruction-File Exclusion

> Use `claudeMdExcludes` to skip matching CLAUDE.md files in parent directories or in packages Claude visits during a session.

Canonical web edition: https://agentpatterns.ai/instructions/claude-md-excludes/ · CC BY 4.0

At launch, Claude Code [loads CLAUDE.md from the working directory and its parents](https://code.claude.com/docs/en/memory#how-claude-md-files-load). It skips the filesystem root when checking parents. If you start at the repository root, Claude loads package instructions [on demand](https://code.claude.com/docs/en/debug-your-config). It loads a package's CLAUDE.md when it [reads, writes, or edits another file there](https://code.claude.com/docs/en/memory#how-claude-md-files-load).

The `claudeMdExcludes` setting suppresses specific files by path or glob pattern, so they never load ([memory docs](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files)).

## The setting

`claudeMdExcludes` is an array of glob patterns matched against absolute file paths. Place it in any settings layer — managed, project, user, or local ([memory docs](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files)):

```json title=".claude/settings.local.json"
{
  "claudeMdExcludes": [
    "**/packages/admin-dashboard/**",
    "**/packages/legacy-*/**"
  ]
}
```

This skips every CLAUDE.md and `.claude/rules/*.md` file under those packages. The root CLAUDE.md and files in packages outside the patterns load normally. [Exclusions stay in effect](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) even when Claude works in a matching package.

Common pattern shapes:

| Pattern | Effect |
|---------|--------|
| `**/packages/*/CLAUDE.md` | Excludes every package's CLAUDE.md while keeping the root |
| `**/packages/web/**` | Skips [CLAUDE.md and rules files](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) under `packages/web/` |
| `/home/user/monorepo/legacy/CLAUDE.md` | Excludes one specific file by absolute path |

Patterns are matched against absolute paths, so start relative-style patterns with `**/` to match anywhere in the tree ([large-codebases docs](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files)).

## Scope merging

Arrays merge across [settings scopes](https://code.claude.com/docs/en/settings#configuration-scopes) ([memory docs](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files)). A team can commit project-level exclusions in `.claude/settings.json` while individuals append personal exclusions in `.claude/settings.local.json`. The merge is additive, so local scopes cannot remove patterns set higher up.

Put [personal exclusions](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) in `.claude/settings.local.json`. If you create the file by hand, [add it to `.gitignore`](https://code.claude.com/docs/en/settings).

## What cannot be excluded

`claudeMdExcludes` [cannot suppress managed CLAUDE.md instructions](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files). Organizations can [deploy these instructions](https://code.claude.com/docs/en/memory) through MDM, Group Policy, or the `claudeMd` key in managed settings. If you [disable all CLAUDE.md loading](https://code.claude.com/docs/en/memory) for a session, Claude skips managed CLAUDE.md content too. To change a managed rule, contact the policy owner.

## Where selective exclusion fits

Three independent levers control what reaches an agent's context in a monorepo:

| Lever | What it controls | Mechanism |
|-------|------------------|-----------|
| [Hierarchical CLAUDE.md](hierarchical-claude-md.md) | What is written per directory | Claude loads CLAUDE.md files in the [working directory and its parents](https://code.claude.com/docs/en/features-overview) at launch. It loads files in subdirectories [on demand](https://code.claude.com/docs/en/debug-your-config). |
| [Sparse-checkout worktrees](../tools/claude/sparse-paths-monorepo-isolation.md) | What is on disk in the worktree | [`worktree.sparsePaths`](https://code.claude.com/docs/en/settings-reference) uses Git sparse-checkout to check out the [listed directories and root-level files](https://code.claude.com/docs/en/large-codebases). |
| `claudeMdExcludes` | Which instructions Claude skips | Claude skips [matching CLAUDE.md and rules files](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) at startup and when it would load them [on demand](https://code.claude.com/docs/en/context-window). |

The [directory hierarchy](https://code.claude.com/docs/en/memory#how-claude-md-files-load) controls when instructions load. [Sparse checkout](https://code.claude.com/docs/en/large-codebases) controls which files exist in the worktree. Use [`claudeMdExcludes`](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files) to skip instructions without changing the tree.

## Example

A monorepo has three packages and a root CLAUDE.md. You work in `packages/api/` daily but launch Claude from the repo root because most sessions need access to root-level scripts.

```text
monorepo/
  CLAUDE.md
  packages/
    api/CLAUDE.md
    admin-dashboard/CLAUDE.md
    legacy-billing/CLAUDE.md
```

Without exclusions, Claude [loads only the root CLAUDE.md](https://code.claude.com/docs/en/memory#how-claude-md-files-load) from this tree when you start at the repository root. If Claude works only in `packages/api/`, [neither sibling's CLAUDE.md enters context](https://code.claude.com/docs/en/debug-your-config).

Commit a team baseline that excludes the legacy package (no one works there) in `.claude/settings.json`:

```json title=".claude/settings.json"
{
  "claudeMdExcludes": [
    "**/packages/legacy-*/**"
  ]
}
```

Append your personal exclusion for admin-dashboard in `.claude/settings.local.json` so teammates who do work on it keep loading it:

```json title=".claude/settings.local.json"
{
  "claudeMdExcludes": [
    "**/packages/admin-dashboard/**"
  ]
}
```

The merged exclusion list at launch contains both patterns. Claude loads the root CLAUDE.md at startup. It loads `packages/api/CLAUDE.md` when it [reads, writes, or edits another file there](https://code.claude.com/docs/en/memory#how-claude-md-files-load). [Both exclusions still apply](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) even if Claude works in `admin-dashboard` or `legacy-billing`.

## Why it works

Claude Code sends CLAUDE.md content [as a user message after the system prompt](https://code.claude.com/docs/en/memory). The text it includes shares the [conversation's context window](https://code.claude.com/docs/en/how-claude-code-works). [The Instruction Compliance Ceiling](instruction-compliance-ceiling.md) shows that aggregate instruction load — not file count — causes degradation: doubling the number of rules in scope makes the agent less likely to follow any one of them. Claude Code [skips matching files](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) when it loads instructions. Scope merging preserves a team-shared baseline while letting individuals add personal suppressions without an overwrite war.

## When this backfires

`claudeMdExcludes` is a sharp instrument. The trade-off goes the other way in these conditions:

- [Excluding `packages/admin-dashboard/`](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) keeps its instructions out of refactors that also touch `packages/api/`. For a task in one package, [start there](https://code.claude.com/docs/en/large-codebases). Claude still [loads instructions from parent directories](https://code.claude.com/docs/en/features-overview).
- Trim a long root CLAUDE.md to [fewer than 200 lines](https://code.claude.com/docs/en/memory#write-effective-instructions). Excluding a sibling saves context only if Claude would otherwise [load its instructions](https://code.claude.com/docs/en/debug-your-config).
- A matching pattern has no effect on a [managed CLAUDE.md file](https://code.claude.com/docs/en/settings-reference).
- Alice's [absolute path](https://code.claude.com/docs/en/settings-reference), `/home/alice/monorepo/legacy/CLAUDE.md`, misses Bob's checkout if he uses a different path. Use `**/`-prefixed patterns for portability across teammates and CI runners.
- Everyone who loads the project's `.claude/settings.json` inherits its exclusions. Sessions that [start in a package](https://code.claude.com/docs/en/large-codebases) do not inherit the root project settings. Personal exclusions belong in `.claude/settings.local.json`.

## Key Takeaways

- `claudeMdExcludes` skips [matching CLAUDE.md and rules files](https://code.claude.com/docs/en/large-codebases#exclude-irrelevant-claude-md-files) at startup and when Claude would load them [on demand](https://code.claude.com/docs/en/context-window).
- Patterns match absolute paths; start them with `**/` for portability.
- Arrays merge across managed, project, user, and local settings scopes — team baseline plus personal additions.
- `claudeMdExcludes` [cannot suppress managed CLAUDE.md instructions](https://code.claude.com/docs/en/settings-reference). If you [disable all CLAUDE.md loading](https://code.claude.com/docs/en/memory), Claude skips managed CLAUDE.md content too.
- The list is static. For task-by-task scoping, launch Claude from the relevant subdirectory.

## Related

- [Hierarchical CLAUDE.md](hierarchical-claude-md.md)
- [Sparse-Checkout Worktrees for Monorepo Agent Isolation](../tools/claude/sparse-paths-monorepo-isolation.md)
- [The Instruction Compliance Ceiling](instruction-compliance-ceiling.md)
- [CLAUDE.md Convention for Structuring Agent Instructions](claude-md-convention.md)
- [Project Instruction File Ecosystem](instruction-file-ecosystem.md)
- [Size Limits on Instruction Files That Load on Demand](on-demand-instruction-file-size-limit.md) — the other way a subdirectory file reaches context only in part
