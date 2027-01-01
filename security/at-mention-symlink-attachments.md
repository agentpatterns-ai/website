---
title: "Claude Code @-Mentions of Symlinks That Leave the Project"
description: "Claude Code 2.1.354 leaves some symlinks that lead outside the project out of @-mentions. Two messages carry two remedies, and an allow rule has limits."
tags:
  - security
  - claude
aliases:
  - symlink to a likely secret
  - symlink is broken or leaves the project
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-30
maturity: emerging
---

# Claude Code @-Mentions of Symlinks That Leave the Project

> Claude Code leaves some symlinks that lead outside the project out of `@`-mentions, and the remedy depends on the message.

Canonical web edition: https://agentpatterns.ai/security/at-mention-symlink-attachments/ · CC BY 4.0

Read the message before you add a permission rule. The error reference gives an allow rule for the likely-secret message and a different remedy for the broken-or-outside one. The rule also does not get Claude's file tools through the outside-directory read block.

The [2.1.354 changelog entry](https://code.claude.com/docs/en/changelog#2-1-354) reads: "Changed @-mentions to leave out some symlinks that lead outside the project; to attach one, add a `Read` allow rule for the file that it leads to". It says "some" and does not say which.

## Match the message to the remedy

The [error reference](https://code.claude.com/docs/en/errors#find-your-error) lists what to do for two symlink messages after an `@` mention:

| Message | Documented remedy |
|---|---|
| `not read: symlink to a likely secret` | "If you want Claude to read the file that the symlink points to, add a `Read` allow rule for that file, then mention the symlink again." |
| `not read: symlink is broken or leaves the project` | "If the symlink is broken, repair it. Otherwise, ask Claude to read the file that it points to." |

The reference does not define "likely secret". The [permissions page](https://code.claude.com/docs/en/permissions#symlinks) shows a third line, `not read: could not be examined`, for when Claude Code could not work out where the path leads, for example because of a symlink loop.

## Write the rule for the target

Decide first whether Claude should read that file. [Allow rules](https://code.claude.com/docs/en/permissions#manage-permissions) "let Claude Code use the specified tool without manual approval", so the rule also approves later reads of that file. If you only need a few non-secret lines, paste them into the prompt and add no rule.

Write an absolute target with `//`, or with `~/` for a file under your home directory. The [path pattern rules](https://code.claude.com/docs/en/permissions#how-path-patterns-match) state: "A pattern like `/Users/alice/file` isn't an absolute path. The single leading slash anchors at the settings source, not the filesystem root. Use `//Users/alice/file` for absolute paths."

For tool reads, the [symlink rules](https://code.claude.com/docs/en/permissions#symlinks) say allow rules "apply only when both the requested path and the file it resolves to match". That section does not say how this combines with the error reference's rule for the target. Mention the link again and check what comes back.

## Find outward links before you mention them

This Bash loop prints each symlink under the current directory that resolves outside it. It uses GNU `realpath -m`.

```bash
root=$(realpath .)
find . -type l -print0 | while IFS= read -r -d '' link; do
  target=$(realpath -m -- "$link")
  case "$target" in
    "$root"/*|"$root") ;;
    *) printf '%s -> %s\n' "$link" "$target" ;;
  esac
done
```

The changelog says "some", so treat the list as candidates to review.

## Why it works

A symlink can give a file outside the project a name inside it. A check on the typed name alone would judge the wrong location. Anthropic gives no reason in the changelog entry, so this account is an inference. It matches how tool reads through a symlink work, where the permission check ["covers two paths: the one Claude requested and the file it resolves to"](https://code.claude.com/docs/en/permissions#symlinks).

Your `PreToolUse` hooks "don't run when Claude Code includes a file you reference with `@`, because it makes no tool call" ([common workflows](https://code.claude.com/docs/en/common-workflows#reference-files-and-directories)).

## When this backfires

- The outside-directory read block is on. [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) makes Claude's file tools refuse reads outside your working directories, and no allow rule gets them through. Attachments from refused paths are [left out too](https://code.claude.com/docs/en/permissions#symlinks). The documented way to reach an outside directory is to add it as a working directory.
- You treat the omission as a read boundary. For a working link under the second message, the documented remedy is to ask Claude to read the file.
- You expect a `Read` deny rule to be airtight. It matches the [named path or the resolved one](https://code.claude.com/docs/en/permissions#symlinks), but Claude applies it on a best-effort basis, and some Bash commands can still read a denied file. The [permissions page](https://code.claude.com/docs/en/permissions#read-and-edit) says: "To add operating system limits on sandboxed shell commands, enable the sandbox and turn off the unsandboxed retry." It also says [the sandbox](https://code.claude.com/docs/en/permissions#how-permissions-interact-with-sandboxing) "isn't a security boundary".
- A repository brings its own allow rules. Claude Code applies allow rules from a project's `.claude/settings.json` after you [accept the workspace trust dialog](https://code.claude.com/docs/en/permissions#project-allow-rules-and-workspace-trust). Before you trust a repository you did not write, read its `.claude/` folders.
- Your team links shared files from outside the project on purpose. A left-out link then adds a rule to write, or a second request, to work you already intended.

## Key Takeaways

- The changelog does not say which links "some" covers, so mention a link and read the result before you rely on it being left out.
- Note which settings file holds a new allow rule, and remove the rule when the task that needed it ends.
- Run the outward-link scan when you clone a repository you did not write, alongside the review of its `.claude/` folders.

## Related

- [Protecting Sensitive Files from Agent Context](protecting-sensitive-files.md) — deny rules and hooks that keep credentials out of the agent's reads
- [Judging a Write by Its Spelled Path (Spelled-Path Scope)](../patterns/anti-patterns/spelled-path-permission-scope.md) — the same link problem on the write side, where a guard judges a name and the filesystem resolves another
- [Path-Only File Mentions: Deferring @ Expansion](../context-engineering/path-only-file-mentions.md) — switching `@` expansion off, so Claude gets the path with a note to read it
- [Parser-Versus-Shell Evasion in Command Permission Checks](parser-versus-shell-permission-evasion.md) — why a command-text rule misses some of what a shell command does
