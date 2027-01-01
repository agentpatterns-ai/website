---
title: "Read and Write Boundaries Ship as Settings Keys"
term: "Declared Write Boundary"
description: "Two Claude Code settings keys make the file tools refuse reads or writes outside the working directories. Shell commands follow different rules under each key."
tags:
  - agent-design
  - claude
  - security
  - arxiv
aliases:
  - blockWritesOutsideWorkingDirectories
  - declared write boundary
  - write fence with no prompt
applies_to: "claude-code@2.1.314"
last_reviewed: 2026-11-03
maturity: emerging
status: current
---

# Read and Write Boundaries Ship as Settings Keys

> Two settings keys make Claude Code's file tools refuse reads or writes outside the working directories, in every permission mode.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/write-boundary-as-setting/ · CC BY 4.0

Both sides of the working-directory boundary are settings keys. `permissions.blockReadsOutsideWorkingDirectories` covers reads by Claude's file tools and requires Claude Code v2.1.257 or later ([settings reference](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)). Claude Code 2.1.314, released October 30, 2026, "Added `permissions.blockWritesOutsideWorkingDirectories`: Write, Edit and NotebookEdit refuse paths outside the working directories in every permission mode" ([changelog](https://code.claude.com/docs/en/changelog#2-1-314)). The phrase "in every permission mode" is the half that matters: `acceptEdits`, auto mode, and `bypassPermissions` do not relax the refusal.

## The write key documents what the read key does

Both keys have a full [settings reference](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories) entry, and the write entry answers the same four operator questions. The table is from the reference as checked on 2026-11-03; the changelog line states none of it.

| Question | Read key | Write key |
|---|---|---|
| Default | "unset, so reads outside the working directories follow your [permission mode]" | "unset, so writes outside the working directories follow your [permission mode]"; the block is also on while Claude Code can't read the `permissions` object in managed settings |
| Scope | "A `true` in any file applies, so a repository can turn the block on for itself but can't lift yours" | The same sentence, plus: in a cloud session Claude Code "might not apply the key, because the file tools run in a container that is itself the boundary" |
| Carve-outs | "Files Claude Code itself needs stay readable, such as your skills, plugins, rules, agents, commands" | "Some of Claude Code's own files stay writable, such as plan files, the scratchpad, a background session's `tmp` directory, and `.md` files in this project's auto memory" |
| Added directories | `--add-dir`, `/add-dir`, and `additionalDirectories` from user or managed settings count; repository settings do not | The same route lets a write through; a directory that only repository settings add stays refused |

Claude Code refuses writes to its own settings files whatever you add, "because a settings file can lift the block", and it refuses an `isolation: worktree` subagent's edits when that worktree sits outside the working directories ([settings reference](https://code.claude.com/docs/en/settings-reference#what-the-write-block-refuses-and-what-stays-writable)).

