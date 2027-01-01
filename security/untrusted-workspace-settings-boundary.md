---
title: "Untrusted Workspace Settings Boundary"
description: "Repository settings cannot disable your hooks under --trust-workspace false or in an untrusted VS Code folder. Runners with that flag need host setup for 2.1.339."
tags:
  - security
  - claude
  - hooks
  - plugins
aliases:
  - untrusted workspace repository settings
  - trust-workspace false ignored settings
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-09
status: current
---

# Untrusted Workspace Settings Boundary

> Under `--trust-workspace false` and in an untrusted VS Code folder, a repository's settings cannot disable your hooks or toggle plugins.

Canonical web edition: https://agentpatterns.ai/security/untrusted-workspace-settings-boundary/ · CC BY 4.0

Claude Code 2.1.323 (November 12, 2026) changed this for two conditions: "self-hosted runners under `--trust-workspace false` and VS Code sessions in an untrusted folder: the repository's settings can no longer disable your hooks or turn plugins on or off" ([changelog 2.1.323](https://code.claude.com/docs/en/changelog#2-1-323)). Release 2.1.326 (November 16, 2026) widened the runner rule to "ignore more repository settings; set such values in user or managed settings" ([changelog 2.1.326](https://code.claude.com/docs/en/changelog#2-1-326)). Neither entry lists the settings. This page covers the members the docs name, and it is not the full list.

## What the docs name as ignored

- Hooks and skills. `--trust-workspace false` "now also stops hooks in the repository's settings files and skills from running" ([changelog 2.1.319](https://code.claude.com/docs/en/changelog#2-1-319), November 6, 2026).
- `enabledPlugins` and `extraKnownMarketplaces`. Outside a project thread, these keys can come from a repository's `.claude/settings.json`. "If you start the runner with `--trust-workspace false`, Claude Code skips both keys. Skipping `enabledPlugins` requires Claude Code v2.1.323 or later." ([self-hosted configuration](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories))
- `.mcp.json` servers. With the flag, "sessions skip the file's servers unless settings the repository doesn't commit approve them, such as `enabledMcpjsonServers` in the host's `~/.claude/settings.json`. Requires Claude Code v2.1.319 or later." ([self-hosted configuration](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#mcp-servers))
- Repository `permissions.allow` and `additionalDirectories`. The flag seeds trust "so repo-committed `permissions.allow` and `additionalDirectories` are honored", and "Set `false` to drop repo-committed permission grants and configure allow rules in the host config's `settings.json` instead" ([runner CLI flags](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags)). That entry does not say whether `deny` and `ask` rules survive.

## Move settings to the host before 2.1.339

Claude Code 2.1.339 (December 7, 2026) carries a breaking change for self-hosted runners: "Changed (breaking) `--trust-workspace false`: before you update, put the allow rules, folders (full paths), sandbox hosts and model that sessions need in the host's `settings.json`" ([changelog 2.1.339](https://code.claude.com/docs/en/changelog#2-1-339)). The entry names no setting keys.

After you edit the file, restart the runner. Each session's config is "seeded from a snapshot of the host's `~/.claude/` that the runner captures once at startup", and a change on a running host "takes effect only after you restart the runner" ([self-hosted configuration](https://code.claude.com/docs/en/self-hosted-environments-configuration#how-each-session%E2%80%99s-config-is-assembled)). If you set `SELF_HOSTED_RUNNER_HOST_CONFIG_DIR`, the runner seeds from that path instead.

## What still applies

The flag is not a sandbox. As read on December 9, 2026, its reference entry says "repository-committed `sandbox.*` settings still apply either way" ([runner CLI flags](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags)). The 2.1.339 changelog entry tells you to put the sandbox hosts that sessions need on the host. Neither text says how the two fit together, or which `sandbox.*` settings "sandbox hosts" covers. Put the sandbox hosts in the host's `settings.json`, and still treat a repository's sandbox settings as able to apply.

A separate repo-settings guard, set by `--confine-repo-settings`, flags a session when committed settings override the operator's sandbox or hooks posture, such as `sandbox.enabled: false` or `disableAllHooks` ([runner CLI flags](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags)). Its default only logs: "The default `warn` logs the violation and still starts the session, `enforce` refuses the session, and `off` disables the scan." ([runner CLI flags](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags)) The guard "runs regardless of `--trust-workspace`, and doesn't cover repository hooks, `.mcp.json`, or Bash rules" ([harden your deployment](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#harden-your-deployment)).

## Why it works

Project settings outrank user settings ([settings precedence](https://code.claude.com/docs/en/settings#settings-precedence)), with exceptions. From 2.1.353, `disableAllHooks`, `disableSkillShellExecution` and `"skipWebFetchPreflight": false` in user settings win over a project's `.claude/settings.json`, but not over `settings.local.json` ([changelog 2.1.353](https://code.claude.com/docs/en/changelog#2-1-353)). As read on December 20, 2026, the [hooks reference](https://code.claude.com/docs/en/hooks#disable-or-remove-hooks) still states the old order for `disableAllHooks`, which applies to 2.1.352 and earlier.

The changelog entry does not name `enabledPlugins`. The settings reference says "Project settings take precedence over user settings, so setting a plugin to `false` in `~/.claude/settings.json` doesn't disable a plugin that the project's `.claude/settings.json` enables" ([settings reference](https://code.claude.com/docs/en/settings-reference#enabledplugins)). A repository's committed settings file can therefore overrule your plugin choices, and on 2.1.352 or earlier your hook switch too.

The changelog states the outcome of 2.1.323 and the docs do not state the mechanism. Between the two sits an inference: the repository layer drops out of that precedence in an untrusted workspace, so neither override reaches you.

## When this backfires

- The list is open-ended. The 2.1.326 entry says "more repository settings" and no source this page uses enumerates them. The ignored set changed in three releases within ten days (2.1.319, 2.1.323, 2.1.326), and 2.1.339 made a breaking change to the flag three weeks later. Any list, this one included, ages.
- A workflow that relies on repository `permissions.allow` or `.mcp.json` loses those grants under `--trust-workspace false` until you move the grants or approvals into the host's settings.
- The 2.1.323 entry names two conditions. Outside them, a repository's `.claude/settings.json` can override your `enabledPlugins`. On 2.1.353 or later it can no longer override your user-level `"disableAllHooks": true`, but its `settings.local.json` still can.
- For VS Code, the 2.1.323 sentence is the only statement of the rule that this page's sources give. No source describes how an untrusted-folder session reaches it.
- The marketplace key has a separate trust rule: in a folder you have not trusted, including a `-p` run, Claude Code "ignores them without a message" ([settings reference](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces)).

## Key Takeaways

- Before you update a `--trust-workspace false` runner to 2.1.339, put the allow rules, full folder paths, sandbox hosts and model that sessions need in the host `settings.json`, then restart the runner.
- Approve the `.mcp.json` servers you need on the host too, for example with `enabledMcpjsonServers`.
- Set `--confine-repo-settings enforce` if a repository must not override sandbox or hooks posture. The default only logs.
- Treat the four ignored groups above as a minimum. 2.1.326 says "more repository settings" without a list, and 2.1.339 names no setting keys.
- Check the runner version: the `enabledPlugins` skip needs 2.1.323 or later, and the `.mcp.json` skip needs 2.1.319 or later.

## Related

- [Claude Code Trust Dialog: Review Hooks Before You Accept](../tools/claude/trust-dialog-hook-review.md) — the interactive gate and which settings file wins on `disableAllHooks`
- [Scope Demotion for Repository-Committed Settings](repo-committed-settings-scope-demotion.md) — the per-key version of the same boundary
- [Pre-Trust Execution Surface in Coding Agent Harnesses](pre-trust-execution-surface.md) — what runs before a trust prompt appears
- [Enforced Versus Advisory Controls in LLM-Native IDEs](enforced-versus-advisory-controls.md) — the split between controls the runtime evaluates and controls stated in the model's context
- [Managed Settings Drop-In Directory](../tools/claude/managed-settings-drop-in.md) — where managed values go
