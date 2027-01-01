---
title: "GitHub Actions OIDC for Agent Workflows (GitHub App Workload Federation)"
term: "GitHub App Workload Federation"
description: "In public preview, an organization's Actions workflows can use its private GitHub App via OIDC with no stored private key. Omit id-token: write in agent jobs."
tags:
  - security
  - tool-agnostic
  - github-actions
aliases:
  - keyless GitHub App authentication in Actions
  - GitHub App federated credentials
  - create-github-app-token without a private key
last_reviewed: 2026-12-20
maturity: emerging
---

# GitHub Actions OIDC for Agent Workflows (GitHub App Workload Federation)

> GitHub App workload federation replaces the stored private key with OIDC, so omit `id-token: write` from agent jobs.

Canonical web edition: https://agentpatterns.ai/security/github-app-workload-federation/ · CC BY 4.0

A private, organization-owned GitHub App can trust a GitHub Actions workflow as its credential ([public preview since 2026-12-18](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials)). The workflow presents an OpenID Connect (OIDC) token instead of a JSON web token (JWT) signed with the app's private key. To use it with an agent:

1. Add a workload federation policy to the App.
2. Run the agent in one job, and grant `id-token: write` only to a second job that publishes its result.
3. Delete the private key secret after every workflow has moved.

The key goes away, but the right to mint a token moves into a job. Step 2 decides whether your agent holds that right.

## Public preview limits

