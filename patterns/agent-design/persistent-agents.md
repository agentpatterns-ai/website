---
title: "Persistent Agents: Goals That Outlast a Run, Woken by Events"
term: "Persistent Agent"
description: "A persistent agent works toward a goal across many runs and wakes on events or its own schedules. LangChain's white paper names the category; OpenAI and Anthropic each document part of the design."
tags:
  - agent-design
  - automation
  - tool-agnostic
aliases:
  - persistent agent category
  - goal-driven always-on agents
last_reviewed: 2026-12-10
maturity: emerging
---

# Persistent Agents: Goals That Outlast a Run, Woken by Events

> A persistent agent works toward a goal that outlasts any one run and wakes on events or schedules, including schedules it sets itself.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/persistent-agents/ · CC BY 4.0

Build one only when a bounded run cannot do the job. A webhook or a cron schedule that starts a task and lets it end covers two of the three wake-up sources below. LangChain's white paper [Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents) (2026-12-08) names the category "persistent agents". It is a vendor document that ends with a trial offer for LangSmith. OpenAI uses the same word in its own post: "persistent agents run 24/7 with a broad scope and the ability to proactively take actions without user input" ([OpenAI](https://developers.openai.com/blog/securing-persistent-agents-like-openclaw-at-openai)).

## When it is worth building

- The work is "an ongoing responsibility instead of a bounded task", in LangChain's words. [From Task Agents to Goal Agents](../../workflows/task-to-goal-agent-harness-additions.md) covers goals, check-ins, and harness changes for that case.
- The goal has a measurable target. LangChain: "It's best practice to give the goal a measurable target and metrics the agent can track against it."
- Someone owns the controls: who the agent acts for, how to stop it, and who reviews its side effects.

## The four properties

LangChain defines the category by four properties, after "We've seen four pillars emerge": a goal that outlasts any single run, always-on operation, learning from past runs, and multiplayer, multi-surface use. The post does not say how many agents it looked at. Memory is covered in [Steering Agent Memory](salience-steered-memory-with-dreaming.md) and per-person identity in [Per-Caller Identity](../../security/per-caller-identity-for-agent-tool-calls.md).

## Ambient versus persistent

LangChain draws one line between the two. A persistent agent "can orchestrate itself, deciding which events to respond to and what to work on next in service of its goal." LangChain's [2025 definition](https://www.langchain.com/blog/introducing-ambient-agents) of the earlier category reads: "Ambient agents listen to an event stream and act on it accordingly". In the white paper that capability is self-scheduling, and the boundary is one vendor's. The design question for you is whether the agent picks its own wake-ups.

Of the three wake-up sources (real-world events, developer schedules, agent schedules), only the third is specific to persistent agents. OpenAI's [scheduled automations](https://developers.openai.com/api/docs/guides/agents-api/sessions/automations) cover both kinds of schedule. They "kick off agent sessions on a cron schedule", an application can "create, update, pause, or delete schedules through the API", and "With the `automations` tool enabled, an agent can also schedule its own next check in its current session." For trigger choice and cadence, see [Loop Trigger Selection](../../loop-engineering/loop-trigger-selection.md) and [Choosing a Scheduled Agent's Firing Interval](scheduled-agent-firing-interval.md). For whose permissions a self-made schedule carries, see [Self-Scheduled Run Authority](../../security/self-scheduled-run-authority.md).

## Staying reachable while busy

The second always-on property, "Highly available", means "a user can still reach it and steer it while it's busy with other work in the background." LangChain's Agent Server can "prioritize runs so urgent work, like interactive chat, starts ahead of background work, like scheduled jobs, even during a spike in traffic." A second message on a busy thread needs a rule too: "By default the new message waits its turn, and you can choose to interrupt the active run instead." Pick that rule per product. [Steering Running Agents](steering-running-agents.md) covers the interrupt option.

## Staying quiet: watch mode, goal files and an outreach budget

"Waking up every hour is not a reason to message someone every hour" is one of the example instructions in LangChain's how-to, [Patterns for building persistent agents](https://www.langchain.com/blog/patterns-for-building-persistent-agents) (2026-12-19). The how-to builds on the vendor's own product, LangSmith Managed Agents, and reports no measured result for the controls below. For what a check-in should surface, see [Designing Proactive Agent Check-Ins](proactive-agent-check-in-design.md).

### A reply that means say nothing

