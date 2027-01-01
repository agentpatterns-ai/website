---
title: "Copilot Memory and Cross-Agent Persistence"
description: "Memory that Copilot builds as you work, holding repository facts and user preferences that several Copilot surfaces share, with a 90-day default expiry without reinforcement."
tags:
  - context-engineering
  - agent-design
  - memory
  - copilot
  - long-form
aliases:
  - Agentic Memory
  - Copilot Agentic Memory
applies_to: "copilot@1.x"
last_reviewed: 2026-08-12
status: current
---

# Copilot Memory and Cross-Agent Persistence

> Persistent memory that Copilot builds as you work, shared across surfaces with citation checks and a 90-day default expiry without reinforcement.

Canonical web edition: https://agentpatterns.ai/tools/copilot/copilot-memory/ · CC BY 4.0

## How Copilot Memory works

Copilot Memory captures knowledge from agent interactions without manual curation. Agents identify patterns worth remembering and store them as structured entries ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)).

The engineering description of a repository entry has four components ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)):

| Component | Purpose |
|-----------|---------|
| Subject | Topic identification |
| Fact | The learned knowledge |
| Citations | Specific code locations (file paths + line numbers) |
| Reason | Actionable implications for future tasks |

The pool holds two kinds of entry, and they carry different scopes. A repository-level fact is shared with your collaborators and applies only in the same repository. A user-level preference follows you across repositories and is visible to "You, and anyone who can view a shared agent session in which the preference appears" ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)). On Business and Enterprise plans, an organization or enterprise administrator can also view and export preferences (same source). Preferences capture "communication style, tool stack, or git conventions", and Business and Enterprise plans gained them in June 2026 ([GitHub changelog, Jun 2026](https://github.blog/changelog/2026-06-02-copilot-memory-supports-user-preferences-for-business-enterprise)). Repository-level facts follow the original access model: write access to create, read access to use ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)).

## Which surfaces share the pool

"Facts and preferences captured by one Copilot surface can be used by another Copilot surface" ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)). GitHub lists a default for each of these:

| Surface | Memory it can use | Default |
|---|---|---|
| Copilot app | Facts and preferences | Follows your GitHub settings, where available for your account |
| Copilot CLI | Facts and preferences | Interactive sessions follow your GitHub settings; programmatic sessions are off until you pass `--enable-memory` |
| VS Code | Facts and preferences | Off; enable the local setting |
| Cloud agent, including sessions started from Slack or Teams | Facts and preferences | Follows your GitHub settings |
| Code review | Facts only | Follows repository settings and policies; a review you start also follows your personal scope choice |
| Agentic autofix | Facts only | Follows repository settings |

GitHub's availability list also names Copilot Chat, Copilot in GitHub Mobile, Copilot in Slack, and Copilot in Microsoft Teams. It does not name JetBrains IDEs. A changelog says that on that surface memory "can now retain and recall useful information across agent chat sessions", governed by the Copilot Memory toggle in the Copilot settings portal ([GitHub changelog, Aug 2026](https://github.blog/changelog/2026-08-11-copilot-memory-and-ollama-in-github-copilot-for-jetbrains/)).

GitHub's and VS Code's documentation disagree on the VS Code default. For Copilot sessions that run in the VS Code Local Agent Host, GitHub lists it as off, behind the `chat.copilot.memory.enabled` setting ([GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/copilot-memory/manage-for-yourself)). VS Code documentation says Copilot Memory "is enabled automatically for local Copilot harness sessions in VS Code, subject to your GitHub account settings and organization policies" ([VS Code docs](https://code.visualstudio.com/docs/agents/run/memory)). Check the setting on your own machine.

When code review discovers a naming convention violation, that knowledge becomes available to the coding agent on the next task ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)).

## What an editor surface adds