The preview "supports private GitHub Apps installable only on their owning organization, and workflows in that same organization" ([GitHub Changelog](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials)). GitHub Actions is [the only available issuer type](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app), and [organizations on any plan qualify](https://github.com/github/docs/blob/main/data/reusables/gated-features/github-app-workload-federation.md). You still need a private key for:

- A public or user-owned App, or a workflow in another organization.
- A runtime other than GitHub Actions.
- GitHub Enterprise Server, on the evidence of GitHub's [feature version file](https://github.com/github/docs/blob/main/data/features/github-app-workload-federation.yml), which lists `fpt` and `ghec` but no `ghes`.
- An enterprise installation, because the [token action](https://github.com/actions/create-github-app-token) does not support OIDC there.
- A JWT endpoint outside the preview. The preview [covers five](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps): creating an installation token, reading the authenticated app, and getting an organization, repository or user installation.

## Split the agent from token minting

Any run that matches a policy can act as the app. A policy sets a repository, workflow file, branch and events, and none of those four names a job ([GitHub Docs](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)).

In a job with `id-token: write`, a script can request the OIDC token itself, through the runner variables `ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` ([OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)). GitHub's REST example does this from a plain `run` step ([GitHub Docs](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps)).

The next point is an inference from those sources, not a GitHub statement. Take a run the policy matches. An agent with shell access in an `id-token: write` job can skip the action and request its own installation token. Your `permission-*` inputs do not apply to that request. The action documents post-step revocation for [its own token](https://github.com/actions/create-github-app-token) only.

GitHub does say that a policy [cannot require a narrower token](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app). The workflow's `permissions` key [does not restrict the installation token](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps) either. That leaves the job boundary. "Without `id-token: write`, the OIDC JWT ID token cannot be requested," and you can set the permission on a single job ([OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)).

The layout below is a recommended design composed for this page, not GitHub's example:

```yaml
jobs:
  agent:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v6
  publish:
    needs: agent
    runs-on: ubuntu-latest
    environment: agent-publish
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/create-github-app-token@v3
        id: app-token
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
          permission-issues: write
```

Add your agent step after the checkout, and your write step after the token step. Treat the agent's output as untrusted data: validate it in `publish` and never execute it, as in the [safe outputs pattern](safe-outputs-pattern.md). Without `owner` or `repositories` inputs, the action [scopes the token to the current repository](https://github.com/actions/create-github-app-token). Without `permission-*` inputs, the token inherits every permission of the installation.

Then add an `environment` claim for `agent-publish` to the policy, so [only jobs that reference that environment](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app) can authenticate. The `agent` job references none. You can also require reviewers on the environment. On Free, Pro and Team plans, [required reviewers work only in public repositories](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments).

## Move off the stored key

1. Ask an organization owner or app manager to create the policy, under the App's Credentials settings on the Workload federation tab. The run must [match the repository, workflow file and branch exactly](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app).
2. Choose selected events, not all events. GitHub warns that `pull_request_target`, `issue_comment` and `workflow_run` runs [can match a trusted branch](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app), and users without write access can trigger them.
3. Use `actions/create-github-app-token` v3.5.0 or later, pass `client-id`, omit `private-key` and grant `id-token: write` ([GitHub Changelog](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials)).
4. After every workflow that uses the key has moved, [delete the secret](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps). If nothing else uses the key, delete it from the App too. GitHub [does not let you delete an App's last private key](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps), so make sure no one keeps a copy of that one.

A `401 Federated credential authentication failed` error means the token probably [matches no policy](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps).

Plan the policy count. An App takes up to 10, each for one workflow file, repository and branch. The workflow match uses the top-level workflow, so [each caller of a reusable workflow needs its own policy](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app). While policies exist, you cannot make the App public or transfer it.

## Why workload federation works

Actions issues an OIDC token whose claims describe the run. The App compares those claims with its policies, and a token must [meet every condition of at least one](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app). On a match, the action gets an installation token that [expires after 1 hour](https://github.com/actions/create-github-app-token), and no long-lived key has to sit in Actions secrets.

The gain over a repository secret is specific. "Any user with write access to your repository has read access to all secrets configured in your repository" ([secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)). Each policy trusts one workflow file on one branch instead, so that branch's protection rules become protection for the App.

## When workload federation backfires

- The agent runs in a job with `id-token: write`. A single-job migration can open a token path for the agent, one it lacked while a separate job held the key.
- The agent, or anyone else, can change the trusted workflow or the code it runs. Whoever does that [can act as the app](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app). Require reviewed pull requests on the trusted branch.
- One App serves many workflows. Each trusted workflow can use any of the App's permissions, so create separate Apps for different needs ([GitHub Docs](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)).
- The `publish` job applies injected output. GitHub warns more broadly that unintended code in a trusted workflow [can act as the app](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app). Keeping the agent out of the minting job does not make its proposal safe. An [agent that reads untrusted content in CI](../patterns/anti-patterns/ai-agents-in-ci-cd-with-elevated-permissions.md) still needs its writes checked.

## Example

GitHub's [before and after](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps) for one job shows the workflow change. It does not include the agent split above.

**Before** — the private key comes from a secret:

```yaml
jobs:
  my-job:
    runs-on: ubuntu-latest
    steps:
      - id: app-token
        uses: actions/create-github-app-token@v3.4.0
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
          private-key: ${{ secrets.APP_PRIVATE_KEY }}
```

**After** — the job requests an OIDC token:

```yaml
jobs:
  my-job:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - id: app-token
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
```

## Key Takeaways

- The stored key can go only for a private, organization-owned App called from GitHub Actions in that organization.
- Decide which job holds `id-token: write` before you delete the key. In a run the policy matches, that job can act as the app.
- Keep the agent job read-only and let a second job mint a narrowed token. This split is this page's recommendation, not GitHub's.
- Add an `environment` claim when you want the policy itself to reject jobs that do not reference that environment.

## Related

- [Workload Identity Federation for Agent Runtimes](workload-identity-federation-for-agents.md) — the same idea applied to AI provider API keys
- [Safe Outputs Pattern](safe-outputs-pattern.md) — how the publish job should treat what the agent proposes
- [Enforcing Who and What Can Trigger an Agent's CI Run](workflow-execution-protections.md) — actor and event rules that sit outside the workflow file
- [Lethal Trifecta Threat Model](lethal-trifecta-threat-model.md) — which capabilities one agent job should not combine
- [AI Agents in CI/CD with Elevated Permissions and Untrusted Content](../patterns/anti-patterns/ai-agents-in-ci-cd-with-elevated-permissions.md) — the single-job shape this page's layout avoids