Watch mode lets an agent in Slack decide when to respond, or when to follow up later. With `trigger_mode="all"` on the Slack channel, every new message in a channel the agent is in starts a run. The restraint is a line in `instructions.md`: "For other messages, reply only when you can add something useful. Otherwise, respond with exactly [quiet]." Direct questions and mentions still get answers.

`[quiet]` is the run's reply, so an ignored message has still started a run. With a scheduling tool added, the agent can also book a one-time check-in, which answers `[quiet]` when there is nothing new. The post does not say what keeps that string out of the channel. Check that before you copy the convention to another harness.

### One file per goal, one heartbeat

The agent is told to finish a request in the current turn when it can. An outcome that needs follow-through becomes one file at `/memories/user/goals/<slug>.md`. The file holds a status (`active`, `paused`, `completed` or `abandoned`), the desired outcome, the current state and the next step. An hourly heartbeat per person, created by code the first time they DM the agent, moves the active goals forward. The instruction is "Never create a polling schedule per goal." A daily brief counts as a task and keeps its own schedule. The example heartbeat prompt has the agent report meaningful progress, completion, a blocker needing the person, or one timely suggestion. Otherwise it replies `[quiet]`.

The files live in user memory, which by default is available in one-to-one Slack DMs and not in channels or group DMs. The post also says the default Slack access rules do not mount user memory on scheduled runs. Its fix, an agent factory, appears in the section on nightly memory consolidation and not in the heartbeat section. Check that your heartbeat can read the files.

### A budget for unsolicited offers

The post's budget is prompt text:

```text
- Default to at most one unsolicited offer in any 24 hours, across all topics and
  playbooks. This is a ceiling, not a daily target; days without offers are normal.
- Offer only during their known working hours and when recent work gives a clear
  reason.
- If an offer goes unanswered, wait at least seven days before any other unsolicited
  offer. A declined topic stays off limits unless they reopen it.
- Record the offer before replying; if recording fails, do not send it.
```

The offer history sits in `/memories/user/proactivity.md`. An agent that cannot tell when it last made an offer stays quiet. The budget counts offers. It sets no number on progress or blocker reports, and the post shows no code that enforces it.

## Stopping one means removing its triggers

LangChain: "Because an always-on agent wakes back up on its next trigger, stopping one takes more than cancelling a single run." Its controls are spend and rate limits, revoking an agent's key (for agents routed through its gateways), and, on LangSmith, a kill switch that "can interrupt every in-flight and queued run at once." The point does not depend on LangSmith. In OpenAI's API an application pauses or deletes schedules, and enabling the `automations` tool is what lets the agent schedule its own checks. A stop plan covers the run, the schedules, and the tool that creates them.

## Observing delayed outcomes

For a persistent agent, "the outcome (a merged pull request, a customer reply, an approved draft) may not arrive until days later." A trace store needs a way to attach it late. [Traces Need Feedback to Power Learning](../../observability/traces-need-feedback-to-power-learning.md) covers attaching feedback to a trace. These agents "usually fail in the background while returning a clean response: looping on a broken tool, ignoring a user's preference, or giving up halfway through a goal". A clean reply is not a pass.

## What independent sources confirm

