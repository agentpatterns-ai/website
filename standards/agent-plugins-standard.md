---
title: "Agent Plugins: Portable Packaging With Client-Defined Trust"
description: "The Agent Plugins 1.1.0 standard fixes where skills, MCP servers, and hooks sit inside a plugin directory, and leaves installation, distribution, provenance, and permissions to each consuming client."
tags:
  - standards
  - tool-engineering
  - tool-agnostic
  - plugins
term: "Agent Plugins"
aliases:
  - Agent Plugins specification
  - Agent Plugins 1.1.0
last_reviewed: 2026-12-19
maturity: emerging
---

# Agent Plugins: Portable Packaging With Client-Defined Trust

> Agent Plugins fixes where skills, MCP servers, and hooks sit in a plugin directory, and leaves installation, trust, and permissions to each client.

Canonical web edition: https://agentpatterns.ai/standards/agent-plugins-standard/ · CC BY 4.0

The standard pays off under two conditions. You publish a plugin that several different agent clients consume, and the parts you ship are skills, MCP servers, or hooks. Outside those conditions the format costs a manifest and returns little, because the portable surface stops short of a whole plugin.

## What the format fixes

An Agent Plugin is "a directory with a `plugin.json` manifest and fixed locations for its components" ([Vercel](https://vercel.com/blog/introducing-agent-plugins)). Skills live in `skills/`, MCP server configuration in `mcp.json`, hooks in `hooks.json`, and client-specific files in reverse-domain namespace directories such as `com.example.client/`. The manifest requires two fields, `$schema` and `name`; `version`, `description`, `author`, `license`, and the rest are optional ([Agent Plugins specification v1.1.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).

Version 1.1.0, published on 2026-12-16, added hooks ([Vercel](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents)). A `hooks.json` handler names one executable and its arguments, and runs on `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, or `Stop` ([specification §7.3](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). A client can support fewer than three component types: "a skills-only client can conform without supporting MCP servers or hooks" ([specification §11.2](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).

Governance is charter-based. Vercel proposed the format and refined it with AWS, Anysphere, GitHub, Microsoft, and OpenAI. Maintainers on the steering committee come from Amazon, Cursor, Google DeepMind, Microsoft, OpenAI, and Vercel ([MAINTAINERS.md](https://github.com/agentplugins/agent-plugins-spec/blob/main/MAINTAINERS.md)). Vercel's 1.1 changelog names SpaceXSI on the committee and does not name Cursor ([Vercel](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents)). The charter binds that composition: "No single vendor may control a majority of Core Maintainer seats," and "No seats are reserved for specific companies" ([governance charter](https://github.com/agentplugins/agent-plugins-spec/blob/main/GOVERNANCE.md)). The 1.0.0 launch clients were ChatGPT and Codex, Cursor, GitHub Copilot, Kiro, and VS Code ([Vercel](https://vercel.com/blog/introducing-agent-plugins)). For 1.1, Vercel lists ChatGPT and Codex, GitHub Copilot, Google Antigravity, Grok Build (formerly Cursor), and Kiro ([Vercel](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents)).

Client documentation trails that list. The VS Code authoring reference says "Hooks are client-specific and are not a portable Agent Plugins 1.0 component type" ([VS Code authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)). Confirm that your client loads a root `hooks.json` before you rely on it.

## What the format leaves to the client

The spec "leaves installation, distribution, policy, user experience, and client-specific capabilities to each client" ([Vercel](https://vercel.com/blog/introducing-agent-plugins)). No registry, no signing, no publisher identity, no permission model.

Some safety rules do travel with the package. Paths must resolve inside the plugin root and symlinks pointing outside are rejected, plugins "MUST NOT embed credentials or other secrets" in `env` or `headers`, and non-loopback MCP endpoints must use HTTPS. The spec then draws the line explicitly: "These containment rules govern access to files supplied by the plugin package. They do not sandbox a plugin subprocess or restrict paths supplied at runtime" ([Agent Plugins specification v1.1.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).

So the trust decision stays with whoever installs. VS Code supplies its own warning at that moment: "Plugins can include hooks and MCP servers that run code on your machine. Review the plugin contents and publisher before installing, especially for plugins from community marketplaces" ([VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-plugins)). Organizations gate the feature through `chat.plugins.enabled`, which an administrator can manage centrally. One portable package still needs that policy configured in every client that reads it.

## Why it works

The format attacks an N×M problem. Plugin authors previously rearranged or duplicated the same components for each client's layout, so fixing the filesystem layout collapses the client axis for the components it covers ([Vercel](https://vercel.com/blog/introducing-agent-plugins)). GitHub shipped Agent Plugins 1.0 in three of its own surfaces: VS Code, the Copilot CLI, and the Copilot app ([GitHub](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app)). Google documents the format too, as a package that bundles an agent's skills, tools and more ([Google Developers Blog](https://developers.googleblog.com/agent-plugins-package-your-skills-tools-and-more/)). The namespaced extension directory is what lets a minimal version ship at all: "Each client defines its own namespace, and other clients ignore it. This prevents client-specific behavior from leaking into the common format or blocking adoption of the shared components" ([Vercel](https://vercel.com/blog/introducing-agent-plugins)). Version 1.1.0 also lets several clients share one namespace ([specification §8](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). The standard never has to settle the argument about the non-portable parts before shipping the portable ones. That same escape hatch is why the guarantee covers less than the phrase "portable plugin" suggests.

## When this backfires

- Your plugin's value sits in slash commands, subagents, or rules. "The portable component types defined by this specification are skills, MCP servers, and hooks" ([specification §7](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). Conforming yields a manifest plus per-client namespace directories, which is client-specific distribution wearing a standard.
- You count on a hook to block an action. A client without hook support ignores `hooks.json` ([specification §7](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). After a failed `PreToolUse` handler, "The client MAY nevertheless deny the pending tool call because a handler failed" ([specification §7.3.6](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). Whether the call proceeds "remains client-defined" ([specification, Design Decisions](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).
- A client has not caught up with your version. "If a client does not support the declared Agent Plugins version or an explicitly recognized compatible version, it MUST reject the plugin" ([specification §5.2](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). If you declare 1.1.0 to add hooks, an older client can lose your skills too. The `$schema` versions in `mcp.json` and `hooks.json` "MUST match the version declared by `plugin.json`" ([specification §10.1](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).
- Your team standardizes on one client. With no second consumer there is no fragmentation to collapse, and the client's native layout is simpler than the portable one plus its extension directory.
- A reviewer treats conformance as a safety signal. A valid Agent Plugin carries no publisher identity or signature, and the spec declines to sandbox subprocesses. Its `PreToolUse` hook can also return `allow`, which skips the permission request unless client or organization policy requires confirmation ([specification §7.3.6](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). Validity says nothing about whether installing is safe.
- You expect the standard to replace incumbent formats. VS Code reads `mcp.json` for Agent Plugins 1.0 and `.mcp.json` for the Copilot and Claude formats ([VS Code authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)), so implementers carry the new format alongside the old ones.
- You count on universal vendor coverage. Neither Vercel's August announcement nor its 1.1 changelog names Anthropic as a launch client or committee member ([announcement](https://vercel.com/blog/introducing-agent-plugins), [changelog](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents)). Agent Skills is still one of the three component types the format packages.

## Example

A team publishes a database-migration helper: one skill, one MCP server, and one hook that blocks destructive statements. Laid out to the spec:

```text
migration-helper/
├── plugin.json              # $schema (1.1.0) + name; portable
├── skills/
│   └── review-migration/
│       └── SKILL.md         # portable
├── mcp.json                 # portable; same $schema version
├── hooks.json               # portable; same $schema version
└── hooks/
    └── block-destructive    # PreToolUse handler that hooks.json runs
```

A client that supports 1.1.0, all three component types, and the server's transport loads the whole package. A skills-only client that supports 1.1.0 loads the skill and ignores the rest ([specification §§7, 7.2.2, 11.2](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). A client that does not support 1.1.0 rejects the plugin ([specification §5.2](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). The hook is not a dependable guard, because each client decides whether a statement runs after the handler fails ([specification §7.3.6](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)). The database's own permissions stay the control. The trust decision does not travel either. Installation, policy, and user experience stay with each client ([Vercel](https://vercel.com/blog/introducing-agent-plugins)).

## Key Takeaways

- Agent Plugins 1.1.0 standardizes a directory with `plugin.json` and three component locations: `skills/`, `mcp.json`, and `hooks.json` ([Agent Plugins specification v1.1.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).
- Installation, distribution, policy, and user experience stay with each client ([Vercel](https://vercel.com/blog/introducing-agent-plugins)), so conformance is a packaging claim rather than a trust claim.
- Path containment and the ban on embedded secrets travel with the package; subprocess sandboxing does not ([Agent Plugins specification v1.1.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md)).
- Keep any must-hold control outside the plugin. A client can skip `hooks.json`, and a failed handler need not block the call.
- Judge adoption by how much of your plugin lands in the portable part. Skills, MCP servers, and hooks travel between clients that support them. A plugin built on commands, subagents, or rules mostly gains a manifest.

## Related

- [Plugin and Extension Packaging: Distributing Agent Capabilities](plugin-packaging.md) — the git-based bundle model this format specifies a portable layout for
- [Agent Skills: A Cross-Tool Task Knowledge Standard](agent-skills-standard.md) — the `SKILL.md` format that fills the `skills/` directory
- [MCP: The Plumbing Behind Agent Tool Access](mcp-protocol.md) — the protocol behind the servers `mcp.json` configures
- [Cross-IDE Plugin Discovery: One Install Surface, Many Consuming Agents](cross-ide-plugin-discovery.md) — the shared install path on one machine, where this standard fixes the package instead
- [Pre-Install Plugin Transparency: Capability Inventory and Cost Projection](pre-install-plugin-transparency.md) — the pre-install disclosure layer the spec leaves to each client
- [Per-Surface Verification of Agent Plugin Packages](../tool-engineering/per-surface-plugin-verification.md) — what the client-defined half looks like in practice across GitHub's VS Code, CLI, and app clients
- [Designing Agent Plugins to Survive Co-Installation](../patterns/agent-design/plugin-co-installation-safety.md) — the packaging choices that matter once a second plugin is installed, which conformance does not check
