---
title: "Claude Code Trust Dialog: Review Hooks Before You Accept"
description: "From 2.1.353 the Claude Code launch trust dialog no longer lists hooks. What the gate holds back, how to review a clone, and which settings file wins."
tags:
  - claude
  - security
  - hooks
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-20
status: current
---

# Claude Code Trust Dialog: Review Hooks Before You Accept

> From 2.1.353, Claude Code's launch trust dialog no longer lists a folder's hooks, so read the clone's settings files before you accept.

Canonical web edition: https://agentpatterns.ai/tools/claude/trust-dialog-hook-review/ · CC BY 4.0

From v2.1.353 (released December 18, 2026), the folder trust dialog at launch shows "only the folder or repository being trusted, one warning and a docs link" ([changelog 2.1.353](https://code.claude.com/docs/en/changelog#2-1-353)). It no longer lists the folder's rules, hooks or settings files. A command hook runs shell commands with your full user permissions ([hooks reference](https://code.claude.com/docs/en/hooks)). A cloned repository can commit hooks in `.claude/settings.json`, so read that file before you accept.

## What the gate holds back

In an interactive session, Claude Code holds back hooks from every settings file until you accept the trust dialog for the folder, or for a parent directory whose trust extends to it. That includes your own `~/.claude/settings.json` ([hooks reference](https://code.claude.com/docs/en/hooks#workspace-trust)).

The 2.1.353 change replaced lists of the folder's rules, hooks and settings files. v2.1.329 (released November 19, 2026) added "a trust dialog warning that says where a folder's hooks are declared" ([changelog 2.1.329](https://code.claude.com/docs/en/changelog#2-1-329)). Do not expect that from the launch dialog on 2.1.353 or later.

## Where hooks come from

Hook scope follows the file that declares them ([hooks reference](https://code.claude.com/docs/en/hooks#hook-locations)):

| Location | Scope | Shareable |
|----------|-------|-----------|
| `~/.claude/settings.json` | All your projects | No, local to your machine |
| `.claude/settings.json` | Single project | Yes, can be committed to the repo |
| `.claude/settings.local.json` | Single project | No, gitignored when Claude Code saves a setting to it |
| Managed policy settings | Organization-wide | Yes, admin-controlled |
| Plugin `hooks/hooks.json` | When the plugin is enabled | Yes, bundled with the plugin |
| Skill frontmatter | From when the skill is invoked until you leave the conversation | Yes, defined in the skill file |
| Subagent frontmatter | While that subagent is running | Yes, defined in the subagent file |

For a clone, `.claude/settings.json` is the main file to read. Frontmatter hooks in a project skill follow the same trust rule as settings-file hooks. Frontmatter hooks in a project subagent follow a stricter rule: they run only after you accept the dialog for the folder the agent file came from ([hooks reference](https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents)).

## How the session type changes the gate

| Situation | What happens to repository hooks | Source |
|-----------|----------------------------------|--------|
| `claude -p` or SDK session | Claude Code never shows the dialog and treats the folder as trusted, so hooks in `.claude/settings.json` run | [Hooks reference](https://code.claude.com/docs/en/hooks#workspace-trust) |
| You trusted only a parent folder, and you are not inside a nested repository | Settings-file hooks are used. Project subagent frontmatter hooks are not used, and no dialog is offered | [Permissions](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder) |
| A clone inside a folder you trusted outside any repository | Parent trust does not cover a git repository nested in it, so an interactive session shows the dialog for the clone | [Permissions](https://code.claude.com/docs/en/permissions#project-allow-rules-and-workspace-trust) |
| `/cd` into an untrusted directory | The trust prompt lists the hooks the directory's settings would activate | [Permissions](https://code.claude.com/docs/en/permissions) |

The `claude -p` row is the one that bites. A script that points `claude -p` at a repository you did not write runs the hooks committed in its `.claude/settings.json` with no prompt at all.

## Managed hooks that fail to load

Release 2.1.329 also added a warning in the conversation when hooks in managed settings fail to load. It appears in Claude Desktop and other non-interactive hosts ([changelog 2.1.329](https://code.claude.com/docs/en/changelog#2-1-329)). It is not part of the trust dialog.

## Review a clone before you trust it

1. Read `.claude/settings.json` and `.claude/settings.local.json` in the clone before the first interactive launch.
2. After you accept trust, type `/hooks`. It opens a read-only browser that labels each hook with its source, such as user settings, project settings, local settings, or a plugin, and shows the full text of what it runs and where it is defined, such as the path of its settings file or the name of its plugin ([hooks reference](https://code.claude.com/docs/en/hooks#the-/hooks-menu)).
3. For a `-p` run over a repository you did not write, start with `--bare`, or pass `--settings '{"disableAllHooks": true}'` ([hooks reference](https://code.claude.com/docs/en/hooks#workspace-trust)).
4. To skip the project's settings files entirely in a `-p` run, pass `--setting-sources user` ([permissions](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder)).

## Which settings file wins on `disableAllHooks`

From v2.1.353, a `"disableAllHooks": true` in your user settings holds against a `false` in the project's `.claude/settings.json`. The changelog entry reads: "Changed `disableAllHooks`, `disableSkillShellExecution` and `"skipWebFetchPreflight": false` in user settings to win over a project's `.claude/settings.json`, but not over `settings.local.json`" ([changelog 2.1.353](https://code.claude.com/docs/en/changelog#2-1-353)).

`--settings` and managed settings still rank above your user file ([settings precedence](https://code.claude.com/docs/en/settings#settings-precedence)). So does `.claude/settings.local.json`, and a clone can carry that file because a repository can track it in git ([permissions](https://code.claude.com/docs/en/permissions#when-your-local-settings-file-needs-trust)).

As read on December 20, 2026, the [hooks reference](https://code.claude.com/docs/en/hooks#disable-or-remove-hooks) and [permissions page](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder) still say a project setting overrides your user value. The changelog is newer, so read those statements as describing 2.1.352 and earlier.

For scripts that may run on an older client, keep passing `--settings '{"disableAllHooks": true}'`. It takes precedence over project and local settings ([hooks reference](https://code.claude.com/docs/en/hooks#disable-or-remove-hooks)).

## Why it works

A project's `.claude/settings.json` arrives with the clone. When it outranked your user file, a committed `false` could switch hooks back on. The permissions page gives that as the reason your user setting alone was not enough ([permissions](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder)). Ranking your value above that one file closes this route. The route through `settings.local.json` stays open, which is why the review steps read both files.

## When this backfires

- On 2.1.352 or earlier, the project's `false` still wins. Check `claude --version` before you rely on your user file.
- A user-level `true` turns off more than a clone's hooks. It also stops your custom status line, your file suggestion command and the mods you installed, and in most cases your own user and plugin hooks ([settings reference](https://code.claude.com/docs/en/settings-reference#disableallhooks)). Managed hooks keep running.
- A team that commits `"disableAllHooks": false` in `.claude/settings.json` to override a member's `true` can no longer do so on 2.1.353 or later.
- The changelog entry names three keys only. For `enabledPlugins`, project settings take precedence over user settings ([settings reference](https://code.claude.com/docs/en/settings-reference#enabledplugins)).

## Key Takeaways

- From 2.1.353, do not count on the launch dialog to show you hooks. Read `.claude/settings.json` and `.claude/settings.local.json` first.
- Interactive sessions hold back hooks from every settings file, including your user file, until you accept trust.
- `claude -p` and SDK sessions skip the dialog and run the hooks committed in a repository's `.claude/settings.json`.
- Use `/hooks` to read each hook's command and source, and `--bare` or `--settings '{"disableAllHooks": true}'` for scripted runs.
- A user-level `"disableAllHooks": true` beats a project's `.claude/settings.json` on 2.1.353 or later, but not its `settings.local.json`.
- The managed-settings load-failure warning appears in the conversation in non-interactive hosts, not in the dialog.

## Related

- [Pre-Trust Execution Surface in Coding Agent Harnesses](../../security/pre-trust-execution-surface.md)
- [Untrusted Workspace Settings Boundary](../../security/untrusted-workspace-settings-boundary.md) — the case of self-hosted runners under `--trust-workspace false` and VS Code sessions in an untrusted folder, where repository settings cannot disable your hooks
- [Claude Code `--bare` Flag](bare-mode.md)
- [Hooks & Lifecycle](hooks-lifecycle.md)
- [Managed Settings Drop-In Directory](managed-settings-drop-in.md)
