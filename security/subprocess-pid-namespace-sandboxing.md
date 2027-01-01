---
title: "Subprocess PID Namespace Sandboxing in Claude Code"
tags:
  - security
  - claude
description: "Add PID namespace isolation and env var scrubbing to Bash subprocesses in Claude Code, preventing daemon persistence and secret leakage beyond the session."
term: "Subprocess PID Namespace Sandboxing"
last_reviewed: 2026-10-21
maturity: adopted
---

# Subprocess PID Namespace Sandboxing in Claude Code

> A third isolation layer — separate from filesystem and network sandboxing — that prevents Bash subprocesses from escaping the agent's execution context through process-level tricks.

Canonical web edition: https://agentpatterns.ai/security/subprocess-pid-namespace-sandboxing/ · CC BY 4.0

## What this adds

[Dual-boundary sandboxing](dual-boundary-sandboxing.md) restricts what the agent can read, write, and reach over the network — but not the process tree a Bash invocation produces. A subprocess can still:

- Spawn background daemons that outlive the session
- Inherit sensitive environment variables (API keys, tokens) from the parent

Claude Code 2.1.98 (April 9, 2026) addressed this with [subprocess sandboxing using PID namespace isolation on Linux](https://code.claude.com/docs/en/changelog), controlled by two environment variables.

## The two controls

### `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`

Setting this variable activates subprocess sandboxing. When set, Claude Code:

1. Launches Bash subprocesses inside a Linux PID namespace
2. Strips sensitive environment variables from the subprocess environment before execution

PID namespace isolation confines the subprocess's view of the process tree: it cannot see or signal processes outside its namespace, and all processes inside the namespace receive `SIGKILL` when its init (PID 1) exits — a kernel guarantee documented in [`pid_namespaces(7)`](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html). Background daemons spawned inside cannot persist after the session ends.

Env var scrubbing prevents parent-environment secrets from leaking into child processes — a common vector when a subprocess logs its environment, dumps it on error, or passes it through to a further child.

### `CLAUDE_CODE_SCRIPT_CAPS`

`CLAUDE_CODE_SCRIPT_CAPS` sets a per-session ceiling on the number of script invocations. Without a cap, a runaway agent or injected payload can cause resource exhaustion by invoking scripts in a tight loop. The variable enforces a hard limit, so that loop ends before it degrades the host.

## Linux-only constraint

PID namespace isolation is a Linux kernel primitive. This feature does not apply on macOS or Windows. On those platforms, the filesystem and network boundaries from [dual-boundary sandboxing](dual-boundary-sandboxing.md) remain the primary isolation mechanisms.

For production agent deployments on Linux, configure all three layers together:

| Layer | Mechanism | What it prevents |
|-------|-----------|-----------------|
| Filesystem | bubblewrap bind mounts | Writes outside working directory |
| Network | bubblewrap network namespace + proxy | Unauthorized outbound connections |
| Subprocess | PID namespace + env scrub | Daemon persistence, env var leakage |

## Configuration

Both variables are set in the process environment that launches Claude Code, not in `settings.json`:

```bash
export CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1
export CLAUDE_CODE_SCRIPT_CAPS=50   # adjust per workload
claude --dangerously-skip-permissions
```

`CLAUDE_CODE_SCRIPT_CAPS` takes an integer. The right value depends on the workload — a build agent that runs many test invocations needs a higher cap than a read-only analysis agent.

## Relationship to the existing sandbox

These controls augment the built-in `/sandbox` command; they do not replace it. The existing sandbox (enabled via `/sandbox` or `sandbox.enabled` in settings) enforces filesystem and network boundaries using bubblewrap. Subprocess PID sandboxing adds process-level isolation on top.

Enabling `/sandbox` without `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` still provides filesystem and network isolation. Adding `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` closes the process persistence and env leakage gaps that bubblewrap's filesystem/network controls leave open.

The sandbox also carries a setting that weakens its own filesystem boundary. Claude Code 2.1.305 (October 20, 2026) added `sandbox.allowNestedUserNamespaces`, which lets sandboxed commands on Linux create user namespaces for Chromium and rootless podman. The changelog says the same permission lets those commands "get around the sandbox's file protections" ([Claude Code changelog 2.1.305](https://code.claude.com/docs/en/changelog#2-1-305)). Anthropic asserts the cost; nothing in the entry measures it. Leave the setting off unless a sandboxed command needs a nested namespace, and read it as [a containment decision rather than a compatibility fix](../patterns/anti-patterns/sandbox-capability-opt-in-as-compatibility-setting.md).

## Example

A CI pipeline running on a Linux host invokes Claude Code to perform automated code review. Without subprocess sandboxing, the agent's Bash tool can spawn long-running background processes — for example, a build daemon — that persist after the session ends, consuming resources and retaining access to environment-inherited secrets.

With subprocess sandboxing enabled:

```bash
export CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1
export CLAUDE_CODE_SCRIPT_CAPS=100   # sufficient for a typical review pipeline
claude --dangerously-skip-permissions --print "Review the diff and run the test suite"
```

The agent's Bash invocations run inside a PID namespace. Any background process started by the agent — intentionally or via prompt injection — is killed when the namespace's init exits at session end. `ANTHROPIC_API_KEY` and cloud provider credentials present in the CI environment are stripped from subprocesses before execution.

## When this backfires

Linux-only: macOS and Windows deployments get no benefit from `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`. On those platforms the env scrubbing still applies, but PID namespace isolation is silently skipped — process persistence remains possible.

Env scrubbing breaks tools that expect inherited credentials: some subprocess tools (for example AWS CLI, gcloud, GitHub CLI) rely on inheriting credentials from the environment. Scrubbing removes those variables and causes auth failures. To work around this, pass credentials explicitly through config files, credential helpers, or application-default mechanisms rather than raw env vars.

A misconfigured `CLAUDE_CODE_SCRIPT_CAPS` terminates valid workloads: a cap set too low for the actual workload (for example `CLAUDE_CODE_SCRIPT_CAPS=10` for a build agent that runs 80 test shards) makes the session abort mid-task. Calibrate the cap against the actual script invocation profile before deploying.

Namespace isolation is not a substitute for network sandboxing: a process inside a PID namespace can still make outbound network calls. Combine process-level isolation with bubblewrap network namespacing to prevent exfiltration.

It silently forces bubblewrap, overriding `sandbox.enabled: false`: setting `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` activates bubblewrap regardless of `sandbox.enabled: false` or `sandbox.failIfUnavailable: false` in `settings.json`, with no warning or log. On hosts where bubblewrap cannot create a user namespace — Docker containers without `--privileged` or user-namespace support, older kernels (for example 4.4), Synology NAS, some restricted CI runners — every Bash invocation fails with a misleading `bwrap: Creating new namespace failed, kernel doesn't support user namespaces` error that looks like a kernel issue rather than a config conflict ([anthropics/claude-code#50167](https://github.com/anthropics/claude-code/issues/50167)). Verify bubblewrap works on the target host before enabling this variable.

## Key Takeaways

- PID namespace isolation prevents subprocess daemons from persisting beyond the session; it is Linux-only
- `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` activates both PID namespace isolation and env var scrubbing for Bash subprocesses
- `CLAUDE_CODE_SCRIPT_CAPS` sets a per-session script invocation limit to prevent resource exhaustion loops
- All three isolation layers (filesystem, network, subprocess) should be configured together for production Linux deployments

## Related

- [Sandbox Runtime Comparison](sandbox-runtime-comparison.md)
- [Dual-Boundary Sandboxing](dual-boundary-sandboxing.md)
- [Scope Sandbox Rules to Harness-Owned Tools, Not Third-Party](sandbox-rules-harness-tools.md)
- [Scoped Credentials via Proxy Outside the Agent Sandbox](scoped-credentials-proxy.md)
- [Secrets Management for Agent Workflows](secrets-management-for-agents.md)
- [Credential-Free Subprocesses: Strip Tokens From Agent Tools](credential-free-agent-subprocesses.md)
- [Blast Radius Containment: Least Privilege for AI Agents](blast-radius-containment.md)
- [Defense-in-Depth Agent Safety](defense-in-depth-agent-safety.md)
- [Agent Cleanup That Stops Only the Processes It Started](../patterns/agent-design/process-ownership-cleanup.md)
