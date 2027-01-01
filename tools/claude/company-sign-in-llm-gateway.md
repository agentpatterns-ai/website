---
title: "Claude Code Company Sign-In to an LLM Gateway (inferenceIdpOidc)"
description: "From Claude Code 2.1.347, inferenceIdpOidc signs developers in to an LLM gateway that accepts tokens from an OpenID Connect identity provider."
tags:
  - claude
  - security
aliases:
  - identity-provider sign-in for Claude Code
  - Claude Code company sign-in
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-16
status: current
---

# Claude Code Company Sign-In to an LLM Gateway (inferenceIdpOidc)

> From Claude Code 2.1.347, `inferenceIdpOidc` lets developers sign in with company accounts to an LLM gateway that accepts your identity provider's tokens.

Canonical web edition: https://agentpatterns.ai/tools/claude/company-sign-in-llm-gateway/ · CC BY 4.0

Claude Code 2.1.347 (December 14, 2026) added the path. The changelog entry reads: "Added company sign-in through device management: set `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` in managed settings, and people sign in through your identity provider with no `apiKeyHelper` script" ([changelog 2.1.347](https://code.claude.com/docs/en/changelog#2-1-347)).

It fits an organization where all of these hold ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)):

- Developers reach an LLM gateway through `ANTHROPIC_BASE_URL`.
- The gateway accepts tokens from your identity provider.
- The identity provider is an OpenID Connect provider that does not require a client secret. The guide names Microsoft Entra ID and Okta.

## What the two settings do

`ANTHROPIC_BASE_URL` in the `env` block is the gateway's address, which must start with `https`. `inferenceIdpOidc` names the identity provider. This example from the settings reference sets a client ID and an issuer URL ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)):

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://llm-gateway.example.com"
  },
  "inferenceIdpOidc": {
    "clientId": "YOUR_CLIENT_ID",
    "issuer": "https://login.microsoftonline.com/YOUR_TENANT_ID/v2.0"
  }
}
```

`clientId` is required. `issuer` is required unless you set both `authorizationUrl` and `tokenUrl`. By default Claude Code sends the gateway an ID token, whose audience is your client ID. If your gateway needs an access token, set `bearerTokenType` to `"access_token"` and supply `scopes`. That token's audience is your gateway ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)).

## What the developer sees

On each computer the developer signs in from one of two places ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)):

- Terminal: run `claude`, then `/login` if the sign-in screen does not open by itself. Press Enter and sign in on the page that opens in the browser.
- VS Code: send a message, then click **Cloud gateway** and **Sign in** on the sign-in screen that opens.

After that, the `Gateway sign-in` line in `/status` names their account ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)). If the line says `not signed in`, they run `/login` ([connect guide](https://code.claude.com/docs/en/llm-gateway-connect#check-for-an-existing-configuration)).

## What changes from apiKeyHelper

| | `apiKeyHelper` | Company sign-in |
|---|---|---|
| Who obtains the credential | A shell command you supply ([settings reference](https://code.claude.com/docs/en/settings-reference#apikeyhelper)) | Claude Code, through a browser sign-in at your identity provider ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)) |
| What the gateway receives | The command's output, as both `X-Api-Key` and `Authorization: Bearer` ([settings reference](https://code.claude.com/docs/en/settings-reference#apikeyhelper)) | Only the sign-in's token. Claude Code does not send the developer's own API key, auth token, helper output, or claude.ai login ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)) |
| What you maintain | The command, and whatever it fetches from, such as a vault ([connect guide](https://code.claude.com/docs/en/llm-gateway-connect#rotate-credentials-with-apikeyhelper)) | An app registration, a redirect address, and token validation at the gateway ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)) |

## Why it works

A per-developer gateway key is a second record of who someone is. You issue one to each person, and it is what makes per-developer usage attribution and individual offboarding work ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#issue-developer-credentials)). With company sign-in the gateway validates a token from the identity provider that already holds that record. The rollout guide drops the per-developer keys for this path and asks you to issue one key, to test the gateway with.

## Who controls access and session length

- The identity provider decides who can sign in. You assign the application to the users or groups who can use the gateway. Microsoft Entra ID lets everyone in your tenant sign in until you restrict the application ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)).
- The gateway decides which tokens work. You configure it to check the `aud` claim. "Without that check, the gateway also accepts tokens that your identity provider issued for other applications" ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)).
- Session length is an open question. The default `scopes` include `offline_access` ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)), but the pages cited here do not say how long a sign-in lasts, or how soon removing a person at the identity provider stops their requests. Measure both against your own gateway before you write an offboarding runbook.

## Where the settings can live

The key is read only from a source on the machine ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)):

| Source | Read? |
|---|---|
| `managed-settings.json`, which has a [system path on macOS, Linux and WSL, and Windows](https://code.claude.com/docs/en/managed-settings#where-each-mechanism-stores-the-policy) | Yes |
| macOS configuration profile (plist) | Yes |
| Windows `HKLM` registry | Yes |
| Windows `HKCU` per-user registry policy | No |
| Server-managed settings | No |
| `policyHelper` output | No. Set it in the MDM policy or file that names the helper |

If a machine has a managed settings file and an MDM policy that sets any policy key, Claude Code ignores login keys in the file. `inferenceIdpOidc` is a login key, so on that machine it belongs in the MDM policy ([managed settings](https://code.claude.com/docs/en/managed-settings#which-managed-source-supplies-login-keys)).

## Rolling it out to one group first

The order below is this page's suggestion. The individual steps come from the sources linked.

1. Register Claude Code as a native or public client and add the redirect address. Entra ID takes `http://127.0.0.1/gateway-sign-in/callback`. Okta, or another provider that requires an exact port, needs a port in the address and the same number in `redirectPort` ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)).
2. Turn on the `aud` check at the gateway before any client uses the path.
3. Deploy the settings to the pilot group only. With a file or MDM profile, you give one group a different policy by [deploying a different file or profile to that group](https://code.claude.com/docs/en/managed-settings#choose-a-delivery-mechanism).
4. Have one pilot developer sign in and check that `/status` names their account.
5. Leave the existing credential in place on machines below 2.1.347 until they update. Earlier versions ignore `inferenceIdpOidc` ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)).