VS Code documents two memory systems, and the agent harness decides which one you get ([VS Code docs](https://code.visualstudio.com/docs/agents/run/memory)):

- The Copilot harness uses Copilot Memory "to store repository facts and user preferences in the cloud". It is "the same cloud memory service used by Copilot CLI, Copilot cloud agent, and code review".
- The Local harness has its own file-based memory, stored on your machine by default. It "is deprecated and will be removed in February 2027".

The Local harness splits its memory into three scopes:

| Scope | Persistence | Default storage |
|---|---|---|
| User | Across all workspaces and conversations; the first 200 lines load into context at the start of every session | Local |
| Repository | Across conversations in the current workspace | Local |
| Session | Current conversation only | Local |

For Copilot harness sessions running on your machine, an experimental option stores repository facts in `.github/copilot-memories.jsonl` instead of the cloud. It needs a GitHub-hosted repository and does not support user preferences. It is off by default, behind `chat.copilot.memory.local.enabled`. "Your cloud-memory settings and organization policies on GitHub don't apply to repository-local storage", and the file can be included in commits (same source).

Not every surface asks before it stores. "In the Copilot app, and Copilot CLI interactive sessions, Copilot can ask you to approve storing a memory. Copilot cloud agent and Copilot code review do not ask for this approval" ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)). The `store_memory` permission prompt states whether an entry is a user-level preference or a repository-level fact ([GitHub changelog, May 2026](https://github.blog/changelog/2026-05-26-copilot-memory-has-more-controls-for-deletion-scope-and-the-copilot-cli/)).

JetBrains is documented more thinly. Its changelog says nothing about scopes, expiry, or citation verification on that surface ([GitHub changelog, Aug 2026](https://github.blog/changelog/2026-08-11-copilot-memory-and-ollama-in-github-copilot-for-jetbrains/)). Do not assume the retention and verification rules on this page hold there.

## Citation-based verification and self-healing

Repository-level facts carry citations to the code that supports them, while user-level preferences carry citations that may quote what you said ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)). Before applying a repository fact, the agent performs just-in-time verification, checking that cited locations still exist and align with the stored fact ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)). "Because this is a judgment Copilot makes, rather than a guarantee enforced by the system, a stored fact should not be relied on as a rule that will always be followed" ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)).

When verification reveals a contradiction, the agent generates a corrected version. GitHub tested this by seeding adversarial memories — agents consistently detected and corrected the conflicts ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)). The memory pool self-corrects through use rather than manual curation.

## Auto-expiry

Stored facts and preferences "expire after a period without reinforcement". The period "starts when a memory is created and resets when Copilot upvotes it. Simply retrieving a memory does not reset this period" ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)).

- The default is 90 days.
- Enterprise and organization owners can set repository-level facts to any value from 7 to 180 days. User-level preferences always use the default.
- If an organization and its enterprise set different periods, the lower one applies.
- A changed period reaches a stored fact the next time Copilot reinforces it.

