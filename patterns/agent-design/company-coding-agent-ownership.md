---
title: "Building a Company Coding Agent: The Pieces a Team Has to Own"
term: "Company Coding Agent"
description: "Which parts of a shared company coding agent stay with your team on a bought runtime or a packaged agent, and when building one is worth it."
tags:
  - agent-design
  - tool-agnostic
  - harness-engineering
aliases:
  - custom internal coding agent
  - build vs adopt a coding agent
last_reviewed: 2026-12-24
maturity: emerging
---

# Building a Company Coding Agent: The Pieces a Team Has to Own

> A company coding agent needs team-owned context, build environment, access rules and checks, whether the team builds the agent or adopts one.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/company-coding-agent-ownership/ · CC BY 4.0

A company coding agent is one agent a whole team shares across the company's repositories, acting for the company or for individuals ([LangChain, 22 December 2026](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)). LangChain, which sells LangSmith, names its parts: model and harness, instructions and skills, a sandbox and GitHub access ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)). It says most of the team's effort should go into what the agent knows and can reach.

## What stays with the team

LangChain says its managed runtime handles infrastructure so teams focus on business logic ([LangChain, 9 December 2026](https://www.langchain.com/blog/langsmith-managed-agents)).

| Piece | A vendor can supply | Your team still owns |
|---|---|---|
| Harness and runtime | A managed runtime ([launch](https://www.langchain.com/blog/langsmith-managed-agents)) | Whether to [buy](managed-vs-self-hosted-harness.md) or [compose](open-framework-compose-or-fork.md) |
| Instructions and skills | A way to load them ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)) | What they say |
| Build environment | A sandbox ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)) | Dependencies, network rules, setup steps |
| Identity | Shared or per-user connections ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)) | Which one each kind of run uses |
| Write gates | Approval on named tools ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)) | Every path that publishes a change |
| Traces and evals | Tracing and evaluators ([launch](https://www.langchain.com/blog/langsmith-managed-agents)) | Test cases and trace review |

## Context and build environment

Adopting does not remove this work. dotnet/runtime adopted GitHub's Copilot coding agent with no instructions file, and firewall rules blocked packages its build needs ([Toub, .NET Blog, 23 March 2026](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/)). The team then allowed the package feeds, wrote instructions and added setup steps. Success (merged over merged plus closed) was 38.1% for agent pull requests created before the first setup changes and 69% after. It is a before-and-after comparison, task choice changed over time, and a Microsoft engineer is assessing a GitHub product.

Keep [seeded context](../../context-engineering/seeding-agent-context.md) to what the agent cannot discover. A study of repository context files found they do not generally improve task success and raise inference cost by over 20% on average, and that repository overviews did not help ([Gloaguen et al.](https://arxiv.org/abs/2602.11988v3)). Its authors still find them useful for stating non-standard coding practices.

## Identity and write gates

An agent-scoped connection gives everyone one credential. A user-scoped one opens pull requests in the requester's name and reaches only what that person can ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)). LangChain's own coding agent works under the identity of whoever messaged it, and uses its own GitHub app identity for background pull request reviews ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)). Decide per trigger ([per-caller identity](../../security/per-caller-identity-for-agent-tool-calls.md), [shared sessions](../../security/identity-in-shared-agent-sessions.md)).

Gate every tool that can publish a change. Zup's builders found that a block on one tool could be bypassed through an unrestricted shell ([Pinto et al.](https://arxiv.org/abs/2604.09805v1)).

## Evals and trace review

LangChain says its managed runtime traces every run automatically ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)). Tracing is the guide's last step, and no step evaluates. The [launch post](https://www.langchain.com/blog/langsmith-managed-agents) points to evaluators and LangSmith Engine, which reviews traces and recommends improvements.

Add the loop: read failed runs, fix instructions or tool descriptions, and keep each failure as an [eval case](../../verification/incident-to-eval-synthesis.md). Zup reports that refining tool descriptions and system prompts from execution logs beat prompt tuning alone for reliability ([Pinto et al.](https://arxiv.org/abs/2604.09805v1)). The paper reports no measurements.

## When to build

No source cited here is a controlled build-against-adopt comparison. Build only when all of these hold:

- A packaged agent cannot meet a need you can name. Zup cites tighter integration with internal tools and more control over execution ([Pinto et al.](https://arxiv.org/abs/2604.09805v1)).
- Someone owns the eval set and re-runs it after each model, prompt or skill change.
- Reviewers have spare capacity.

## Why it works

An agent can only check work it can build and test, and only reach what its tools and credentials allow. Those facts are local to a company. The .NET post, describing fixes the agent could not test, concludes that "The failure wasn't in the AI, it was in our preparation" ([Toub](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/)). Sharing adds a second reason: a policy set once applies to every person and request ([guide](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)), so a gap in it does too.

## When this backfires

- One repository with a standard toolchain: try a packaged agent with setup steps first.
- Full review queues: Toub's nine agent pull requests in a few hours made an estimated 5 to 9 hours of review work ([Toub](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/)).
- One broad service credential: requesters can borrow access they do not hold.

## Example

The LangChain guide's sample pauses for approval on pull request creation only:

```python
# agent.py, from the LangChain guide
interrupt_on={
    "github__create_pull_request": {"allowed_decisions": ["approve", "reject"]},
},
```

These points are a reading of the guide's sample code, not reported failures:

- Its GitHub connection is agent-scoped, so every requester acts through one credential.
- The agent also holds `push_files`. A cap of five calls per run appears in the guide's middleware step, but the approval step's `agent.py` lists only the checkout middleware. The tool takes a target branch ([GitHub MCP server](https://raw.githubusercontent.com/github/github-mcp-server/main/README.md)), so repository rules or credential limits have to protect the default branch.
- `push_files` takes file contents as an argument. The agent tests in a sandbox, then writes each file out again, and the guide shows no step comparing the two. Zup reports that language models tend to truncate or omit content in long file rewrites ([Pinto et al.](https://arxiv.org/abs/2604.09805v1)).

The guide says other sensitive tools can be added to `interrupt_on` the same way. An adaptation, not run:

```python
interrupt_on={
    "github__create_pull_request": {"allowed_decisions": ["approve", "reject"]},
    "github__push_files": {"allowed_decisions": ["approve", "reject"]},
},
```

## Key Takeaways

- Start on context, environment and permissions before you decide whether to build. You need them either way.
- List every tool that can change a repository, then gate or restrict each one.
- Tracing only records. Evaluation starts when someone turns failures into cases.
- Check who publishes each figure. LangChain sells the runtime its guide uses, and the .NET numbers come from a Microsoft engineer.

## Related

- [Internal Remote-Agent Platform: Coding Agents Behind One API](internal-remote-agent-platform.md) — the shared service to consider once the agent runs for many repositories
- [Compose vs Fork vs Build: Adopting an Agent Harness](open-framework-compose-or-fork.md) — how to obtain the harness if you self-host
- [Managed vs Self-Hosted Agent Harness](managed-vs-self-hosted-harness.md) — who runs the runtime
- [The Harness as Product: What Listed-Rate Pricing Buys](harness-as-product.md) — what a packaged assistant adds over raw model access
- [Conversation Visibility and Tool Availability](conversation-visibility-tool-availability.md) — which tools to withdraw when the agent answers in a shared channel