From Claude Code 2.1.339, auto mode by default does not ask first when the read key is unset, network paths aside: "In auto mode, Claude reads files outside your working directories without a prompt by default, apart from files on network paths" ([Permission modes](https://code.claude.com/docs/en/permission-modes#first-read-outside-the-working-directories)). That release removed the [one-time question](one-shot-permission-answers.md) auto mode asked before its first such read, and the key "still blocks such reads" ([changelog](https://code.claude.com/docs/en/changelog#2-1-339)).

## Where the fence stops

The release names Write, Edit and NotebookEdit. It does not name Bash, and Claude Code's file rules already reach only part of what a shell command does. Claude Code's redirection rules, which predate this key, already check a `> file` target: "the check covers your `Edit` allow and deny rules, [protected paths], and the [working directories]". Nothing checks a subprocess. The rules do not apply "to arbitrary subprocesses that read or write files indirectly, like a Python or Node script that opens files itself. For OS-level enforcement that blocks all processes from accessing a path, [enable the sandbox]" ([Configure permissions](https://code.claude.com/docs/en/permissions#file-permission-rules)).

A one-line Python script still writes wherever the process can reach. The documented filesystem fence is the sandbox, whose write default is "The working directory, a per-user temp directory, and [directories you've added]", with protected paths staying write-denied ([Sandboxing](https://code.claude.com/docs/en/sandboxing)). The write key has its own exemptions (plan files, the scratchpad), but it exempts no general temp directory.

The read key reaches further into the shell. While it is on and a command reads outside the working directories, "recognized file-reading Bash commands prompt even in auto mode and `bypassPermissions` mode" ([Permission modes](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)). With sandboxing on, sandboxed commands also lose read access to your home directory and the other roots that hold user files, such as `/home` and `/mnt`, apart from the paths Claude Code re-opens, such as the working directories. That coverage drops when `sandbox.filesystem.disabled` turns filesystem isolation off, when `allowManagedReadPathsOnly` is set, or when the start directory's path contains a glob character ([settings reference](https://code.claude.com/docs/en/settings-reference#sandboxed-commands-under-the-block)).

## Why it works

Reversibility sets the risk tier, and a tier can be declared before any call is made. Iyer and Suresh Babu rank tool risk from a rubric of "reversibility, external observability, and value transfer", reserving their top tier for tools "that are irreversible, externally observable, or value-transferring" ([Iyer and Suresh Babu, 2026](https://arxiv.org/abs/2606.13884v1)). They put that label in the tool contract rather than at the moment of the call: "The taxonomy is part of the tool contract and is the unit a reviewer audits." A write outside the tree sits in the top tier under that rubric, and a settings key is where a contract field lives.

Their evidence is synthetic and they say so: "The benchmark is synthetic and deterministically mocked; it isolates exposure behavior but does not capture real API failures, latency, or ambiguous observations." Take the rubric and none of the figures. They also say per-tool tiers miss risk that is "sequence-dependent".

## When this backfires

- Your own tooling writes outside the tree. The scratchpad is exempt, so scratch files do not trip the key. A cache, an artifact directory, or a subagent worktree outside the working directories is not exempt.
- A team reads the write key as a filesystem boundary. A build script, a formatter, or any subprocess that opens a file itself sits outside the file-rule system, which is why the docs point at the sandbox for that case.
- A CI or headless run that must write past the checkout. "In every permission mode" means `bypassPermissions` will not rescue it, and no prompt means no per-call override. Add the directory in user or managed settings, or the run fails.
- A repository tries to arm the block for its own contributors. A `true` in any file applies, so this works for the repository. The reverse fails: a repository cannot add a directory that lifts the block for itself. In a cloud session the key may not apply at all.

## Example

A reviewer hardening an unattended runner wants writes confined to the checkout. Two settings do different halves of that job:

```json
{
  "permissions": {
    "blockWritesOutsideWorkingDirectories": true
  },
  "sandbox": {
    "enabled": true
  }
}
```

The first refuses Write, Edit and NotebookEdit past the boundary in every mode. The second is what stops a subprocess, and it is not on already: "The sandbox is off by default" ([Sandboxing](https://code.claude.com/docs/en/sandboxing)). Drop either and a channel stays open, and the channel the first one misses is the one a build script uses. Where legitimate writes genuinely cross the boundary, add that one directory instead of removing the key. The reference says to run `/add-dir <directory>`, pass `--add-dir`, or list it under `additionalDirectories` in user or managed settings, and that "No allow rule lets Claude's file tools through either block" ([settings reference](https://code.claude.com/docs/en/settings-reference#let-one-directory-through-the-read-or-write-block)).

## Key Takeaways

- Setting the write key buys three tools in every permission mode. It buys nothing against a subprocess that opens a file itself, so pair it with the sandbox.
- From Claude Code 2.1.339, an unset read key leaves auto mode reading past the boundary without a prompt by default, network paths aside. Set it where Claude's file tools must refuse those reads.
- Scratchpad writes pass without any directory added. For other legitimate external writes, add the directory in user or managed settings; repository settings cannot lift the block.
- Quote the read key's documented behavior as the read key's and the write key's as the write key's. The two entries now match on default, scope, and added directories, but their carve-outs differ.

## Related

- [One-Shot Permission Answers for Out-of-Directory Reads](one-shot-permission-answers.md) — archived history of auto mode's question before an outside read, removed in 2.1.339
- [Out-of-Workspace Writes as the Agent Backup Trigger](out-of-workspace-backup-trigger.md) — the same predicate used to fire a backup rather than to refuse the call
- [Judging a Write by Its Spelled Path (Spelled-Path Scope)](../anti-patterns/spelled-path-permission-scope.md) — why a path-string check and the filesystem can disagree about where a write lands
- [Dual-Boundary Sandboxing: Filesystem and Network Isolation](../../security/dual-boundary-sandboxing.md) — the OS-level enforcement this key defers to for subprocess writes
- [Deny-Fallback Permissions for Unattended Agent Runs](deny-fallback-unattended-permissions.md) — what decides a call on a host where no prompt can be answered
- [One-Way Settings: Keys With a Fixed Write Direction](../../security/one-way-settings.md) — the sibling Claude Code settings pattern: a key that accepts writes in one direction only