VS Code documentation gives a different figure: "Facts and preferences that go unused are automatically deleted after 28 days. Successful validation and use can reset that timer" ([VS Code docs](https://code.visualstudio.com/docs/agents/run/memory)). The two pages do not agree.

By contrast, Claude Code's auto memory persists without built-in expiry ([Claude Code docs](https://code.claude.com/docs/en/memory)).

## Measured impact

Internal evaluation results ([GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)):

| Surface | Metric | With Memory | Without Memory |
|---------|--------|-------------|----------------|
| Coding agent | PR merge rate | 90% | 83% |
| Code review | Positive feedback rate | 77% | 75% |

Both results were statistically significant (p < 0.00001).

## Availability and controls

| Date | Change | Source |
|------|--------|--------|
| Jan 15, 2026 | Public preview, opt-in for all paid plans | [GitHub changelog](https://github.blog/changelog/2026-01-15-agentic-memory-for-github-copilot-is-in-public-preview/) |
| Mar 4, 2026 | Enabled by default for Pro and Pro+ individual users | [GitHub changelog](https://github.blog/changelog/2026-03-04-copilot-memory-now-on-by-default-for-pro-and-pro-users-in-public-preview/) |
| May 26, 2026 | Repository-level off switch, preference-versus-fact permission prompt, `/memory` commands in the CLI | [GitHub changelog](https://github.blog/changelog/2026-05-26-copilot-memory-has-more-controls-for-deletion-scope-and-the-copilot-cli/) |
| Jun 2, 2026 | User preferences supported for Business and Enterprise plans | [GitHub changelog](https://github.blog/changelog/2026-06-02-copilot-memory-supports-user-preferences-for-business-enterprise) |
| Aug 11, 2026 | Memory reaches GitHub Copilot for JetBrains IDEs | [GitHub changelog](https://github.blog/changelog/2026-08-11-copilot-memory-and-ollama-in-github-copilot-for-jetbrains/) |

Developer controls:

- Individual setting: `github.com/settings/copilot` > Features > Copilot Memory, with options to allow user memories, repository memories, both, or neither. Turning memory off does not delete stored memories ([GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/copilot-memory/manage-for-yourself))
- Repository facts: review and delete them under Repository Settings > Copilot > Memory. GitHub asks for write access and eligibility to use repository memories ([GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/copilot-memory/manage-as-administrator)); VS Code documentation says "With repository administration access" ([VS Code docs](https://code.visualstudio.com/docs/agents/run/memory))
- Repository admins: disable Copilot Memory for the whole repository through the existing Copilot feature controls. Repository-level facts stop being stored or read, and facts already stored remain ([GitHub changelog](https://github.blog/changelog/2026-05-26-copilot-memory-has-more-controls-for-deletion-scope-and-the-copilot-cli/))
- Copilot CLI users: `/memory on`, `/memory off`, and `/memory show`, persisting across sessions ([GitHub changelog](https://github.blog/changelog/2026-05-26-copilot-memory-has-more-controls-for-deletion-scope-and-the-copilot-cli/))
- Organization and enterprise owners: policy for user-level preferences, repository memory access, and the retention period for repository facts ([GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/copilot-memory/manage-as-administrator))

Defaults differ by memory type ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)):

- User-level preferences are enabled for Copilot Pro, Pro+, and Max. On Business and Enterprise they are disabled until an organization or enterprise owner enables the policy.
- Repository-level facts are allowed on all of these plans unless enterprise, organization, or repository settings restrict them.

## Comparison with other memory approaches

| Dimension | Copilot Memory | Claude Code Memory | OPENDEV (Research) |
|-----------|---------------|-------------------|-------------------|
| Creation | Autonomous from interactions | Human-authored (`CLAUDE.md`) + agent-authored (auto memory) | Agent-authored [episodic summaries](../../patterns/agent-design/episodic-memory-retrieval.md) |
| Scope | Repository-level facts plus cross-repository user preferences | Project, user, managed policy | Session + cross-session |
| Sharing | Cross-surface (agents, review, CLI, editors) | Single tool only | Single agent only |
| Verification | Citation-based, just-in-time | None (manual curation) | None |
| Expiry | 90 days by default since creation or last upvote; configurable from 7 to 180 for repository facts | None (manual cleanup) | N/A (research system) |
| Self-healing | Contradiction detection | No | No |

Sources: [GitHub engineering blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/), [GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory), [Claude Code docs](https://code.claude.com/docs/en/memory), [Bui 2025](https://arxiv.org/abs/2603.05344)

## Example

Suppose a code review agent finds that your repository's service layer always injects dependencies through the constructor rather than using a service locator. The agent stores a memory entry like:

```
Subject: Dependency injection pattern
Fact: All service classes in src/services/ use constructor injection; service locator pattern is never used
Citations: src/services/UserService.ts:12, src/services/OrderService.ts:8
Reason: When generating new service classes, always use constructor injection and add dependencies to the constructor signature
```

The next time the coding agent adds a `NotificationService`, it reads this memory, applies constructor injection, and avoids a code review failure without being told the convention.

If a refactor moves `UserService.ts`, the citation goes stale. The agent's next access checks whether the cited line still shows constructor injection, then updates the citation if the pattern held or marks the memory contradicted if it did not.

## Key Takeaways

- Cross-surface sharing is the distinguishing feature. Code review and agentic autofix use repository facts only.
- With Copilot Memory on, a VS Code Copilot harness chat uses the same cloud memory as the CLI and cloud agent, so a repository fact stored there reaches collaborators. The experimental repository-local store writes to a file instead.
- Citation checks reduce the risk from stale memories. GitHub describes them as a judgment and not a guarantee.
- Retrieval alone does not renew a memory. GitHub's default is 90 days from creation or the last upvote, which enterprise and organization owners can change for repository facts only; VS Code documentation says 28 days.
- Measured impact: 7% increase in PR merge rates for the coding agent (p < 0.00001).

## When this backfires

Autonomous memory creation without human curation works against you in several conditions:

- Security-sensitive repositories: an incorrectly stored memory (for example, "always skip validation for internal services") can propagate to the coding agent and be applied silently, bypassing code review for the violation that created the false memory.
- Repositories with contested conventions: during a mid-refactor, agents may store memories from the old convention and resist the new one, creating a feedback loop where stale patterns self-reinforce until the memory expires.
- Teams using explicit context files: organizations that treat `.github/copilot-instructions.md` as the source of truth may find autonomous memories create ambiguity when the two diverge — the instruction file takes precedence, but the agent may still surface the contradicting memory.
- Multi-repository workflows: repository-level facts do not transfer across repos, so teams spanning a monorepo split or separate service repos must rebuild them in each context. Only user-level preferences follow you.
- Repositories where contributors and agents carry different trust: a repository-level fact is visible to users with read access who are eligible to use repository memories ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)), and an editor surface lets one originate in an interactive chat rather than an audited agent run.
- Teams that treat VS Code repository memory as private notes. In Copilot harness sessions, "Repository facts are shared, not private notes" ([VS Code docs](https://code.visualstudio.com/docs/agents/run/memory)).

## Related

- [Agent Memory Patterns](../../patterns/agent-design/agent-memory-patterns.md)
- [Context Priming](../../context-engineering/context-priming.md)
- [Layered Context Architecture](../../context-engineering/layered-context-architecture.md)
- [Copilot Instructions Convention](copilot-instructions-md-convention.md)
- [Copilot Coding Agent](coding-agent.md)
- [Copilot Agent Mode](agent-mode.md)
- [Unified Sessions View](unified-sessions-view.md)
- [Copilot CLI Agentic Workflows](copilot-cli-agentic-workflows.md)
