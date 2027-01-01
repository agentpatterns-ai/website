---
title: "Remote Agent Host Lifecycle: Sandbox Profiles and Cleanup"
term: "Remote Agent Host Lifecycle"
description: "Operate remote VS Code Agent Hosts across sleep holds, sandbox profiles, standalone Dev Containers, and worktree cleanup under host and harness limits."
tags:
  - workflows
  - agent-design
  - copilot
  - security
  - reliability
aliases:
  - remote agent host lifecycle
  - agent host sandbox profiles
  - remote worktree cleanup
  - on-demand agent dev containers
last_reviewed: 2026-11-28
maturity: emerging
status: current
---

# Remote Agent Host Lifecycle: Sandbox Profiles and Cleanup

> Coordinate sleep holds, sandbox profiles, standalone Dev Containers, and worktree cleanup on remote Agent Hosts under host and harness limits.

Canonical web edition: https://agentpatterns.ai/workflows/remote-agent-host-lifecycle/ · CC BY 4.0

Remote agent host lifecycle management applies when you run long-lived VS Code Agent Host sessions on machines you operate, within explicit host, harness, and maturity boundaries. VS Code 1.148 (released November 25, 2026) adds four host-level controls: idle-sleep prevention (Preview), remote sandbox profiles (Experimental), standalone Dev Containers with agent handoff (Experimental), and remote worktree cleanup ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148)). Three of the four are Preview or Experimental. Their boundaries differ: idle-sleep settings apply on the host rather than the client ([remote agent sessions](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions)), and the Copilot terminal sandbox toggle does not configure Claude or Codex sessions ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)).

## The remote host lifecycle problem

Moving an agent loop onto another machine solves window-disconnect durability, as covered in [Remote Agent Host Sessions over SSH and Dev Tunnels](../patterns/agent-design/remote-agent-host-sessions.md). Once sessions run unattended across SSH hosts, WSL distributions, and Dev Tunnels, four host-local bottlenecks replace editor crashes: idle sleep interrupts active turns, remote hosts need different sandbox rules across build servers and shared machines, ad-hoc tasks lack a `.devcontainer/devcontainer.json`, and stale worktrees fill remote disks ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [Agent Host architecture](https://code.visualstudio.com/docs/agents/concepts/agent-host)).

VS Code 1.148 also lowers Agent Host overhead. Chat responses begin 30% faster on average than in the previous Stable version, placing chat start times within ~5% of the old harness ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148)). The Rust-based VS Code CLI (used to bootstrap Remote SSH connections, some WSL connections, and remote agent hosts from the Agents window) is about 40% smaller, with slight variations per platform ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148)).

```mermaid
graph TD
    A[Configure host sleep hold] --> B[Assign host sandbox profile]
    B --> C[Start session or container]
    C --> D[Agent runs unattended]
    D --> E[Reclaim remote worktrees]
    D --> F[Delete standalone container]
```

## Four lifecycle layers

### Layer 1: Host idle-sleep holds

Set `sessions.keepAwakeWhileWorking` (Preview) on the host machine, not the client, so a supported Agent Host keeps its machine awake during active turns, including after you close the window ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [remote agent sessions](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions)).

It defaults to `whenPluggedIn` and accepts three modes ([AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)):

- `whenPluggedIn`: prevents idle sleep when the host reports external power.
- `always`: prevents idle sleep during agent work, including on battery.
- `never`: allows idle sleep during agent work.

The hold ends two minutes after the last running chat stops, allows the display to turn off, and does not inhibit explicit sleep ([AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)). Linux desktop cannot detect external power, so `whenPluggedIn` allows idle sleep there ([AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)).

### Layer 2: Host-scoped sandbox profiles

Enable `chat.agent.sandbox.profiles.enabled` (Experimental) to save named sets of agent sandbox settings and assign one to each remote agent host ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148)). Manage profiles via `Sandbox: Manage Sandbox Profiles` and assign them in Remote Environments. The assignment is stored on the remote, so every device connecting to it uses that profile, while organization sandbox policies still apply and the remote needs an up-to-date VS Code Server ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148)).

Profiles configure the Copilot terminal sandbox (see [Dual-Boundary Sandboxing](../security/dual-boundary-sandboxing.md)). Turning sandboxing on does not block outbound network access by default; set `chat.agent.sandbox.network.allowNetwork` to `false` or list `chat.agent.sandbox.network.allowedDomains` explicitly ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)). Host OS prerequisites apply where commands run: macOS 15 or later; glibc-based Linux or WSL2 with `bubblewrap` 0.5.0+, `slirp4netns`, `util-linux` 2.35+, and compatible `iptables`; or Windows 11 with BaseContainer and required updates (Experimental). Alpine Linux, musl distributions, and WSL1 are unsupported ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)).

### Layer 3: On-demand containers

Enable `chat.agentHost.devContainer.environments.enabled` (Experimental, default `false`, alongside `chat.agentHost.devContainer.enabled` and `chat.remoteAgentHostsEnabled`) to create standalone Ubuntu Dev Containers with an Agent Host inside and workspace files in a Docker volume, without writing a container configuration ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)). Create them locally or on a connected SSH host, WSL distribution, or Dev Tunnel running Docker with its CLI on `PATH` ([Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)).