## When this backfires

- Nobody is at the machine to sign in. For CI runners, self-hosted runners and similar machines, the guide says to omit `inferenceIdpOidc`, and to give CI runners a credential in its place ([rollout guide](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)).
- The session selects a cloud provider through a variable such as `CLAUDE_CODE_USE_BEDROCK`. Claude Code then ignores the key ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)).
- Your developers work in Claude Desktop. It ignores this key and reads one of the same name from its own configuration ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)).
- The gateway expects a key in `x-api-key`, or an `Authorization` value you inject with `ANTHROPIC_CUSTOM_HEADERS`. With company sign-in, `Authorization` carries the sign-in's token, and Claude Code drops a custom `Authorization` or `x-api-key` header ([gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol#request-headers)). It does not send the developer's own API key or `apiKeyHelper` output ([settings reference](https://code.claude.com/docs/en/settings-reference#inferenceidpoidc)).

This path is separate from signing in to a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), Anthropic's self-hosted gateway. That sign-in is configured with [`forceLoginGatewayUrl`](https://code.claude.com/docs/en/settings-reference#forcelogingatewayurl).

## Key Takeaways

- If `inferenceIdpOidc` is in `managed-settings.json` and nobody is offered the company sign-in, check the machine for an MDM policy. One that sets any policy key makes Claude Code ignore login keys in the file.
- Keep a non-interactive credential for CI, and keep the old one for clients below 2.1.347, before you take `apiKeyHelper` out of a shared policy.
- The audience to check at the gateway follows `bearerTokenType`: your client ID for the default ID token, the gateway for an access token.
- Time an offboarding with a test account. The pages cited here give no figure for how soon a removed person's requests stop.

## Related

- [Claude Code Enterprise Admin Console Settings and Hooks](enterprise-admin-console-settings.md) — the console-delivered route to an organization's gateway, with its own sign-in
- [Managed Settings Drop-In Directory](managed-settings-drop-in.md) — how to split the file-based policy that can carry these keys
- [Gateway-Side Check for Loaded Organization Settings](../../security/gateway-loaded-settings-check.md) — a control on the Claude apps gateway, the other gateway sign-in path
- [Workload Identity Federation for Agent Runtimes](../../security/workload-identity-federation-for-agents.md) — the OIDC route for runtimes where no person signs in
