---
title: "Workload Identity Federation for Agent Runtimes"
term: "Workload Identity Federation"
description: "Replace long-lived AI provider API keys with short-lived OIDC tokens minted from the runtime's existing workload identity; scope the trust rule narrowly or federation widens access."
tags:
  - security
  - claude
aliases:
  - workload identity federation for AI agents
  - keyless authentication for agent runtimes
  - OIDC federation for Claude API
last_reviewed: 2026-12-02
maturity: established
---

# Workload Identity Federation for Agent Runtimes

> Replace long-lived API keys with short-lived tokens minted from the runtime's existing workload identity — making the federation trust rule a security boundary.

Canonical web edition: https://agentpatterns.ai/security/workload-identity-federation-for-agents/ · CC BY 4.0

Learn it hands-on: [Keys That Expire in Minutes](https://learn.agentpatterns.ai/security/keys-that-expire-in-minutes/) — guided lesson with quizzes.

A static `sk-ant-...` API key is the highest-blast-radius credential on an agent runtime — leakable from logs, hooks, and transcripts, with rotation cadences that never match incident timelines. Workload Identity Federation (WIF) removes the key: the workload presents a signed OIDC JWT from an identity provider it already runs inside, and Anthropic mints a short-lived access token bound to a service account. [[Source]](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation)

Anthropic is not the only vendor on this pattern. Vercel runs the same short-lived-token model across more than 100 agent connectors and can scope a token to a single repository with read-only permissions. It prices that access at $3 per 1,000 token requests on its Pro plan ([The end of credential sprawl for agents](https://vercel.com/blog/the-end-of-credential-sprawl-for-agents)). Vercel restated the same replace-the-static-key case on 2026-10-22 ([Death to long-lived static credentials](https://vercel.com/blog/death-to-long-lived-static-credentials)). Vercel Connect extends the same model to AWS through a managed connector: "At runtime, apps and agents exchange their OIDC identity for temporary AWS STS credentials, with no keys to rotate." ([Vercel Connect adds a managed AWS connector](https://vercel.com/changelog/vercel-connect-adds-a-managed-aws-connector)).

GitHub is working the same problem from the permission side. Its 2026-10-13 changelog adds `repository_creation:write`, so automation that creates repositories no longer needs `repository_administration:write` and the deletion and transfer rights bundled with it. `installation_repositories:write` lets an App or fine-grained PAT add or remove a repository from an installation, where previously only the coarse `repo` scope worked. GitHub says the permission "allows organizations to build automation that controls which repositories are accessible to which GitHub Apps without relying on an administrator's PAT with broad permissions". The same release adds `offline_access` support for GitHub Apps, so developers who disabled token expiration can move back to short-lived rotating tokens in stages ([GitHub App improvements for least privilege and management](https://github.blog/changelog/2026-10-13-github-app-improvements-for-least-privilege-and-management)). Since 2026-12-18, [workload federation for GitHub Apps](github-app-workload-federation.md) has been in public preview, so a trusted Actions workflow can use an OIDC token to authenticate as a private App owned by the same organization ([GitHub Changelog](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials)).

## The federation contract

Three resources express the trust contract:

| Resource | Anthropic ID | Role |
|----------|-------------|------|
| Federation issuer | `fdis_...` | Registers an OIDC provider URL plus a JWKS source (discovery, explicit URL, or inline keys) |
| Service account | `svac_...` | The non-human identity the minted token acts as; lives at the org and joins workspaces |
| Federation rule | `fdrl_...` | "When a JWT from issuer X has claims that look like Y, mint a token for service account Z with scope S" |

The workload presents its IdP-issued JWT to `POST /v1/oauth/token` using the [RFC 7523 `jwt-bearer` grant](https://www.rfc-editor.org/rfc/rfc7523), citing the rule ID. Anthropic verifies the signature against the registered JWKS, matches claims against the rule, and returns an `sk-ant-oat01-...` token scoped to the matched service account and workspace. [[Source]](https://platform.claude.com/docs/en/manage-claude/wif-reference)

```mermaid
sequenceDiagram
    participant Workload
    participant IdP as Identity Provider
    participant Anthropic
    Workload->>IdP: Request identity token (ambient)
    IdP-->>Workload: Signed JWT (iss, sub, aud, exp)
    Workload->>Anthropic: POST /v1/oauth/token (assertion=JWT, rule_id, ...)
    Anthropic->>IdP: Fetch JWKS (or use inline keys)
    Anthropic->>Anthropic: Match JWT claims against rule
    Anthropic-->>Workload: sk-ant-oat01-... + expires_in
    Workload->>Anthropic: API request (Authorization: Bearer)
```

## The five environment variables

The Anthropic SDKs read these and run the exchange with no constructor arguments. Ship one container image, then inject federation parameters per environment. [[Source]](https://platform.claude.com/docs/en/manage-claude/wif-reference)

| Variable | Required | Role |
|----------|----------|------|
| `ANTHROPIC_FEDERATION_RULE_ID` | Yes | `fdrl_...` ID of the rule to evaluate |
| `ANTHROPIC_ORGANIZATION_ID` | Yes | UUID of your Anthropic organization |
| `ANTHROPIC_SERVICE_ACCOUNT_ID` | Yes | `svac_...` ID of the target service account |
| `ANTHROPIC_IDENTITY_TOKEN_FILE` | One of `_TOKEN_FILE` or `_TOKEN` | Path to the JWT; re-read on every refresh so rotated projected tokens are picked up |
| `ANTHROPIC_WORKSPACE_ID` | Conditional | `wrkspc_...` ID; required when the rule covers more than one workspace. Added in Claude Code v2.1.141 (2026-05-13) as the per-exchange workspace scoping signal |

[[Source: Claude Code changelog]](https://code.claude.com/docs/en/changelog)

## Scoping pitfalls that widen access

WIF replaces secret sprawl with a trust-policy design problem. The rule deciding which JWTs may act as a service account is now part of the threat model. Four pitfalls recur.

Broad `subject_prefix` matches more than intended. On GitHub Actions, `repo:your-org/*` matches every repo and, without a `ref` constraint, accepts `pull_request` runs from forks. Any external contributor opening a PR can obtain a federated token. Pin to a single repository and protected branch, and add `repository_owner` under `claims` as defense in depth. [[Source]](https://platform.claude.com/docs/en/manage-claude/wif-providers/github-actions)

A missing `audience` widens to default tokens. On Kubernetes, `system:serviceaccount:*` matches every pod. Without an `audience` matcher the rule also accepts the default-audience tokens every pod has projected. Set audience on both the rule and the pod's `serviceAccountToken` projection. [[Source]](https://platform.claude.com/docs/en/manage-claude/wif-providers/kubernetes)

CEL conditions are now a security boundary. Anthropic supports a [CEL](https://cel.dev/) expression for complex claim logic, but warns: "an expression that evaluates to `true` for more inputs than intended grants broader access than intended. Prefer the static matchers when they express your constraint." [[Source]](https://platform.claude.com/docs/en/manage-claude/wif-reference)

API keys silently shadow federation during migration. `ANTHROPIC_API_KEY` outranks the federation env vars. A leftover key in CI secrets, container env, or shell profile means the workload still authenticates statically. Worse, `ANTHROPIC_API_KEY=""` still wins. Unset it, do not blank it. Confirm with `ant auth status`. [[Source]](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation)

## Token lifetime bounds blast radius

The minted token's lifetime is `min(rule.token_lifetime_seconds, 2 × JWT_remaining)` with a 60-second floor; default 3600s. The second bound prevents the Anthropic token from outliving the upstream identity. The SDK refreshes at `exp − 120s` (advisory) and `exp − 30s` (mandatory). [[Source]](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation)

A leaked `sk-ant-oat01-...` expires in minutes; a leaked static key works until manual rotation, from any network the attacker controls.

## When federation is not worth the complexity

WIF is qualified, not unconditional. A small team on a single fixed host can match the blast-radius reduction with vault-rotated keys via a wrapper script ([Scoped Credentials via Proxy](scoped-credentials-proxy.md)). Federation adds three resources and a trust policy an unfamiliar team can mis-scope into a worse posture than a well-rotated key. It earns its complexity when the runtime already has an ambient workload identity (Kubernetes service account, AWS IRSA, GitHub Actions OIDC) shared across multiple workloads.

WIF also does not close the workload attestation gap. Token exchange verifies the JWT signature and matches its claims, but does not attest that the workload presenting the token is the one it claims to be. That must be solved at the IdP layer, which most organizations have not done. A service account scoped too broadly means WIF "will faithfully mint a valid Anthropic token for the wrong workload." Treat WIF as authentication for one destination, not a substitute for an attested workload-identity program. [[Source: Aembit]](https://aembit.io/blog/anthropic-workload-identity-federation-what-it-gets-right-and-what-it-still-doesnt-solve/)

## Key Takeaways

- Static `sk-ant-...` API keys are the highest-blast-radius credential on an agent runtime; federation replaces them with tokens that expire in minutes.
- The trust contract is three resources (issuer, service account, rule); the rule's `match` block is now itself a security boundary.
- `ANTHROPIC_WORKSPACE_ID` is required only when the federation rule covers more than one workspace — added in Claude Code v2.1.141 to make per-exchange workspace scoping explicit.
- Pin `subject_prefix` narrowly, always set `audience`, prefer static matchers over CEL, and unset (do not blank) `ANTHROPIC_API_KEY` before declaring migration complete.
- Token lifetime is capped at `2 × JWT_remaining`, so a leaked federated token cannot outlive the upstream workload identity it was derived from.

## Related

- [Scoped Credentials via Proxy Outside the Agent Sandbox](scoped-credentials-proxy.md) — Complementary pattern for credential isolation when federation is not available
- [Secrets Management for Agent Workflows](secrets-management-for-agents.md) — Broader credential injection patterns for agent runtimes
- [Credential Hygiene for Agent Skill Authorship](credential-hygiene-agent-skills.md) — Keep credentials out of skill files at authoring time
- [Lethal Trifecta Threat Model](lethal-trifecta-threat-model.md) — Removing credentials from agent-readable surfaces closes one leg of the trifecta
- [The Post-Authorization Execution Trust Gap in Remote MCP](post-authorization-execution-trust-gap.md) — What a short-lived token still fails to establish about the workload on the far side of the call
- [Per-Caller Identity: Who an Agent's Tool Call Acts As](per-caller-identity-for-agent-tool-calls.md) — The other direction: which principal a tool call presents to the external system it reaches
- [GitHub App Workload Federation for Agent Workflows](github-app-workload-federation.md) — The same idea applied to authenticating as a GitHub App from Actions