Also enable `chat.agentHost.devContainer.handoff.enabled` (Experimental, default `false`) so an agent can request a standalone container on its host and continue the task in a new linked session there ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)). You review and approve the container host and new session before startup. Handoff passes a task summary rather than full conversation history, does not copy project files into the new workspace, and lets the new session report back when done ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)).

Standalone and project-configured Dev Containers follow different lifecycle rules ([Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)):

| Lifecycle rule | Project-configured | Standalone |
|---|---|---|
| Config file | `.devcontainer/devcontainer.json` or `.devcontainer.json` | None (Ubuntu container and Docker volume) |
| Idle shutdown | Stops after 5 minutes (`chat.agentHost.devContainer.idleTimeout`, default `300` s) | No idle timeout; persists independently |
| Session end | Marking sessions as done or deleting them can remove it | Disconnecting or marking done keeps files |
| Removal | Session cleanup or rebuild | Manual Delete in Remote Environments; deletes volumes |

Dev Container sessions edit the container workspace directly and do not support `New Worktree` ([Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)).

### Layer 4: Remote worktree cleanup

Run `Chat: Open Worktree Cleanup` from the Command Palette, Chat view menu, or Agents window to reclaim disk space from inactive agent-managed worktrees on connected remote hosts that support cleanup ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [worktrees](https://code.visualstudio.com/docs/agents/run/worktrees)). Rows and confirmations name the owning host so identical paths on different machines stay distinct, while disconnected or unsupported hosts are unavailable ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148)).

Cleanup marks listed sessions done while protecting worktrees used by other sessions or chats. It commits nonignored changes, including untracked files, to their branches and schedules the worktree folders for removal. Branches and session history remain so restoring a session re-creates its worktree, while ignored files inside removed worktrees are deleted permanently ([worktrees](https://code.visualstudio.com/docs/agents/run/worktrees)).

Automatic cleanup suggestions (`chat.agentSessions.sessionStorageCleanupSuggestion.enabled`, Experimental, default `true`) appear in the Agents window at 5 GiB of inactive worktrees, 20 qualifying worktrees, or low local disk space, and do not appear in the regular editor window or monitor remote free disk space ([AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)). If the connection drops during cleanup, reconnect and refresh to verify completion because unknown size estimates and pending or failed entries do not confirm removal ([worktrees](https://code.visualstudio.com/docs/agents/run/worktrees)).

## Triggers and constraints

| Control | Maturity and default | Trigger | Scope limit |
|---|---|---|---|
| `sessions.keepAwakeWhileWorking` | Preview (`whenPluggedIn`) | Active turn | Host machine only; Linux desktop allows idle sleep on `whenPluggedIn` ([AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)) |
| `chat.agent.sandbox.profiles.enabled` | Experimental | Manual assign | Stored on remote; Copilot only; org overrides ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)) |
| `chat.agentHost.devContainer.environments.enabled` | Experimental (`false`) | Manual create | Needs Docker; persists without idle stop ([Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)) |
| `chat.agentHost.devContainer.handoff.enabled` | Experimental (`false`) | Agent + approval | Task summary only; no file copy ([Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)) |
| `Chat: Open Worktree Cleanup` | Shipped 1.148; suggestions Experimental (`true`) | Manual confirm | Remote cleanup needs connected, supported hosts; deletes ignored files ([worktrees](https://code.visualstudio.com/docs/agents/run/worktrees)) |

## Multi-tool coverage

These controls are specific to VS Code 1.148 and its Agent Host. The Agent Host contains adapters for Copilot, Claude, and Codex ([Agent Host architecture](https://code.visualstudio.com/docs/agents/concepts/agent-host)). The `Sandboxing for terminal` toggle applies to the Copilot harness and does not configure sandboxing for Claude or Codex sessions, and neither harness can enforce Copilot's enterprise-managed sandbox settings ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)). For committed `.devcontainer/` setups across Claude Code and Copilot CLI, see [Dev Containers for AI Coding Agents](devcontainers-for-ai-coding-agents.md). For worktree isolation and Claude Code's `ExitWorktree` guard, see [Worktree Isolation](worktree-isolation.md) and [Confirming Before an Agent Removes a Worktree With Unsaved Work](../patterns/agent-design/exitworktree-removal-confirmation.md).

## Why it works

Moving the agent loop into a dedicated Agent Host process relocates session ownership, file edits, and shell execution onto the execution host ([Agent Host architecture](https://code.visualstudio.com/docs/agents/concepts/agent-host)). This extends [Session Harness Sandbox Separation](../patterns/agent-design/session-harness-sandbox-separation.md) into host operations. Clients disconnect during unattended turns and connect to hosts with different trust tiers and storage pools, so placing sleep holds, sandbox profiles, container volumes, and worktree cleanup at the host boundary matches each control to the machine that owns the process and disk.

## When this backfires

- Linux desktop hosts on `whenPluggedIn`. Linux desktop cannot detect external power, so `whenPluggedIn` allows idle sleep there. Set `always` on the host to prevent idle sleep during agent work ([AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)).
- Multi-harness fleets expecting uniform sandboxing. Copilot sandbox profiles do not configure Claude or Codex sessions, and Copilot sandboxing leaves outbound network open by default ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)).
- Sandboxing inside a Dev Container on a shared host. When sandboxing is on for a new Dev Container session, VS Code adds `--security-opt seccomp=unconfined`, `--security-opt apparmor=unconfined`, `--security-opt systempaths=unconfined`, and `--device /dev/net/tun` ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)). VS Code cautions: "These Docker options relax the container's isolation from the host. Commands that the agent runs still run inside the sandbox, but other processes in the container don't gain that protection automatically" ([agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)).
- Untracked standalone Dev Containers. They skip idle shutdown and session cleanup, and deleting one permanently removes its Docker volumes and workspace files ([Agents window](https://code.visualstudio.com/docs/agents/run/agents-window)).
- Sweeping remote worktrees without saving ignored files or monitoring remote disks externally. Cleanup deletes gitignored files permanently, and suggestions ignore remote free disk space ([worktrees](https://code.visualstudio.com/docs/agents/run/worktrees); [AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)).
- Updating remote servers mid-run or depending on editor tools. Server updates restart the host and interrupt active sessions ([remote agent sessions](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions)), and client-contributed tools vanish on disconnect ([Agent Host architecture](https://code.visualstudio.com/docs/agents/concepts/agent-host); [Multi-Client Session Attachment](../patterns/agent-design/multi-client-session-attachment.md)).
- Persistent host upkeep is unnecessary when you do not need local host resources. Cloud sessions use provider-managed infrastructure where the service manages environment availability and lifetime instead of requiring you to keep your own remote machine and host process running ([Agent Host architecture](https://code.visualstudio.com/docs/agents/concepts/agent-host)).

## Example

Prepare a Linux desktop remote host for unattended VS Code 1.148 sessions by setting `sessions.keepAwakeWhileWorking` to `always` on the host machine and enabling the experimental sandbox-profile and standalone Dev Container settings ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [AI settings](https://code.visualstudio.com/docs/agents/reference/ai-settings)):

```json
// Remote Linux desktop host settings.json
{
  "sessions.keepAwakeWhileWorking": "always"
}
```

```json
// VS Code Agents window settings.json
{
  "chat.agent.sandbox.profiles.enabled": true,
  "chat.agentHost.devContainer.enabled": true,
  "chat.agentHost.devContainer.environments.enabled": true,
  "chat.agentHost.devContainer.handoff.enabled": true
}
```

Next, create host-specific rules with `Sandbox: Manage Sandbox Profiles`, assign the profile to the host in Remote Environments, and periodically sweep inactive remote worktrees with `Chat: Open Worktree Cleanup` after copying out needed gitignored files ([VS Code 1.148](https://code.visualstudio.com/updates/v1_148); [worktrees](https://code.visualstudio.com/docs/agents/run/worktrees)).

## Key Takeaways

- Set `sessions.keepAwakeWhileWorking` on the host machine, and choose `always` on Linux desktop hosts because `whenPluggedIn` permits idle sleep without external-power detection.
- Assign sandbox profiles per remote host so every client inherits the same policy, and restrict outbound network settings explicitly because Copilot sandboxing permits outbound traffic by default.
- Do not rely on Copilot sandbox profiles for Claude or Codex sessions, and weigh the relaxed Docker options (`seccomp=unconfined`, `apparmor=unconfined`, `systempaths=unconfined`, `/dev/net/tun`) before running sandboxing inside a Dev Container.
- Audit standalone Dev Containers manually: they ignore the 5-minute idle timeout, deleting one removes its Docker volumes and workspace files, and handoff copies neither full history nor project files.
- Verify the owning host and back up gitignored files before running `Chat: Open Worktree Cleanup`, because ignored files are deleted permanently and suggestions do not monitor remote free disk space.

## Related

- [Remote Agent Host Sessions over SSH and Dev Tunnels](../patterns/agent-design/remote-agent-host-sessions.md) — transport and session-durability architecture underneath these lifecycle controls
- [Dev Containers for AI Coding Agents: Claude Code vs Copilot CLI](devcontainers-for-ai-coding-agents.md) — declarative `.devcontainer/` specs and firewall trade-offs compared with standalone containers
- [Worktree Isolation: Parallel Agent Sessions in Safe Sandboxes](worktree-isolation.md) — worktree creation, runtime-state gaps, and parallel execution mechanics
- [Treating a Worktree as a Safety Boundary](../patterns/anti-patterns/worktree-as-safety-boundary.md) — why worktrees isolate file placement rather than process reach
- [Confirming Before an Agent Removes a Worktree With Unsaved Work](../patterns/agent-design/exitworktree-removal-confirmation.md) — Claude Code's `ExitWorktree` confirmation guard alongside VS Code's remote worktree cleanup
