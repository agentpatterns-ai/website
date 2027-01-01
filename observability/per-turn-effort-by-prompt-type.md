---
title: "Measure Agent Work per Turn by Prompt Type in Your Traces"
term: "Per-Turn Effort by Prompt Type"
description: "Count model calls and minutes per agent turn, group turns by prompt type, and compare with your reaction. One 43-turn case shows the method and its limits."
tags:
  - observability
  - human-factors
  - cost-performance
  - tool-agnostic
last_reviewed: 2026-12-27
maturity: emerging
---

# Measure Agent Work per Turn by Prompt Type in Your Traces

> Count model calls and minutes in each agent turn, group turns by prompt type, then check whether extra work bought results you liked.

Canonical web edition: https://agentpatterns.ai/observability/per-turn-effort-by-prompt-type/ · CC BY 4.0

Per-turn effort by prompt type is the model calls and minutes each kind of message triggers in your session traces. A turn runs from your message to the end of the agent's response. Group turns by what the message asked for, then compare each group's work with how you felt about the result. A long turn is a cost to check. It does not show that the result is good.

The worked case below is one person on one project. Use it as a template for your own traces, and do not treat its numbers as a rule.

## When this reading applies

- Your traces record model calls, tool calls and time for each turn.
- You can give each message one type and grade your reaction to what it produced.
- Each type you compare has enough turns that one hard task does not decide the result.

## How to read your traces

These steps follow the method in [Wang's case study](https://www.braintrust.dev/blog/muse-code-wrapped).

1. Split the session into turns and count model calls, tool calls and minutes in each.
2. Tag each message. A nudge asks the agent to keep going without new information. Feedback reacts to a result with a specific change. A spec spells out exact constraints.
3. Keep build requests and questions out of the comparison, because they ask for different amounts of work by nature.
4. Grade your reaction from your next message: happy, neutral or unhappy.
5. Compare groups by their medians. Use rank correlation to test whether work tracks reaction.

## Why it works

Turn-level counts put the cost next to the message that started it. That matters because a costlier run is not certain to be a better one. In repeated runs of the same agentic coding tasks, [Bai and colleagues](https://arxiv.org/abs/2604.22750v4) found that "higher usage does not guarantee higher accuracy". They measured token use against accuracy, which differs from your reaction to a turn.

When the agent is stuck, make your next message add information. Claude Code's [best practices](https://code.claude.com/docs/en/best-practices) say a specific prompt helps "because it gives Claude information it doesn't already have". No source cited here establishes why a bare nudge would draw more work than other messages.

## What to change after a costly nudge

- Say what is wrong. Name the file, the symptom and what fixed looks like ([Claude Code best practices](https://code.claude.com/docs/en/best-practices)).
- Give the agent a check it can read, such as a test, a build exit code or a browser screenshot ([same guide](https://code.claude.com/docs/en/best-practices)).
- Ask for one change per turn. This is the case author's judgement from the traces, and no comparison in the post tests it ([Wang](https://www.braintrust.dev/blog/muse-code-wrapped)).

## When this backfires

- The agent stopped early on an agreed plan. A long turn after "continue" is then the work you wanted. Claude Code's guide says that if a run does stop short, [say `continue`](https://code.claude.com/docs/en/best-practices).
- A harness sends the continuation for you. [A goal-driven loop with a budget cap](../loop-engineering/goal-driven-autonomous-loop.md) injects a message after each turn. It re-states the objective, reports the remaining budget, and demands a completion audit.
- Your session has few turns. With groups as small as 4 or 8, a few hard turns can change which type looks most expensive.
- Nudges cluster on stuck or late work. The task may then cause the long turn. In the case below, frustration rose with turn number in the first session (rank correlation +0.44 over 25 turns).
- Your changes are independent and each is checkable. One change per turn then adds round trips.
- Your work differs from the case. It was a 3D rendering project where Wang sent screenshots as visual feedback. Code with tests may behave differently.

## Example

Jess Wang traced a weekend of work with Muse Code and published it on the [Braintrust blog](https://www.braintrust.dev/blog/muse-code-wrapped). Braintrust makes the tracing integration Wang used. The project took 43 turns across two sessions. Wang wrote: "With one person and 43 messages, these are patterns from a small sample".

| Prompt type | Turns | Median model calls | Median time |
|---|---|---|---|
| "Keep going" nudges | 8 | 15 | 6 min |
| Feedback | 16 | 8.5 | 2.8 min |
| Detailed specs | 4 | 8 | 2.2 min |

Among these three types, nudges drew the most work per turn. Build requests and questions were left out. The post gives an average reaction of −0.40 for nudged turns, on a scale from −1 to +1, and gives no matching figure for the other types.

Two other results keep the table in proportion:

- Longer messages drew more model calls (rank correlation +0.45 over 40 turns, after dropping 3 interrupted ones). Short messages were not the costly ones overall, although nudges are short.
- Model calls showed no relationship with reaction (rank correlation −0.05 over 30 turns with a clear reaction). Tool calls, minutes and tokens looked the same.

An LLM, Claude Opus 5.5, graded each message from its text. The grades are therefore a model's reading of the words. They do not record how Wang felt.

## Key Takeaways

- Write down the group size beside every median. A group of 4 is an anecdote with a number on it.
- Check where your nudges fall in the session before you blame them for the cost.
- Separate "the agent stopped early" from "the agent is stuck". Only the second needs new information from you.

## Related

- [Label Prompt Intent Before Comparing Prompt Counts](../human/prompt-intent-mix.md) — why a prompt total hides how much work you delegated
- [Intervention Rate as a Diagnostic North Star](../human/intervention-rate-diagnostic-north-star.md) — another session measure that needs reading in context
- [Steering Running Agents](../patterns/agent-design/steering-running-agents.md) — how to add information while the agent is still working
- [Making Application Observability Legible to Agents](observability-legible-to-agents.md) — how to give the agent a screenshot or log it can check