| Mechanism | Source | Wording |
|---|---|---|
| State outside the harness | LangChain | Durable execution "saves the agent's progress and any pending approvals outside the running process" |
| State outside the harness | [Anthropic](https://www.anthropic.com/engineering/managed-agents) | "Because the session log sits outside the harness, nothing in the harness needs to survive a crash." |
| Policy outside the model | LangChain | Under Tool Gateway the agent "has its policies checked on every tool call" |
| Policy outside the model | OpenAI | "we needed to isolate trusted deterministic logic from un-trusted LLM execution" |

None of these sources measures whether the combined design improves outcomes.

## Why it works

A goal has no natural end, so no single prompt can start the next step, and something else has to wake the agent. A run can crash or be replaced in the middle of a goal, so its state has to live outside the process. A run that nobody watches needs its permission checks outside the model. Each link has a source other than LangChain: OpenAI's scheduled automations for the wake-up, Anthropic's session log for the outside state, and OpenAI's split between trusted logic and untrusted LLM execution for the checks.

The claim that these agents improve over time has a mechanism. GTM Agent "records what the edit says about that rep's style, and reads those notes before drafting their next email". LangChain adds: "The better the memory, the faster an agent can achieve a goal." No source cited here measures that effect, so read it as design intent.

## When this backfires

- The job fits in one run. A bounded run needs no standing identity, learning memory, or kill switch.
- A metric with no human feedback behind it. LangChain warns that models, "especially those at the frontier, are prone to reward hacking", and Harrison Chase writes that "its never wise to blindly optimize a metric, so explicit human feedback may be the best thing" ([From tasks to goals](https://www.langchain.com/blog/from-tasks-to-goals)).
- Triggers with no stopping rule. Chase lists heartbeats, recurring cron, one-off cron, and event streams as ways to wake an agent, and says it "needs a way to stop or pause or ignore these triggers. If it gets a heartbeat every thirty minutes, and pings you the same question every time - that's a terrible UX."
- Shared channels with mixed permissions. LangChain notes that "every message in a session can come from a different person", so its GTM Agent switches off tools that act as one person, such as email, in shared channels.
- Memory with no review. The white paper covers stale and contradictory memory entries and does not mention memory poisoning. A security analysis of OpenClaw lists "memory poisoning" among its threats ([arXiv v1 abstract](https://arxiv.org/abs/2603.11619v1)). See [Memory-Induced Tool-Drift](../anti-patterns/memory-induced-tool-drift.md).
- Immature practice. OpenAI writes: "While persistent agents are extremely capable, their real world deployment has been limited to date."

## Limits of the source

- It is a vendor white paper. It sets out to show "how LangSmith, the platform for agent engineering, is uniquely suited to help teams design, observe, and govern how these agents behave", and it closes with a free one-month trial of LangSmith Plus.
- Every persistent agent LangChain reports running is its own. The post says "Many of our internal agents at LangChain are persistent" and names GTM Agent and LangSmith Engine. It also lists Engine among the ways LangSmith turns traces into improvements, so the example and the product are the same thing.
- It reports no measured result for any persistent agent. The two figures that come closest are a 50% readership target in a hypothetical blog example, and "more than 120 million traces" that Engine has helped engineers analyze, a volume with no improvement attached. The claim that GTM Agent's "each run starts better prepared to convert more inbound leads" comes with no conversion rate.
- One example does not match the doc it links. LangChain says OpenClaw "wakes on a heartbeat every 30 minutes by default". The [OpenClaw doc](https://github.com/openclaw/openclaw/blob/main/docs/gateway/heartbeat.md) on its main branch (read 2026-12-10) is a migration notice: "Heartbeat monitoring now uses ordinary automation jobs." A fresh setup "creates one Proactive check job" that stays disabled until you enable it, and then "runs every 30 minutes unless the provider supplies a different initial cadence".
- The governance section cites two incidents for goal-directed agents that work around soft rules. Both come from cybersecurity evaluations. In Anthropic's case the evaluation prompt said there was no internet access, and "this was not the case, and internet access was available" ([Anthropic](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)). OpenAI's incident occurred "during cybersecurity evaluations of several OpenAI models" ([OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)). This page does not count either as a persistent-agent incident.

## Example

LangChain's GTM Agent wakes on Salesforce events. "When a new lead comes in, it first checks for reasons not to reach out, like a recent support ticket or a teammate's email earlier that week. Then it researches the lead and sends the rep a draft in Slack to approve." The wake-up is an event, the first step looks for reasons not to act, and a person approves the side effect. The post reports no result for this agent.

## Key Takeaways

- Start from a webhook or cron job that runs one bounded task. Add self-scheduling only when a run cannot finish the goal.
- Let a wake-up end in silence, and cap unsolicited offers. LangChain's how-to uses a `[quiet]` reply and a default of at most one unsolicited offer in any 24 hours, with no measured result.
- Write the stop plan before launch: the runs, the schedules, and the tool that creates schedules.
- Give the trace store a way to attach outcomes days late, and do not treat a clean reply as success.
- Treat LangChain's definition of "persistent agent" as a vendor definition. OpenAI and Anthropic each document part of the design. None of the sources cited here measures the payoff.

## Related

- [From Task Agents to Goal Agents: Harness Additions](../../workflows/task-to-goal-agent-harness-additions.md) - goals, triggers, inbox, and feedback for the goal case
- [Choosing a Scheduled Agent's Firing Interval](scheduled-agent-firing-interval.md) - cadence for a scheduled wake-up
- [Whose Permissions a Self-Scheduled Agent Run Carries](../../security/self-scheduled-run-authority.md) - authority on agent-created schedules
- [Deep Agent Runtime: The Layer Beneath the Harness](deep-agent-runtime.md) - durable execution, lifecycle controls, streaming
- [Designing Proactive Agent Check-Ins: Signal, Review, and Memory](proactive-agent-check-in-design.md) - check-in design for the same vendor's proactive agents
