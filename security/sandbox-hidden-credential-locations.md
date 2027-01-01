---
title: "Sandbox Hidden Credential Locations: Opt a Login Back In"
term: "Sandbox Hidden Credential Locations"
description: "Claude Code 2.1.341 hides saved SSH and cloud logins from sandboxed commands, except in some Desktop sessions. Open one with allowRead, or all with preset none."
aliases:
  - credentials hidden by default
  - sandbox.credentials.preset
  - hidden credential locations
tags:
  - security
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-13
maturity: emerging
status: current
---

# Sandbox Hidden Credential Locations: Opt a Login Back In

> The Claude Code 2.1.341 sandbox hides saved SSH and cloud logins from sandboxed commands, except in some Desktop sessions; `allowRead` opens one location and `preset` set to `"none"` opens all.

Canonical web edition: https://agentpatterns.ai/security/sandbox-hidden-credential-locations/ · CC BY 4.0

In Claude Code 2.1.341 or later, the Bash sandbox hides a fixed list of credential locations from sandboxed commands on macOS, Linux and WSL2. A command that needs one, such as `git` over SSH or `aws`, fails until you add that exact path to `sandbox.filesystem.allowRead` in your user settings, or turn the whole list off ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)). The 2.1.341 changelog entry reads "Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default; allow one with `sandbox.filesystem.allowRead`, or all with `sandbox.credentials.preset` set to `"none"`" ([changelog 2.1.341](https://code.claude.com/docs/en/changelog#2-1-341)). The reference names macOS, Linux and WSL2 only and says nothing about native Windows, so this page makes no claim there.

## What is hidden

The reference lists these locations ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)):

| Credentials | Hidden location |
|---|---|
| SSH | `~/.ssh` except `known_hosts`, `allowed_signers`, and up to 100 `*.pub` files |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json` and `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | Its sign-in token files |

Credentials for npm, the GitHub CLI, Git over HTTPS, Docker and Kubernetes stay readable. Environment variables, the macOS Keychain, API keys saved in `~/.claude.json` and credentials in other locations are not covered, and on WSL2 neither are credentials in your Windows profile ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)). To protect another file or an environment variable, add your own `sandbox.credentials` entry ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup.md#protect-credentials)).

## Open one location, or all

Add the exact path to `filesystem.allowRead` in your user settings to let sandboxed commands read one location again. Set `sandbox.credentials.preset` to `"none"` in the same file to turn the whole list off ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)). The preset accepts `"standard"` or `"none"` and defaults to `"standard"`, with scope user or managed ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-preset)).

A repository's settings cannot open these locations for you. In project or local settings, Claude Code ignores an `allowRead` entry for a hidden credential location or for a path inside one ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread)).

This `~/.claude/settings.json` opens an SSH key and its config. The key name is an example; the troubleshooting page says to add your key file and any `~/.ssh/config` ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#git-over-ssh-fails)):

```json
{
  "sandbox": {
    "filesystem": {
      "allowRead": ["~/.ssh/id_ed25519", "~/.ssh/config"]
    }
  }
}
```

Any sandboxed command can then read that key ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#git-over-ssh-fails)). This page did not run the example on a live install.

## Failures the default causes

| Symptom | What the troubleshooting page says to do |
|---|---|
| Git over SSH fails | Add the Git host to `sandbox.network.allowedDomains` with no port, and the key file and `~/.ssh/config` to `allowRead`. The SSH agent socket is blocked by default, so use a key file ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#git-over-ssh-fails)). |
| `aws`, `gcloud`, `az` or `vault` reports missing credentials | For `aws` and `vault`, add the tool's location to `allowRead`. For `gcloud` and `az`, add the commands you need, such as `gcloud projects list` or `az account show`, to `excludedCommands`, which runs them with your full access ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#a-command-says-you-arent-logged-in)). |
| Commit signed with an SSH key file fails with `No private key found` | Add the private key file to `allowRead` ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#a-command-says-you-arent-logged-in)). |
| GPG-signed commit fails with `No secret key` | `~/.gnupg` is hidden. Commit outside the sandbox: run `git commit` in your own terminal, or approve an unsandboxed retry if Claude offers one ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#gpg-no-secret-key)). |

