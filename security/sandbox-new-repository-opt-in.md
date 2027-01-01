---
title: "Sandbox New-Repository Opt-In: allowNewRepositories on macOS"
term: "Sandbox New-Repository Opt-In"
description: "Claude Code 2.1.346 adds sandbox.allowNewRepositories for macOS. It is off by default, user or managed scope, and the docs say it weakens the sandbox."
aliases:
  - sandbox.allowNewRepositories
  - sandboxed git clone opt-in
  - allowNewRepositories setting
tags:
  - security
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-14
maturity: emerging
status: current
---

# Sandbox New-Repository Opt-In: allowNewRepositories on macOS

> On macOS, `sandbox.allowNewRepositories` lets sandboxed commands clone or create a git repository in a new folder, and the docs say it weakens the sandbox.

Canonical web edition: https://agentpatterns.ai/security/sandbox-new-repository-opt-in/ · CC BY 4.0

Claude Code 2.1.346 (December 11, 2026) added the key. The changelog says "with it on, sandboxed commands can clone or create git repositories inside your project" ([changelog 2.1.346](https://code.claude.com/docs/en/changelog#2-1-346)). It is off by default. The settings reference lists its scope as user or managed and says "Turning this key on weakens the sandbox" ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-allownewrepositories)). The docs name only macOS.

## What the setting allows

The settings reference gives these limits ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-allownewrepositories)):

| Condition | What the reference says |
|---|---|
| Platform | macOS |
| Version | Claude Code v2.1.346 or later |
| Default | `false`. On macOS, a sandboxed `git clone` into a new folder in your working directory "can fail with `Operation not permitted`" |
| Scope | User or managed |
| Allowed path | A new folder up to two levels inside your working directory, such as `lib` or `vendor/lib` |
| Blocked path | One that starts with a dot, such as `.build/lib` |

The reference defines scope as the files a key can go in, and `Project` is `.claude/settings.json` ([settings reference](https://code.claude.com/docs/en/settings-reference)). A user or managed key does not go in a repository's file. The reference's own example, which this page did not run:

```json
{
  "sandbox": {
    "enabled": true,
    "allowNewRepositories": true
  }
}
```

The reference gives an error text only for a clone, though its wording also covers creating a repository.

## Why it works

One flavor of Git repository is a `.git` directory at the root of the working tree ([gitrepository-layout](https://github.com/git/git/blob/master/Documentation/gitrepository-layout.adoc)). Hooks are "programs you can place in a hooks directory to trigger actions at certain points in git's execution" ([githooks](https://github.com/git/git/blob/master/Documentation/githooks.adoc)). GitHub's advisory for CVE-2023-29007 says a bug that injects configuration into `$GIT_DIR/config` "can result in arbitrary execution of code, by inserting values for `core.pager`, `core.editor`, `core.sshCommand` and so on" ([GHSA-v48j-4xgg-4844](https://github.com/git/git/security/advisories/GHSA-v48j-4xgg-4844)).

The sandbox reference says a sandboxed command's writes to `.git/hooks` and `.git/config` can fail, even inside your working directories ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference#protected-paths)). It also warns: "If it plants malicious files there, git may write files or run programs outside the sandbox the next time you, Claude Code, or CI runs git" ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference#git-data)). A new repository is a whole `.git` folder that a sandboxed command wrote. The reference does not tie its warning to this setting, so that link is this page's inference, and the sources do not say how the macOS rule works.

## Routes that run a command outside the sandbox

These routes run a command outside the sandbox:

- An `excludedCommands` entry. Under `git *`, "`git clone <url> vendor/lib` runs outside the sandbox, but `git clone <url> ~/tools` stays sandboxed". The same page says the list "isn't a security boundary", because an excluded command runs unsandboxed ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-excludedcommands)).
- An unsandboxed retry. Claude can ask to rerun a failed command outside the sandbox, and a "matching allow rule, auto mode's classifier, or `bypassPermissions` mode can approve the request with no prompt". Strict sandbox mode keeps retries inside ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#turn-off-the-retry-with-strict-sandbox-mode)).
- A command you type after `!`, which "can still run outside it" ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#turn-off-the-retry-with-strict-sandbox-mode)).

## What to review after a sandboxed clone

Review the new folder before you, Claude Code, or CI run git in it. List `.git/hooks` and read `.git/config` for values such as `core.pager`, `core.editor` and `core.sshCommand`, and for `core.hooksPath`, which can change the hooks directory ([githooks](https://github.com/git/git/blob/master/Documentation/githooks.adoc)). [Docker sbx adoption](docker-sbx-adoption.md) covers a similar post-session audit of `.git/hooks`.

## Linux and WSL2

The docs describe the setting for macOS only. They say Bash sandboxing runs on macOS, Linux and WSL2 ([overview](https://code.claude.com/docs/en/sandboxing)).

The troubleshooting page adds that after a sandboxed command ends, Claude Code can rename or delete a new `HEAD`, `objects` or `refs` entry, and can delete a new `.git` file or empty `.git` folder ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting#a-folder-named-objects-or-refs-disappears-after-a-command)). That entry names no platform and does not mention clones.

## When this backfires

- Linux and WSL2 hosts: the docs describe the setting for macOS only.
- A team that wants to ship it in a repository: its scope does not include project settings.
- Vendoring into a folder three levels deep falls outside the two-level limit, and a dot-prefixed folder stays blocked.
- Reading the default as a security boundary: the overview says "Bash sandboxing isn't a security boundary" ([overview](https://code.claude.com/docs/en/sandboxing)), and the sandbox reference says a sandboxed command can already write parts of `.git`.

## Key Takeaways

- The setting applies on macOS, in user or managed settings, to a new non-dot folder at most two levels deep.
- An `excludedCommands` entry runs the commands it matches with no sandbox limits, and those that match an allow rule can skip the prompt ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference#hosts-outside-your-allowed-domains)).
- After a sandboxed clone, read `.git/hooks` and `.git/config` before any git command runs there.
- The docs name only macOS for `sandbox.allowNewRepositories`, so test a sandboxed clone or `git init` on Linux or WSL2 before you rely on it.

## Related

- [Sandbox Hidden Credential Locations: Opt a Login Back In](sandbox-hidden-credential-locations.md) — another Claude Code sandbox setting you opt into from user settings
- [Fail Closed When the Sandbox Cannot Start](fail-closed-sandbox-startup.md) — the excluded commands that stay outside isolation
- [Host-Environment Agent Sandboxes: What the Codex Defaults Leave Open](host-environment-sandbox-residual-risks.md) — a sandbox in another product that keeps `.git` read-only
- [Docker sbx Adoption for Coding Agents](docker-sbx-adoption.md) — the audit of `.git/hooks` after an agent session
- [Dual-Boundary Sandboxing](dual-boundary-sandboxing.md) — why one isolation boundary alone is not enough
