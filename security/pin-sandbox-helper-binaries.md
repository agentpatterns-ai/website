---
title: "Pin Sandbox Helper Binaries Instead of Resolving Them From PATH"
term: "Pinned Sandbox Helpers"
description: "Claude Code 2.1.346 starts the system bwrap and socat on Linux whatever comes first on PATH. It suits hosts where the system copy is the intended one."
aliases:
  - sandbox helper pinning
  - bwrapPath and socatPath
  - system bwrap and socat lookup
tags:
  - security
  - agent-design
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-13
maturity: emerging
status: current
---

# Pin Sandbox Helper Binaries Instead of Resolving Them From PATH

> Claude Code 2.1.346 pins the sandbox helpers to the system copy, which suits hosts where the system `bwrap` and `socat` are the ones you want.

Canonical web edition: https://agentpatterns.ai/security/pin-sandbox-helper-binaries/ · CC BY 4.0

Pinning helps when the OS package is the copy you intend to run. It costs you when a custom `bwrap` or `socat` is the one that works on your host and no administrator can set the override keys. Claude Code 2.1.346 (December 11, 2026) made the choice for Linux, and its changelog marks the change as breaking: "Linux: Changed (breaking) the sandbox to start your system’s `bwrap` and `socat` even if others come first on `PATH`; managed `sandbox.bwrapPath` and `sandbox.socatPath` pick others" ([changelog](https://code.claude.com/docs/en/changelog#2-1-346)).

## Where the pin helps and where it hurts

| Your host | Effect of the pin |
|---|---|
| `bubblewrap` and `socat` installed from the distribution package | The copy you intended is the copy that runs, even with a writable directory early in `PATH`. |
| A custom or vendored copy, with an administrator who sets managed settings | Set the two keys to the custom paths and the lookup finds your copy. |
| A copy from nix, Homebrew on Linux, or `~/.local/bin`, and no managed settings | The setup this change most plausibly breaks. The changelog lists no affected setups, so this is the page's reading of "breaking". |
| An individual developer | The override keys are `Managed` scope, so you cannot set them in your own settings file ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-bwrappath)). |

The changelog also leaves "system" undefined. The Ubuntu AppArmor steps imply `/usr/bin/bwrap`, because they skip the profile step when managed settings set `sandbox.bwrapPath` to a path other than `/usr/bin/bwrap` ([sandbox troubleshooting](https://code.claude.com/docs/en/sandbox-troubleshooting#apparmor-restriction-stops-bubblewrap)). The settings reference, setup page, and troubleshooting page state no fixed path for `socat`.

## Why it works

The sandbox is built by running two programs, and Anthropic gives no reason for the change. The reason below is this page's inference, not Anthropic's statement. A program name resolved through `PATH` runs the first match, so a directory early in `PATH` can supply a different binary that builds a weaker sandbox or none. A fixed lookup removes the search, and the program that builds the boundary comes from the location the OS package owns.

The setup page warns about a similar shape for folders you allow writes to: "A command could write a program there, and that program could later run outside the sandbox" ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#allow-writes-to-another-folder)).

## Override the pinned paths with managed settings

Both keys take an absolute path and apply on Linux and WSL2, per the settings reference. The reference shows each in `managed-settings.json` beside `"enabled": true`, with `/opt/admin/bwrap` and `/opt/admin/socat` as example values. Together they read:

```json
{
  "sandbox": {
    "enabled": true,
    "bwrapPath": "/opt/admin/bwrap",
    "socatPath": "/opt/admin/socat"
  }
}
```

The keys predate the pin. Version 2.1.133 (May 7, 2026) added them as "managed settings (Linux/WSL)" ([changelog](https://code.claude.com/docs/en/changelog#2-1-133)). The 2.1.346 line says only "Linux", and the changelog does not say whether WSL2 gets the new lookup.

## Detect what breaks after upgrade

By default, "Claude’s commands run outside the sandbox when sandboxing is unavailable, such as when bubblewrap isn’t installed" ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup#require-a-working-sandbox)). The changelog does not say what happens when the system copy is missing and a `PATH` copy exists. These documented signals show whether the sandbox is running ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup)):

- `/status` shows a "Sandbox not running" line with the reason, on Claude Code v2.1.327 or later.
- `/sandbox` shows only the Dependencies tab when a needed program is missing, and the tab marks the missing ones.
- `sandbox.failIfUnavailable` set to `true` makes Claude Code refuse to start without a working sandbox. See [Fail Closed When the Sandbox Cannot Start](fail-closed-sandbox-startup.md).

## When this backfires

- The pin covers two binaries, not the toolchain. Version 2.1.345 (December 10, 2026) "Changed the sandbox to look for `@anthropic-ai/sandbox-runtime` on your PATH" ([changelog](https://code.claude.com/docs/en/changelog#2-1-345)). Version 2.1.232 limited `sandbox.ripgrep` to user, managed, and `--settings` sources, so "project settings can no longer override the sandbox’s ripgrep binary" ([changelog](https://code.claude.com/docs/en/changelog#2-1-232)).

Caveat dated 2026-12-13: the settings reference still gives the default for both keys as unset, "so Claude Code finds `bwrap` on `PATH`" ([bwrapPath](https://code.claude.com/docs/en/settings-reference#sandbox-bwrappath)) and "so Claude Code finds `socat` on `PATH`" ([socatPath](https://code.claude.com/docs/en/settings-reference#sandbox-socatpath)). That text conflicts with the changelog. This page follows the changelog, which names the release, and treats the reference as lagging.

## Key Takeaways

- Check where `bwrap` and `socat` live on each Linux host before you upgrade past 2.1.346.
- Fleet administrators set `sandbox.bwrapPath` and `sandbox.socatPath`; individuals cannot.
- Set `sandbox.failIfUnavailable` if you want a session to stop, not run unsandboxed, when a helper is missing.
- Treat the threat rationale as an inference until Anthropic states one.

## Related

- [Fail Closed When the Sandbox Cannot Start](fail-closed-sandbox-startup.md) — the setting that turns a missing helper into a refusal to start
- [Scope Demotion for Repository-Committed Settings](repo-committed-settings-scope-demotion.md) — which settings keys a repository file may and may not set
- [Dual-Boundary Sandboxing: Filesystem and Network Isolation](dual-boundary-sandboxing.md) — what the boundary covers once it is running
- [Host-Environment Agent Sandboxes: What the Codex Defaults Leave Open](host-environment-sandbox-residual-risks.md) — a sandbox that shares your environment inherits what that environment runs later
- [Managed Settings Drop-In Directory](../tools/claude/managed-settings-drop-in.md) — where an administrator places the override keys
