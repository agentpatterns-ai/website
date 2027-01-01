---
title: "Sandbox Policy Settings: Prompts, Admin Locks and Local Ports"
term: "Sandbox Policy Settings"
description: "Claude Code added sandbox keys for ask paths, admin-only command exclusions and named localhost ports. Who decides under each, and when each does not hold."
aliases:
  - sandbox.filesystem.ask
  - sandbox.allowManagedExcludedCommandsOnly
  - sandbox.network.allowLocalPorts
tags:
  - security
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-23
maturity: emerging
status: current
---

# Sandbox Policy Settings: Prompts, Admin Locks and Local Ports

> Claude Code sandbox settings can defer paths to a prompt or reserve command exclusions to admins, but the sandbox is no security boundary.

Canonical web edition: https://agentpatterns.ai/security/sandbox-policy-settings/ · CC BY 4.0

Use an ask path when someone is at the session to answer. The admin-only exclusion key suits organizations that manage settings centrally. The docs say "Bash sandboxing isn't a security boundary", because anyone who can choose the commands Claude runs can get around it ([sandboxing](https://code.claude.com/docs/en/sandboxing)).

## Who decides under each setting

| Setting | Who decides | Platform | Since |
|---|---|---|---|
| `sandbox.filesystem.ask` | The person at the session, at a prompt | No limit stated | 2.1.354, December 21, 2026 |
| `sandbox.allowManagedExcludedCommandsOnly` | Admins | No limit stated | 2.1.345, December 10, 2026 |
| `sandbox.network.allowLocalPorts` | No decision moves; the grant is narrower | macOS | 2.1.352, December 17, 2026 |

Dates come from the [changelog](https://code.claude.com/docs/en/changelog). As of December 23, 2026, the [settings reference](https://code.claude.com/docs/en/settings-reference) documents only the first key.

## Ask paths

`sandbox.filesystem.ask` lists "paths that sandboxed commands can't open until you allow them on a prompt" ([changelog 2.1.354](https://code.claude.com/docs/en/changelog#2-1-354)). The prompt does not pause the blocked command. The reference says: "If a blocked command's error names the path, you see a permission prompt after Claude finishes responding" ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask)).

Your approval lasts for the session, and the prompt can offer to save it as an allow rule. In user settings, managed settings or `--settings`, approval allows reads, plus writes as with `allowWrite`. In project or local settings, it allows only the access commands would have without the entry ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask)). A user-level entry can therefore widen writes, and a repository entry cannot.

Your approval does not always decide access to a listed path. The reference names cases that include these ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask)):

- Claude's file tools and commands outside the sandbox are not blocked. An applied `allowRead` entry at or inside the path also allows reads.
- On Linux and WSL2, the session's starting folder or an added working directory stays readable if it is at or inside the path.
- `claude -p` runs, Enterprise Admin Console entries and parent-settings entries block with no prompt, so the entry acts as a deny.
- `denyRead`, `denyWrite` and `Read` or `Edit` deny rules still block after you approve.

## Admin-only command exclusions

With `sandbox.allowManagedExcludedCommandsOnly`, "only admins can exclude commands from the sandbox" ([changelog 2.1.345](https://code.claude.com/docs/en/changelog#2-1-345)). I found no other vendor description of it, so its value type and its effect on other entries are unknown. The [sandbox admin page](https://code.claude.com/docs/en/sandbox-admin-config) still says developers can add to `excludedCommands`, so test your policy on your own version.

Exclusions matter because an excluded command "runs unsandboxed, with the same access to files, credentials, and hosts that you have" ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-excludedcommands)).

Repository entries already have a separate lock. With managed `sandbox.enabled: true` plus `allowManagedDomainsOnly: true` or `allowUnsandboxedCommands: false`, Claude Code v2.1.285 and later ignores a repository's `excludedCommands` entries ([sandbox admin](https://code.claude.com/docs/en/sandbox-admin-config#limit-how-a-repository-can-loosen-bash-sandboxing)). That lock does not cover a developer's user settings.

## Named localhost ports

The key `sandbox.network.allowLocalPorts` lets "sandboxed commands on macOS connect to specific localhost ports" ([changelog 2.1.352](https://code.claude.com/docs/en/changelog#2-1-352)). It hands no decision to a prompt or an admin. It narrows the grant compared with `allowLocalBinding`, which lets commands listen on ports and connect to any localhost port ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding)).

The changelog says "connect", so do not assume the new key lets a command start a server. It gives no value format and no allowed settings files. The risk the reference names for localhost applies to whatever you open: "A localhost service with no authentication, such as a debugger, can act for the command outside the sandbox" ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding)).

## Why it works

The first two keys change who can widen the boundary. An ask entry withholds access until a person answers, after the command has failed on that path ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask)). The managed key takes exclusions away from everyone but admins ([changelog 2.1.345](https://code.claude.com/docs/en/changelog#2-1-345)). A port list instead shrinks what is open to the ports you name.

## When this backfires

- Prompts are a weak control. Anthropic reports that users accept 93% of manual permission prompts ([auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)), and warns that constant approving can lead to approval fatigue ([sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)). Neither source studies ask paths.
- An unsandboxed retry skips the list. A matching allow rule, auto mode or `bypassPermissions` mode can approve the retry with no prompt ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#turn-off-the-retry-with-strict-sandbox-mode)). Strict mode (`allowUnsandboxedCommands: false`) closes retries, but excluded commands and `!` commands can still run outside.
- Admin-only exclusions put tool failures in the admin queue. The troubleshooting page sends failing `docker` commands to `excludedCommands` ([troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting#docker-commands-fail)), so under the new key each such exclusion would wait for an admin.

For paths that sandboxed commands should not read or write, a `denyRead` or `denyWrite` entry is simpler because nobody has to answer a prompt. Neither covers commands that run outside the sandbox, such as excluded commands, unsandboxed retries and `!` commands ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference#what-runs-outside-the-sandbox)). An [`allowRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread) entry can re-open reads inside a `denyRead` region. On Linux and WSL2, your working directory and write-granted paths stay readable if they are at or inside a `denyRead` path ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denyread)). Put the work in a container or virtual machine when containment matters ([sandboxing](https://code.claude.com/docs/en/sandboxing)).

## Example

The settings reference gives this user-settings entry, which this page did not run. It blocks access to `~/Notes` and write access to `~/Reports` until you allow each path. The `yesLasts` field removes the choice to save the `~/Reports` approval for later sessions ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask)):

```json
{
  "sandbox": {
    "filesystem": {
      "ask": [
        "~/Notes",
        { "path": "~/Reports", "access": "write", "yesLasts": "session" }
      ]
    }
  }
}
```

Approving `~/Notes` here grants writes as well as reads, because the entry sits in user settings.

## Key Takeaways

- Check which settings file holds an ask entry before you approve it.
- Add a `denyRead` or `denyWrite` entry when approving an ask prompt must not open a path. The entry does not reach commands outside the sandbox, and on Linux and WSL2 `denyRead` can leave your working directory readable.
- Confirm on your own version what the two changelog-only keys accept.

## Related

- [Working Inside an Enterprise-Managed Agent Sandbox Policy](enterprise-managed-agent-sandbox.md)
- [Which Committed Settings Claude Code Ignores, and at What Scope](repo-committed-settings-scope-demotion.md)
- [Sandbox New-Repository Opt-In: allowNewRepositories on macOS](sandbox-new-repository-opt-in.md)
- [Selective Network Access in Agent Sandboxes](selective-network-sandbox-mode.md)
- [Sandbox Auto-Allow Is Now an Opt-In in Claude Code](../patterns/agent-design/sandbox-auto-allow-opt-in.md)
