---
title: "Agent Serving Pre-Build Checklist: Seven Design Questions"
term: "Agent Serving Pre-Build Checklist"
description: "Seven design questions for a persistent agent that serves other people and systems, with the page to read for each and the cases where to skip the list."
tags:
  - agent-design
  - tool-agnostic
aliases:
  - pre-build checklist for serving agents
last_reviewed: 2026-12-25
maturity: emerging
---

# Agent Serving Pre-Build Checklist: Seven Design Questions

> An agent serving pre-build checklist is seven design questions to settle before a persistent agent takes requests from other people and systems.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/agent-serving-prebuild-checklist/ · CC BY 4.0

Use the list for a persistent agent with long runs, stored state, several users and access to live systems. It comes from a [LangChain blog post by Ishaan Lal](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production) (2026-12-23), a vendor source that ends by recommending LangSmith Managed Agents.

A [managed runtime](managed-vs-self-hosted-harness.md) takes on part of the infrastructure.

## The seven questions

The questions and failure cases come from [the post](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production).

| Question | What to decide | What goes wrong otherwise | Read next |
|---|---|---|---|
| How do people and systems reach it? | Entry sources and reply routes | Each source sends messages and expects replies its own way | [Persistent agents](persistent-agents.md) |
| What if a run is long or fails partway? | Background runs, saved progress, approval pauses, repeatable steps | A restart costs the user their work, or a resumed run sends an email twice | [Deep agent runtime](deep-agent-runtime.md), [idempotent operations](idempotent-agent-operations.md) |
| What if many people use it at once? | One run per conversation, a follow-up rule, priority for waiting users | Two runs on one history overwrite each other's progress | [Lane-based queueing](lane-based-execution-queueing.md) |
| What does it remember, and for whom? | Shared versus personal memory, cleanup, what never to store | Duplicates and outdated notes pile up, or memory holds what it must never store | [Agent memory patterns](agent-memory-patterns.md) |
| Whose permissions, and where do credentials live? | Caller identity, the agent's own account, a secrets store | A bug or malicious instruction leaks a key, or one person's credentials serve someone else | [Per-caller identity](../../security/per-caller-identity-for-agent-tool-calls.md), [credentials proxy](../../security/scoped-credentials-proxy.md) |
| What can it run, and what needs sign-off? | Sandbox, approval on sensitive tools, rules in code | Only prompt instructions limit what it does | [Confirmation gates](../../security/human-in-the-loop-confirmation-gates.md), [runtime middleware](agent-runtime-middleware.md) |
| How will you see and improve it? | Traces, online evals, offline evals | Uptime and latency look good while answers are wrong | [Trace feedback](../../observability/traces-need-feedback-to-power-learning.md), [incident-to-eval synthesis](../../verification/incident-to-eval-synthesis.md) |

On order, the post says tracing and evals "should be set up before your first user arrives, not after your first incident." The post's improvement loop traces every run, including cost and step duration, scores live conversations with online evals, and turns failed conversations into offline tests.

## Trigger adapters and reply routing

For question one, [the post](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production) offers one design: a small API server in front of the agent that every source goes through. "Each source then needs its own adapter that translates between the source and the agent."

- Give the agent the same simple input every time: "what was said, who said it, and which conversation it's part of". It returns a reply and stays unaware of the source.
- Record where each conversation started, such as the Slack channel or a webhook's callback address, so the server can send the reply back.
- Pick a destination for work that has no sender. A Slack mention expects a reply in the same thread, but a scheduled run has no sender, so its result has to go somewhere else.

## Why it works

The questions cover serving conditions such as a server restart mid-run, a second message while the agent works, or an approval that arrives on Monday. Self-hosting the Claude Agent SDK shows the state problem. Three kinds of agent state live on the container's filesystem by default, and Anthropic writes: ["None of them survive a container restart, a scale-down, or a move to a different node."](https://code.claude.com/docs/en/agent-sdk/hosting)

Answering early lets you check the answers against a runtime before you commit to one. [The post](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production) argues: "It is much easier to write an agent for a runtime than it is to move one onto a runtime later." It offers no measurement of that cost.

## When this backfires

- A simple job gets heavy infrastructure. For LLM applications, Anthropic recommends ["finding the simplest solution possible, and only increasing complexity when needed"](https://www.anthropic.com/engineering/building-effective-agents).
- The agent's shape still changes weekly. Fixing the runtime contract early turns later schema changes into a [migration cost](deep-agent-runtime.md#when-the-runtime-pays-and-when-it-does-not).
- You treat the list as a launch gate. It checks that decisions exist. Whether the agent answers correctly is what evals measure, and [production gates](../../security/enterprise-agent-hardening.md) cover governance.

## Key Takeaways

- Apply the list when other people depend on a persistent agent.
- Write down each answer before choosing a runtime, then check the runtime against it.
- Keep source-specific handling in adapters, and decide where senderless results go.

## Related

- [Persistent agents](persistent-agents.md) - when an agent needs to outlast a single run
- [Deep agent runtime](deep-agent-runtime.md) - durable runs, lifecycle controls and streaming
- [Managed vs self-hosted agent harness](managed-vs-self-hosted-harness.md) - who operates the serving layer
- [Production hosting topology](agent-sdk-hosting-topology.md) - the self-hosted Agent SDK decisions
- [Enterprise agent hardening](../../security/enterprise-agent-hardening.md) - governance, observability and reproducibility gates
