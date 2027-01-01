---
title: "Gateway-Side Check for Loaded Organization Settings"
term: "Loaded-Settings Gateway Check"
description: "A Claude apps gateway key, added in Claude Code 2.1.340, refuses requests from people whose Claude Code has not loaded organization settings."
tags:
  - security
  - claude
  - agent-design
aliases:
  - managed.require_loaded_settings
  - require_loaded_settings
last_reviewed: 2026-12-11
maturity: emerging
applies_to: "claude-code@2.x"
---

# Gateway-Side Check for Loaded Organization Settings

> `require_loaded_settings` makes the Claude apps gateway refuse requests from people whose Claude Code has not loaded organization settings.

Canonical web edition: https://agentpatterns.ai/security/gateway-loaded-settings-check/ · CC BY 4.0

The Claude apps gateway is a self-hosted service that "sits between your developers' Claude Code clients and your model provider" ([gateway overview](https://code.claude.com/docs/en/claude-apps-gateway)). Claude Code 2.1.340, released December 8, 2026, added the `managed.require_loaded_settings` key to it. The key "refuses requests from people whose Claude Code hasn't loaded your organization's settings" ([changelog](https://code.claude.com/docs/en/changelog#2-1-340)).

Use it to stop requests from gateway users who run without your settings, once you have tried it against the clients you support. Do not count it as a security boundary. That is this page's judgment, since the one description this page found does not say how the gateway decides that settings are loaded.

## What is already enforced

The key sits beside two controls that are documented in more detail:

| Control | Checked by | Documented behavior |
|---|---|---|
| Startup fetch | Client | A client signed in through the gateway waits for its settings fetch before the session starts ([server-managed settings](https://code.claude.com/docs/en/server-managed-settings#fetch-and-caching-behavior)) |
| Model allowlist | Gateway, at `/v1/messages` | A denied model returns `400` "regardless of what the client sends" ([configuration reference](https://code.claude.com/docs/en/claude-apps-gateway-config#managed)) |

When the gateway is unreachable at startup, signed-in sessions exit with an error "after about 10 seconds rather than starting without their settings" ([gateway overview](https://code.claude.com/docs/en/claude-apps-gateway#whats-enforced-on-developers)). An ended sign-in can go another way. If the gateway answers an attended interactive launch with a `401` and `forceRemoteSettingsRefresh` is off, the session opens signed out of the gateway until the user runs `/login` ([fail-closed startup](https://code.claude.com/docs/en/server-managed-settings#enforce-fail-closed-startup)).

By its name, the key belongs in the `managed` block, which holds policies keyed on identity provider groups or email domain. The [configuration reference](https://code.claude.com/docs/en/claude-apps-gateway-config#managed) does not list it.

## Why it works

The gateway [sits on the request path](https://code.claude.com/docs/en/claude-apps-gateway), so it can decline a request without relying on the client to stop itself. The model allowlist uses that position to [reject a denied model](https://code.claude.com/docs/en/claude-apps-gateway-config#managed) whatever the client sends. The new check needs a different input. A model name arrives in the request, but [the CLI applies settings](https://code.claude.com/docs/en/claude-apps-gateway#whats-enforced-on-developers) on the developer's machine, and no page cited here names the signal the gateway reads.

## What is not documented

As of December 11, 2026, the gateway overview, configuration reference, and [deployment guide](https://code.claude.com/docs/en/claude-apps-gateway-deploy) do not name the key. Those pages leave open:

- how the gateway decides that a client loaded settings
- what a refused developer sees, and how you diagnose it
- the default and the accepted values
- which requests it covers
- what happens to older clients

## When this backfires

- Your concern is an unreachable gateway or which models developers can call. The two controls above already address those, and an untested refusal adds lockout risk.
- A developer with their own provider credential can bypass the check. The gateway "doesn't enforce that the only route to a model goes through it" ([deployment guide](https://code.claude.com/docs/en/claude-apps-gateway-deploy)). Closing that route is a network policy decision, and blocking `api.anthropic.com` also breaks the WebFetch domain safety check. For Claude Code on managed devices, `allowedProviders: ["gateway"]` refuses sessions that are not set up for a gateway ([client-side managed settings](https://code.claude.com/docs/en/claude-apps-gateway-config#client-side-managed-settings), v2.1.285 or later).
- A modified client is the threat. The CLI still applies the policy, and Anthropic's server-managed settings docs say a user who can run a modified client "can bypass any client-side control" ([security considerations](https://code.claude.com/docs/en/server-managed-settings#security-considerations)). No page cited here says this check detects one.
- Some users match no policy. They get "no managed settings" ([configuration reference](https://code.claude.com/docs/en/claude-apps-gateway-config#managed)), and what the check does with such a user is unstated.
- Your developers use Claude Desktop. Its Cowork and Chat sessions "don't fetch the gateway policy" ([gateway overview](https://code.claude.com/docs/en/claude-apps-gateway#deliver-policy-to-claude-desktop-sessions)). Whether the check refuses those sessions is open, so try them first.

## Rolling it out

This is advice from this page, not vendor guidance:

1. Upgrade every gateway replica to 2.1.340 or later before you add the key. An older gateway refuses to start on some newer keys, such as [`policy_mode`](https://code.claude.com/docs/en/claude-apps-gateway-config#apply-every-matching-policy).
2. Give every user settings to load, with a `match: {}` catch-all policy that holds them.
3. Enable the key on a non-production gateway. Try each client you support, including `claude -p`, Agent SDK sessions, Claude Desktop, and your oldest permitted version.
4. Record what a refused client shows and hand it to whoever answers developer support.
5. Keep a config change that removes the key ready to deploy.

## Example

This catch-all setup is trimmed from the [configuration reference](https://code.claude.com/docs/en/claude-apps-gateway-config#managed). The last policy matches everyone who authenticated, so no user is left without settings. The new key is left out because no page cited here shows its value.

```yaml
managed:
  policies:
    - match: { groups: [eng-contractors] }
      cli:
        availableModels: [claude-sonnet-4-6]
    - match: {}
      cli:
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        enforceAvailableModels: true
```

## Key Takeaways

- Pair the key with egress rules, which close the direct route to the provider that it cannot see.
- Treat lockout risk as unmeasured until a test gateway has seen each client you support.
- Check policy coverage before you turn it on, since an unmatched user has nothing to load.

## Related

- [Fail-Closed Remote Settings Enforcement](fail-closed-remote-settings-enforcement.md) — the client-side startup check this sits beside
- [Runtime Control Path Coverage](runtime-control-path-coverage.md) — a gateway checks only the actions that cross it
- [Client-Keyed Gateway Controls](../patterns/agent-design/client-keyed-gateway-controls.md) — which request attributes a gateway control can trust
- [Gateway Hint Headers for Routing and Budgeting Agent Calls](../patterns/agent-design/gateway-hint-headers.md) — facts a client declares to a gateway, and why they are not authorization
