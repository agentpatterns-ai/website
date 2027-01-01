---
title: "Keep the Agent's Own Program Read-Only Inside Its Sandbox"
term: "Read-Only Agent Program"
description: "Claude Code 2.1.346 keeps its own program read-only in the macOS and Linux sandbox. A project-local install updates outside the sandbox."
aliases:
  - read-only Claude Code binary
  - npm ci outside the sandbox
  - agent self-modification in the sandbox
tags:
  - security
  - agent-design
  - claude
applies_to: "claude-code@2.1.346"
last_reviewed: 2026-12-15
maturity: emerging
status: current
---

# Keep the Agent's Own Program Read-Only Inside Its Sandbox

> Claude Code 2.1.346 keeps its own program read-only in the macOS and Linux sandbox, so project-local installs update outside it.

Canonical web edition: https://agentpatterns.ai/security/keep-agent-program-read-only-in-sandbox/ · CC BY 4.0

Claude Code 2.1.346 (December 11, 2026) "Changed the sandbox on macOS and Linux to keep Claude Code’s own program read-only; if your project installs Claude Code or the Agent SDK, run `npm ci` or update that package outside the sandbox" ([changelog](https://code.claude.com/docs/en/changelog#2-1-346)). Read-only means sandboxed commands can read that program but cannot change it. That line is the only vendor statement found for this page. It names two platforms and one remedy. It names no path, no mechanism and no threat.

## What the vendor leaves unsaid

As of 2026-12-15 the changelog line does not say:

- Which file or directory is read-only. The docs show where each install route puts the program, not which place the change protects.
- Whether WSL2 gets the same protection. The sandbox overview says "Bash sandboxing runs on macOS, Linux, and WSL2." ([sandboxing overview](https://code.claude.com/docs/en/sandboxing)), and the entry names only the first two.
- Why the change was made. The threat model below is this page's inference.
- What a sandboxed `npm ci` prints when it fails, so this page quotes no error text.

## Who pays the cost

The change costs you when the install sits in a path that sandboxed commands can write. By default they can "write to paths such as these": the working directory, the per-user temp directory, directories you add with `--add-dir`, `/add-dir` or `permissions.additionalDirectories`, `/tmp/claude` and `~/.npm/_logs` ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem)).

| Install route | Where the docs put the program | Effect of the change |
|---|---|---|
| Claude Code from npm, per project | "npm pulls the binary in through a per-platform optional dependency such as `@anthropic-ai/claude-code-darwin-arm64`, and a postinstall step links it into place" ([setup](https://code.claude.com/docs/en/setup)). | The affected case, on this page's reading that a project install sits in the working directory. |
| Agent SDK | "The SDK bundles a native Claude Code binary for your platform as an optional dependency such as `@anthropic-ai/claude-agent-sdk-darwin-arm64`" ([Agent SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript)). | Affected when the SDK is a project dependency, the case the changelog names. |
| Native installer | "On macOS and Linux, the native installer manages the launcher at `~/.local/bin/claude` as a symlink into `~/.local/share/claude/versions/`" ([setup](https://code.claude.com/docs/en/setup)). | Neither path is among the default write paths that the settings reference lists, and it introduces that list with "such as", so this page reads the change as adding little here. The vendor does not say so. |

Run the install step in a terminal outside Claude Code, in a setup step before the session, or at the `!` prompt. The settings reference says "Commands you type at the `!` shell-mode prompt run outside the sandbox in most sessions, whether `allowUnsandboxedCommands` is `true` or `false`" ([settings reference](https://code.claude.com/docs/en/settings-reference)). An agent task that runs `npm ci` inside the sandbox is the workflow to change.

## Why it works

Anthropic gives no reason for the change. This reason is the page's inference. If a sandboxed command can replace the program that a later session launches, one bad turn changes what the next launch executes. The sandbox setup page describes the same shape for folders you allow writes to: "A command could write a program there, and that program could later run outside the sandbox" ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#allow-writes-to-another-folder)). If the change works as its wording says, it closes that route for Claude Code's own program. [Host-Environment Agent Sandboxes](host-environment-sandbox-residual-risks.md) records an independent case, a Codex sandbox where code injected into `node_modules/prettier` can run outside the sandbox when an editor runs that copy.

## Check which copy a session runs

| Check | What the docs say it shows |
|---|---|
| `claude --version` | The version, for example `2.1.211 (Claude Code)` ([setup](https://code.claude.com/docs/en/setup)). A version below 2.1.346 predates the changelog entry. The docs describe the output as a version number, not a path. |
| `claude doctor` | "read-only installation and settings diagnostics without starting a session, including install health, settings-file validation errors, and any warnings with suggested fixes" ([setup](https://code.claude.com/docs/en/setup)). The docs do not say it prints the executable path or the install type. |
| Agent SDK init message | `claude_code_version` "is the Claude Code version of the process that runs the session’s turns" ([Agent SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript)). |
| `pathToClaudeCodeExecutable` | The SDK option for a separately installed `claude`, "Auto-resolved from bundled native binary" by default ([Agent SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript)). |

The docs read for this page give no probe for the program path itself. The sandbox setup page offers a probe for another path: ask Claude to run `touch ~/sandbox-probe` from a project folder other than your home folder. The command "fails with `Read-only file system` on Linux and WSL2, or `Operation not permitted` on macOS" ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup)). A throwaway project with its own install, a sandboxed session, and a request to append to the program file would test the change on your host. This page has not run that test, and the vendor does not document it.

## When this backfires

- Native installs sit outside the default write set on this page's reading, so the change adds little there. For most teams the honest version is a short upgrade note.
- WSL2 is unstated. Do not assume protection there.
- The sandbox covers shell commands only. "Claude’s file and web tools, such as Read, Edit, Write, WebFetch, and WebSearch, run outside the sandbox and follow your permission rules" ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference#what-runs-outside-the-sandbox)). Command hooks and local MCP servers run outside it too, and the 2.1.346 line mentions none of them.
- When the sandbox is unavailable, no read-only rule applies. "By default, Claude’s commands run outside the sandbox when sandboxing is unavailable" ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#require-a-working-sandbox)). [Fail Closed When the Sandbox Cannot Start](fail-closed-sandbox-startup.md) covers the setting that refuses to start instead.
- A `sandbox.filesystem.allowWrite` entry that covers the install path may open it again. The docs do not say whether an allowed path overrides the read-only state, so do not promise read-only for a path you opened.
- The overview says "Bash sandboxing isn’t a security boundary" ([sandboxing overview](https://code.claude.com/docs/en/sandboxing)). A read-only program is one more layer, not a guarantee.

## Key Takeaways

- After 2.1.346, run `npm ci` and package updates for Claude Code or the Agent SDK outside the sandbox.
- The change matters most, on this page's reading, for project-local installs, which this page places in the working directory, a path the sandbox can write by default.
- The vendor names no read-only path, no WSL2 status and no threat. Treat the rationale as inference.
- Edit and Write tools, hooks and local MCP servers run outside the sandbox, so this change does not cover them.
- The docs read for this page document no check that shows which copy is read-only. Test on a throwaway project before you rely on it.

## Related

- [Pin Sandbox Helper Binaries Instead of Resolving Them From PATH](pin-sandbox-helper-binaries.md) — the sandbox helper programs that the same release pins
- [Guard the Scripts Your Hooks Run From Agent Edits](guard-the-scripts-your-hooks-run.md) — another file the agent can write that later runs with more authority
- [Host-Environment Agent Sandboxes: What the Codex Defaults Leave Open](host-environment-sandbox-residual-risks.md) — a write that runs later, in a Codex sandbox
- [Sandbox Hidden Credential Locations: Opt a Login Back In](sandbox-hidden-credential-locations.md) — what else the sandbox hides from sandboxed commands
- [Fail Closed When the Sandbox Cannot Start](fail-closed-sandbox-startup.md) — what happens when no sandbox runs
