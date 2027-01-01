---
title: "Identity in Shared Agent Sessions: Service-Account Environment, Steerer-Scoped Actions"
term: "Split Identity for Shared Agent Sessions"
description: "Run a shared agent's machine as a team service account and each turn's MCP calls as its sender. Personal credentials stay off it; earlier turns stay readable."
tags:
  - security
  - agent-design
  - tool-agnostic
aliases:
  - multiplayer agent identity
  - steerer-scoped agent actions
  - shared agent session identity
last_reviewed: 2026-12-08
maturity: emerging
---

# Identity in Shared Agent Sessions: Service-Account Environment, Steerer-Scoped Actions

> Splitting identity in shared agent sessions keeps personal credentials off the team machine, but leaves earlier turns readable.

Canonical web edition: https://agentpatterns.ai/security/identity-in-shared-agent-sessions/ · CC BY 4.0

When several people can steer one running agent, split its identity. Run the machine as a team service account, and run each turn's tool connections, approvals, and billing as the person who sent it. The split holds only under these conditions:

- The run does not fall back to one person's account.
- A system that must know the sender is reached through a connection that switches per message, not through a token the machine mints.
- Everyone who can open the session is allowed to see what any sender fetched.

## The two identities

Cursor shipped this design for Slack, Microsoft Teams, Linear, GitHub, and Jira on 2026-12-07. Agents started there "run under a team-owned service account rather than the creator's account" ([Cursor changelog](https://cursor.com/changelog/multiplayer-slack)). The same page announces that Cursor is now Grok Build. For these multiplayer agents, identity divides as follows ([Cloud Agents settings](https://cursor.com/docs/cloud-agent/settings#team-follow-ups)):

| Part of the session | Whose identity or access |
|---|---|
| The machine | A team-owned service account, with no personal secrets, personal agent store, or personal tokens |
| MCP connections, approval prompts, pull requests, billing | The sender of that message |
| Repository workspace, plus team or environment secrets that admins approved | Shared by everyone who follows up |

Automation and API service accounts differ. Running on their own, they use the team credentials and MCP connections configured for the account. When a teammate follows up, pull requests and usage move to that person (same page).

A Cloud Agent can also mint OIDC tokens to assume cloud roles, and by default the `sub` claim names the agent's owner, either a user or a service account ([OIDC tokens](https://cursor.com/docs/cloud-agent/identity)). The claims table lists no claim for the message sender. By inference, a multiplayer agent presents the service account to AWS or Vault whoever is steering. Cursor's advice is to "Scope permissions to what you would grant that run as a whole."

## What carries over to the next sender

Teammates need membership of the same team and their own repository access to view an agent ([changelog](https://cursor.com/changelog/multiplayer-slack)). A shared agent URL then shows "its conversation, code changes, and artifacts" ([Share agents with your team](https://cursor.com/docs/cloud-agent#share-agents-with-your-team)). Neither page says that tool results are filtered by who fetched them.

So treat anything one sender fetches as published to everyone who can open the agent. That is an inference from those pages, and none of the sources here tests it. Other shared agents handle visibility differently:

| Design | What the documentation says |
|---|---|
| One shared identity in each channel: [Claude Tag](https://www.anthropic.com/news/introducing-claude-tag), beta, June 2026 | Administrators set the tools and information per channel, and "everything, including its memories, will stay scoped to the channels defined by the administrators" |
| Requester releases results: [Mattermost Agents](https://github.com/mattermost/mattermost-plugin-agents/blob/master/docs/agents_in_channels.md) | With channel tools turned on, "only the person who mentioned the agent can approve its tool calls and decide whether results are shared with the channel" |

## Why it works

Cursor describes the risk of follow-ups on a personal agent, where another user can instruct it to "send credentials to an external endpoint, or act with the creator's tokens" ([settings](https://cursor.com/docs/cloud-agent/settings#team-follow-ups)). A team-owned machine holds no personal token to send.

HTTP MCP servers keep that property for the sender's connection: "Tool calls are proxied through the backend" and the agent gets no refresh tokens or headers ([capabilities](https://cursor.com/docs/cloud-agent/capabilities)). Stdio servers run inside the VM, where the agent can read their configuration and environment variables. That page does not say how one sender's stdio server behaves on a shared machine.

The mechanism protects credentials. It does nothing to data those credentials already returned.

## When this backfires

- Teammates can follow up on personal agents, whose machines hold the creator's secrets and tokens. Teams outside Enterprise default to this until an admin picks another option ([settings](https://cursor.com/docs/cloud-agent/settings#team-follow-ups)).
- The run falls back to the person who started it. Cursor's Slack page lists four triggers: a personal self-hosted machine, a personal environment, a team that restricts Cloud Agent access to individual users, or a repository whose GitHub App is not linked to the team ([Slack integration](https://cursor.com/docs/integrations/slack)).
- A plain Slack reply can steer. Under the default Follow threads mode, Grok Build responds when a reply is useful to it, and each message counts as its sender's work. Mentions only stops plain replies from steering, though answers to the agent's own questions still reach it (same page).
- Senders have unequal access behind MCP, for example to HR or customer data. A privileged sender's results may be exposed if they reach the shared conversation or artifacts. A channel-scoped identity is one alternative, and Claude Tag gives administrators a log of who requested each task ([Anthropic](https://www.anthropic.com/news/introducing-claude-tag)).
- A workflow depends on personal secrets, files, or skills. Multiplayer agents no longer load them ([changelog](https://cursor.com/changelog/multiplayer-slack)), and moving a secret to team configuration shares it with everyone who follows up.
- The task waits on CI or review events. Agents owned by a service account get no subscription tools ([capabilities](https://cursor.com/docs/cloud-agent/capabilities)).

## Example

Cursor's Team Followups setting decides whether teammates can reach a machine that holds someone's personal secrets ([Cloud Agents settings](https://cursor.com/docs/cloud-agent/settings#team-follow-ups)). Under every option, a teammate needs their own access to the agent's repository.

| Option | Who can follow up on what |
|---|---|
| Disabled | Only the person who started an agent can follow up |
| On Service Account Agents | Team members, on service-account agents; personal agents stay private to their starter |
| On All Team Member Agents | Any team member, on any agent, including personal agents that hold the creator's secrets |

A team that wants shared steering without that exposure selects On Service Account Agents. Enterprise teams default to it. Other teams have to choose it.

## Key Takeaways

- Size team secrets and any cloud role the machine can assume for the least-trusted person who can steer.
- Put sender-scoped access behind HTTP MCP servers rather than stdio ones.
- Before you rely on the split, confirm which identity the run launched under.
- Count every team member with repository access as a potential reader of whatever any sender fetches.

## Related

- [Per-Caller Identity: Who an Agent's Tool Call Acts As](per-caller-identity-for-agent-tool-calls.md) — which principal a single call presents, before the sender starts changing
- [Tool Availability by Conversation Visibility](../patterns/agent-design/conversation-visibility-tool-availability.md) — withdrawing caller-scoped tools when other people can read the answer
- [Chat-Platform Agent Delegation](../workflows/chat-platform-agent-delegation.md) — the shared surface itself and its lethal-trifecta posture
- [Whose Permissions a Self-Scheduled Agent Run Carries](self-scheduled-run-authority.md) — the case where no sender is present at all