On Linux and WSL2, a file a sandboxed command writes into a hidden folder can be discarded without an error, so run login commands outside the sandbox ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting.md#a-command-says-you-arent-logged-in)).

## Where the list stops

The list applies only to sandboxed commands. Claude's Read tool, unsandboxed retries and other things that run outside the sandbox can still read these locations. To block the Read tool, add a deny rule such as `Read(~/.aws/**)`. A repository you trust can still read them through hooks, MCP servers and anything else that runs outside the sandbox ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)).

The reference also says the list does not apply in these cases:

- You disable filesystem isolation.
- You set `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`, on Linux and WSL2.
- You start Claude Code inside a location, or grant write access to it, such as with `filesystem.allowWrite` or `--add-dir`.

On Linux and WSL2, a command can also read a location created or replaced after it started ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)). If you mask a file in a hidden directory on Linux or WSL2, the rest of that directory can become readable ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-files)).

## Claude Desktop

The two sources differ in detail. The changelog states "hiding saved logins is paused in Desktop, except with telemetry off, or on third-party providers where Claude Code's own settings turn on the sandbox" ([changelog 2.1.341](https://code.claude.com/docs/en/changelog#2-1-341)). The reference says only that "In some sessions in Claude Desktop's Code tab, sandboxed commands can read the credential locations that are hidden by default, even if you set `sandbox.credentials.preset` to `"standard"`", and that "Which Desktop sessions hide these locations can change" ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#hidden-credentials-in-claude-desktop)).

Treat the Desktop cases as unsettled. The reference advises configuring each location you need hidden or readable, with a `deny` entry in `sandbox.credentials.files` or an `allowRead` entry, even if your commands already work ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#hidden-credentials-in-claude-desktop)).

## For administrators

With managed `credentials.preset` set to `"standard"`, developers can still open a hidden location, such as with an `allowRead` entry. Setting `filesystem.allowManagedReadPathsOnly` to `true` limits `allowRead` to managed settings ([sandbox admin config](https://code.claude.com/docs/en/sandbox-admin-config.md#keep-developers-from-widening-the-policy)). With that key on, Claude Code honors `"none"` only from managed settings ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-preset)).

Claude Code merges `denyRead` entries from every settings scope the session loads, and an exact or wildcard `denyRead` entry stays blocked inside a broader `allowRead` directory ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly), [allowRead](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread)). The docs do not state what happens when a developer's `allowRead` names the exact path a managed entry denies, so test that case.

For Desktop admins, the changelog says to set `sandbox.credentials.preset` to `"none"` in managed settings to keep access, and that without `parentSettingsBehavior: "merge"`, any setting there turns the sandbox off ([changelog 2.1.341](https://code.claude.com/docs/en/changelog#2-1-341)).

## Key Takeaways

- The hidden list needs Claude Code 2.1.341 or later, on macOS, Linux or WSL2. The reference is silent on native Windows.
- Open one location with an exact `allowRead` path in user settings. Use `preset: "none"` only when you want the whole list off.
- The list covers sandboxed commands only. Add a `Read` deny rule for the Read tool.
- Desktop hiding is described differently in the changelog and the reference, so set each location explicitly.
- Managed `"standard"` does not stop a developer's `allowRead`. `allowManagedReadPathsOnly` does.

## Related

- [Credential-Free Subprocesses: Strip Tokens From Agent Tools](credential-free-agent-subprocesses.md) — the environment-variable path that the hidden list does not cover
- [Claude Code Sign-In File Write Refusal: What 2.1.326 States](claude-code-sign-in-file-write-refusal.md) — the write side of the sign-in files this list now hides from reads
- [Sandbox Credential Masking: Authenticate Without Seeing the Secret](sandbox-credential-masking.md) — the option when a tool must use a credential without reading it
- [Protecting Sensitive Files from Agent Context Access](protecting-sensitive-files.md) — `Read` deny rules for the Read tool, which the hidden list leaves open
- [Working Inside an Enterprise-Managed Agent Sandbox Policy](enterprise-managed-agent-sandbox.md) — a managed policy that composes as a floor, in another product
