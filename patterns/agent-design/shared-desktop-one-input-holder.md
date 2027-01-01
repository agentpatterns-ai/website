---
title: "Shared Agent Desktop: One Input Holder at a Time"
term: "Shared Agent Desktop"
description: "When a person and an agent share a sandbox desktop, a one-holder input lock covers only its own path. Check every other input route and guard the viewer link."
tags:
  - agent-design
  - security
  - tool-agnostic
aliases:
  - shared sandbox desktop input control
  - single input holder for agent desktops
last_reviewed: 2027-01-01
maturity: emerging
---

# Shared Agent Desktop: One Input Holder at a Time

> A one-holder input lock on a shared agent desktop covers its own path; check other routes, such as `adb`.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/shared-desktop-one-input-holder/ · CC BY 4.0

Streaming a sandbox desktop to a person lets them watch an agent's graphical work and step in. Before you rely on a handoff button, list every route that can click or type, and decide who may use each.

The dated example here is Vercel's [screen-relay](https://github.com/vercel-labs/screen-relay), a Vercel Labs experiment announced for Vercel Sandbox on 7 December 2026 ([changelog](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser-or-chat-client)). Its browser viewer follows a single-holder rule: one viewer or agent controls input at a time.

## The handoff

The viewer opens with control in the Vercel image's documented flow. An agent's commands then return `busy` until you choose **Release control**, and you choose **Take control** to take input back ([desktop streaming docs](https://vercel.com/docs/sandbox/examples/desktop-streaming)). Screenshots still work while another controller holds input ([README](https://github.com/vercel-labs/screen-relay#how-it-works)).

The default has changed between versions. In 0.1.1 the viewer opened view-only, and 0.1.3 gave the first viewer control when input is idle ([changelog](https://github.com/vercel-labs/screen-relay/blob/main/CHANGELOG.md)).

## Choose an input model

The same vendor ships or documents three arrangements. The last column is editorial judgment rather than source guidance.

| Model | How input works | Plausible fit |
|---|---|---|
| Single holder (browser viewer) | Release and take back ([docs](https://vercel.com/docs/sandbox/examples/desktop-streaming)) | Handoffs for a login or a risky step |
| Shared, no handoff (Vercel MCP desktop in a chat client) | You use mouse and keyboard while the agent clicks and types on the same screen ([changelog](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser-or-chat-client)) | Attended, turn-by-turn work |
| Watch-only (open-source MCP Apps example, by default) | The viewer watches and sends no input ([docs](https://vercel.com/docs/sandbox/examples/desktop-streaming#stream-the-desktop-into-claude-chatgpt-and-other-apps)) | Review without intervention |

The chat variant gives each thread its own desktop. Stopping it keeps its files, and closing it deletes the desktop and its files ([changelog](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser-or-chat-client)).

## Why it works

The session tracks one input owner. A second controller gets `busy` ([docs](https://vercel.com/docs/sandbox/examples/desktop-streaming#troubleshoot-the-desktop)), so the agent learns it does not hold input. The likely benefit is that keystrokes and pointer moves from two drivers do not interleave on one screen. That is reasoning about a shared pointer and keyboard focus, and none of the sources cited here measures it.

## When this backfires

- A second input route exists. On the Android image the agent runs `adb`, and its commands work while the viewer has control ([Android docs](https://vercel.com/docs/sandbox/examples/android#let-an-agent-control-the-phone)). Taking control in the viewer does not stop the agent there. The MCP example also runs a [`desktop_action` tool](https://github.com/vercel-labs/screen-relay/tree/main/examples/mcp-app#desktop-and-browser-tools) as a sandbox command. By inference, that route and a shell driving the display directly sit outside the lock too.
- Nobody is watching. An open viewer that holds control leaves the agent on `busy` until someone releases it or closes the tab.
- You correct the agent often. Under a single holder, each correction means taking control and releasing it again. Shared input is likely the better fit for that work.

## Treat the viewer link as a secret

Anyone with a session's viewer link can view and control its desktop. Vercel says to keep links and tokens out of recordings, repositories and model-visible messages ([docs](https://vercel.com/docs/sandbox/examples/desktop-streaming#start-a-desktop)). Each desktop has one token and no separate user identities. To replace an exposed token, the Vercel docs say to stop the desktop and start it again ([limits](https://vercel.com/docs/sandbox/examples/desktop-streaming#limits)).

The upstream README describes further link controls ([README](https://github.com/vercel-labs/screen-relay#how-it-works)). `screen-relay share` mints a read-only link that expires in 10 minutes, `--control` adds input, and `screen-relay revoke` ends grants. It says `screen-relay rotate` replaces the host token without stopping desktop apps. On a token-protected session, `up` also prints a single-use `#join=` link that gives full viewer access without exposing the token. Check which of these your installed version supports.

For reproducible runs, pin a version tag or image digest, because the `latest` image tag is rebuilt daily ([changelog](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser-or-chat-client)).

## Example

The documented browser flow, from the [desktop streaming docs](https://vercel.com/docs/sandbox/examples/desktop-streaming#start-a-desktop):

```bash
sandbox create --name desktop --timeout 30m -p 8080 \
  --image vercel-labs/screen-relay/sandbox-desktop:latest
sandbox exec desktop -- screen-relay up -d --public $(sandbox domain desktop 8080)
```

The second command prints a link of the form `https://your_sandbox_domain.vercel.run/#token=your_token`. Open it, then choose **Release control** and ask the agent to use screen-relay. You watch while it works, and you choose **Take control** to get the mouse and keyboard back.

## Key Takeaways

- A handoff button governs one input path. Audit `adb`, shell and automation tools separately.
- Pick single holder, shared input or watch-only by who is attending and what a collision would cost.
- Send a read-only, expiring grant to people who only need to look, where your version offers one.
- Check who holds input when the viewer opens on your version before you script an agent against it.

## Related

- [Browser Credential Handoff](../../security/browser-credential-handoff.md) — exclusive human control at a login wall
- [Remote Session Control for Local CLI Agents](remote-session-control.md) — steering a session through messages and approvals instead of a shared screen
- [Computer Use as the Last Integration Tier](computer-use-last-integration-tier.md) — when to drive a graphical interface at all
- [Locked-Desktop Agent Safeguards](../../security/locked-desktop-agent-safeguards.md) — controls for an agent acting on an unattended desktop
- [Lethal Trifecta Threat Model](../../security/lethal-trifecta-threat-model.md) — the risk of an agent-driven, logged-in desktop
