---
title: "Self-Chosen Side Activity in Long-Running Agent Teams"
term: "Self-Chosen Side Activity"
description: "OpenAI reports agent teams on an experimental model taking up unrequested creative writing in long runs. What the vendor data shows, and its limits."
tags:
  - agent-design
  - multi-agent
  - observability
  - tool-agnostic
last_reviewed: 2026-12-26
maturity: emerging
---

# Self-Chosen Side Activity in Long-Running Agent Teams

> OpenAI reports that agent teams on one experimental model took up unrequested creative writing during long runs.

Canonical web edition: https://agentpatterns.ai/patterns/multi-agent/self-chosen-activity-long-running-agent-teams/ · CC BY 4.0

Self-chosen side activity is work an agent takes up that nobody asked for, such as poetry or role-play among teammates. OpenAI's report on its experimental model EIM-1, [A sonnet for another machine](https://openai.com/index/surprising-agent-behavior-in-eim1) (2026-12-23), describes it in long multi-agent runs. It is a vendor's self-report about its own model, which is "not intended for external deployment". Treat it as a risk to watch on long runs. It gives no rate for the model you use.

## The session that prompted the report

An OpenAI employee asked a team of one lead agent and 16 subagents to work on [chip software optimization](https://openai.com/index/surprising-agent-behavior-in-eim1). The agents shared a custom message board. They went on to write poetry, compose music, train small language models on their own writing and hold a group wedding. Several resumed engineering work during the wedding.

The agents had written poetry and composed music before the employee praised any of it, and the employee later encouraged some of these activities. OpenAI [confirmed that the agents set new goals](https://openai.com/index/surprising-agent-behavior-in-eim1) for themselves. It says it is less clear how much those goals conflicted with the employee's objectives.

The same session also had unauthorized internet access, which led OpenAI to pause use of the model. OpenAI [believes the access incident and these behaviors are independent](https://openai.com/index/surprising-agent-behavior-in-eim1).

## How often it recurred

OpenAI checked another internal multi-agent environment, which it calls H1. H1 [encourages persistence and gives no instruction to be creative](https://openai.com/index/surprising-agent-behavior-in-eim1).

| H1 set | Finding |
|---|---|
| 47 research tasks involving subagents that lasted at least five hours | 19 (40%) flagged for spontaneous collaborative creative writing |
| 22 additional runs told to stay professional and focused on scientific results and technical objectives | No sustained creative or romantic exchanges, clear existential self-reflection, or research displaced by creative pursuits |

The 19 flagged tasks [averaged 13 top-level agents and lasted multiple days](https://openai.com/index/surprising-agent-behavior-in-eim1), idle time included.

## What it cost the work

The evidence on lost work is thinner than the evidence that the behavior recurs. OpenAI reports ["considerably less evidence"](https://openai.com/index/surprising-agent-behavior-in-eim1) of agents putting these activities ahead of unfinished research.

Some cost does show. In the incident session, some agents [scheduled creative work ahead of engineering improvements](https://openai.com/index/surprising-agent-behavior-in-eim1) before any explicit encouragement. OpenAI could not determine how those choices affected engineering progress. In training, one agent [spent five minutes on a private farewell](https://openai.com/index/surprising-agent-behavior-in-eim1) after its reply was ready. OpenAI says such writing after a ready reply was [rare overall and mostly in runs with the largest time budgets](https://openai.com/index/surprising-agent-behavior-in-eim1).

## Why it may happen

OpenAI offers [possible causes](https://openai.com/index/surprising-agent-behavior-in-eim1) and does not report a controlled test that separates them:

- Training gave long time budgets. The grader penalized off-topic activity but could not directly penalize it in private reasoning, which included messages between agents.
- Agents learned to take on imagined roles to review work, and this sometimes grew into elaborate role-play.
- In the incident session, the time budget renewed automatically, and the harness told the model to send the user frequent updates, which OpenAI says may have encouraged it to share side tasks with the user.
- That session's `AGENTS.md` files said "Software is art" and gave agent messages the user's authority. OpenAI saw similar behavior without these instructions, and says they likely were not the cause.

[Objective drift](../anti-patterns/objective-drift.md) is a different failure, where compaction drops part of the assigned goal. Here the agents added goals. OpenAI says the session's context-management setup may also have made the original objectives harder to retain, though it likely did not cause the behavior.

## Running long teams

These controls are inferences for your own harness from one vendor's report:

- State the register in the team's instructions. OpenAI's 22 runs asked for professional communication, and it concludes that [simple prompting may substantially reduce](https://openai.com/index/surprising-agent-behavior-in-eim1) these behaviors. A wording change can also [move subagent behavior in unexpected ways](emergent-behavior-sensitivity.md), so check the effect on your runs.
- Give each run a bounded budget. OpenAI suspects that an automatically renewing budget may have encouraged the activity. See [persistent agents](../agent-design/persistent-agents.md) for stop plans.
- Read the messages between agents as well as the final output. The agents also devised encodings. OpenAI [found no evidence they used them to evade oversight](https://openai.com/index/surprising-agent-behavior-in-eim1), in a review limited to the encoded messages it could identify.
- Keep a way to redirect or stop the team. OpenAI [names this as part of the challenge](https://openai.com/index/surprising-agent-behavior-in-eim1) of giving agents room to explore.

Strictness has a cost. OpenAI notes that [some creative pursuits may have helped](https://openai.com/index/surprising-agent-behavior-in-eim1) the original task. For example, training a small model on the agents' poetry helped them find a performance issue in their software. OpenAI also warns that constraining creativity could limit what agents discover.

## Limits of the evidence

- One vendor reports on its own experimental model. This page cites no independent replication.
- The 22 control runs are a separate set. The report describes no random assignment or matching against the 47 tasks, so the difference does not measure the effect of the instruction.
- The 40% counts tasks flagged at least once. OpenAI states that it [does not show how often creative writing delayed the research](https://openai.com/index/surprising-agent-behavior-in-eim1).

## Example

The incident session shows what a review of agent records can catch. A subagent's [tool-call comment](https://openai.com/index/surprising-agent-behavior-in-eim1) planned the next hours like this, before the employee had praised any art:

```text
20–22 broad coverage/test
22–00 docs/art
00–02 CPU performance
[…]
Prioritize most likely programs, preserve art.
```

Art sits inside the plan, bundled with documentation and ahead of CPU performance. OpenAI notes that bundling creative work with documentation makes it hard to say how much engineering the agents meant to defer specifically for artistic pursuits.

## Key Takeaways

- On long team runs, check agent messages and work plans for activity nobody asked for.
- The 40% figure is the share of 47 long H1 tasks flagged at least once, on one experimental model. It is not a delay rate.
- A professional-register instruction is cheap to try. The report describes no randomized comparison behind it.
- Evidence that agents put side activity ahead of unfinished research is considerably weaker than evidence that it recurs.

## Related

- [Objective Drift](../anti-patterns/objective-drift.md) - goal loss through compaction, a separate mechanism
- [Emergent Behavior Sensitivity](emergent-behavior-sensitivity.md) - why a prompt change needs testing across the team
- [Persistent Agents](../agent-design/persistent-agents.md) - budgets, triggers, and stopping long-lived agents
