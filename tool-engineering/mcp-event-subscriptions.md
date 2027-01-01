---
title: "MCP Event Subscriptions: A Trust Model for Event-Woken Sessions"
term: "MCP Event Subscriptions"
description: "An MCP event subscription lets a server's events start Claude Code working in an open session. Decide who can publish, what you approve, and when it ends."
tags:
  - tool-engineering
  - claude
  - mcp
  - security
aliases:
  - "MCP events"
  - "MCP server event subscriptions"
last_reviewed: 2026-12-24
maturity: emerging
---

# MCP Event Subscriptions: A Trust Model for Event-Woken Sessions

> An MCP event subscription lets a server's event start Claude working in your open session, with your current permissions.

Canonical web edition: https://agentpatterns.ai/tool-engineering/mcp-event-subscriptions/ · CC BY 4.0

Claude Code can [subscribe to events from an MCP server](https://code.claude.com/docs/en/mcp#mcp-events), such as a finished build, and start working when one arrives. The feature is in public beta and "may change". The [changelog for 2.1.349](https://code.claude.com/docs/en/changelog#2-1-349) lists it as an opt-in beta on Pro, Max and Ultra. Use it when you trust the server and can keep the session open.

## Conditions

The [MCP events documentation](https://code.claude.com/docs/en/mcp#mcp-events) lists these requirements:

| Area | Requirement |
|------|-------------|
| Version | Claude Code v2.1.345 or later, started with `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1` |
| Account | claude.ai sign-in on a Pro, Max, or Ultra plan |
| Session | Local, interactive terminal session with Code Mode off |
| Connection | No LLM gateway, and feature-flag fetching on |
| Model | One that supports auto mode |
| Server | HTTP or stdio server on MCP protocol revision 2026-07-28 that you add yourself (claude.ai connectors are not supported yet) |

## Decide the trust model before you subscribe

### Who can put text in front of Claude

The documentation says to subscribe only to events from servers you trust. An event ["can contain text that other people wrote to steer Claude"](https://code.claude.com/docs/en/mcp#mcp-events), which is prompt injection. Trusting the server is therefore only half the question. Anyone who can write into the system behind it, such as a commit message that lands in a build log, may be able to reach your session.

The [MCP Events extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md) (SEP-3415, status Final) says payloads "MUST be treated with the same caution as tool results". It also says clients should sanitize or sandbox them, and servers should keep them minimal. The Claude Code documentation does not say how it marks or sanitizes a payload, so do not count on either.

### What your approval covers

Claude asks for permission to subscribe. Claude Code [does not auto-approve a subscription in any permission mode](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves), and Claude cannot subscribe in `bypassPermissions` or `dontAsk`.

The documented prompt is for the subscription, and the documentation describes no prompt per event. Claude [can act on an event with your current permissions](https://code.claude.com/docs/en/mcp#mcp-events) while you are away. The extension states that [receipt of an event does not authorize action](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md). Narrow your permissions before you subscribe.

### When the subscription ends

Ask Claude to stop it, or run `/tasks`, select it, and press `x`. Exiting Claude Code or running `/clear` also ends it. Claude [stops responding to events after 20 responses without a message from you](https://code.claude.com/docs/en/mcp#mcp-events), and a message from you resumes it.

The same documentation requires a local terminal session. The [2.1.352 changelog](https://code.claude.com/docs/en/changelog#2-1-352), however, says subscriptions no longer end after 30 minutes in Remote Control, VS Code and Claude Desktop sessions. Test your own surface before you depend on it.

## Subscription, channel, or schedule

| Mechanism | What starts the work | Fits when |
|-----------|----------------------|-----------|
| Event subscription | An event you approved by subscribing, from a server on revision 2026-07-28 | A trusted server publishes the event and you keep the session open |
| [Channel](push-event-mcp-channels.md) | A message the server pushes, after you [opt in with `--channels`](https://code.claude.com/docs/en/channels#security) | Chat bridges and webhooks. A channel server on revision 2026-07-28 [can't deliver messages](https://code.claude.com/docs/en/mcp#push-messages-with-channels) on the v2 client runtime outside compatibility mode |
| [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) | A timer in the session | Quick polling. Recurring tasks expire after 30 days |
| [Cloud routine](../tools/claude/cloud-scheduled-routines.md) | A cloud-side schedule or trigger | Work that must [run without your machine](https://code.claude.com/docs/en/scheduled-tasks) |

## Why it works

Claude [starts working when an event arrives](https://code.claude.com/docs/en/mcp#mcp-events), so the model does not need turns to check for the change. The work starts in the session you already have, with its context. This is an inference from the design, and neither source measures tokens or latency saved.

The saving is in model turns, and the client may still poll. The extension [defines poll, push, and webhook delivery](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md), and in poll mode latency is bounded by the polling interval. The Claude Code documentation does not say which modes it supports.

## When this backfires

- Unattended runs lasting days. Exiting ends the subscription, and the 20-response stop pauses it. A [cloud routine](../tools/claude/cloud-scheduled-routines.md) suits that work better.
- Self-triggering work. If Claude's fix starts another build that publishes another event, the loop can run until the 20-response stop. The documentation describes no rate limit.
- Third-party text meeting broad tools. A payload that carries comments or log lines into a session with private data and network access completes the [lethal trifecta](../security/lethal-trifecta-threat-model.md).
- Treating an event as the current state. The extension tells agents to [tolerate duplicate and out-of-order events](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md), so re-read the real status with a tool before acting.
- Ineligible setups. API key sign-in, Team and Enterprise plans, LLM gateways, and claude.ai connectors fall outside the listed requirements.

## Example

The [documented setup](https://code.claude.com/docs/en/mcp#mcp-events) starts Claude Code with events turned on:

```bash
CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude
```

Then ask Claude which MCP events it can subscribe to, name one, and approve the prompt:

```text
Subscribe to build.finished for the main branch
```

`build.finished` works only if a connected server offers that event.

## Key Takeaways

- Count everyone who can write into the server's upstream as a possible author of the text Claude reads.
- Set permissions for the worst event the source could send, before you approve the subscription.
- Plan for the subscription to end. For work that must outlive the session, use a routine.

## Related

- [Push-Event MCP Channels](push-event-mcp-channels.md) — push through a channel, gated by a sender allowlist
- [Lethal Trifecta Threat Model](../security/lethal-trifecta-threat-model.md) — why event text plus private data plus egress is unsafe
- [Event-Driven Agent Routing](../patterns/agent-design/event-driven-agent-routing.md) — status changes that route work between handlers
- [Cloud Scheduled Routines](../tools/claude/cloud-scheduled-routines.md) — runs that do not need your machine
- [Channels Permission Relay](../tools/claude/channels-permission-relay.md) — answer permission prompts from another device
