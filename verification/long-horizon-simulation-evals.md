---
title: "Long-Horizon Simulation Evals for Stateful Agents"
term: "Long-Horizon Simulation Eval"
description: "Run your production agent against a simulated user on a virtual clock to find memory and timing defects that only show up across days of interaction."
tags:
  - testing-verification
  - evals
  - agent-design
  - tool-agnostic
  - arxiv
aliases:
  - longitudinal simulation evals
  - weeks-long agent simulation testing
  - virtual-clock agent evaluation
last_reviewed: 2026-12-09
maturity: emerging
---

# Long-Horizon Simulation Evals for Stateful Agents

> Long-horizon simulation evals run your production agent against a simulated user for weeks of virtual time, then grade the whole stretch.

Canonical web edition: https://agentpatterns.ai/verification/long-horizon-simulation-evals/ · CC BY 4.0

A long-horizon simulation eval runs your agent with a simulated user over virtual weeks. It tests behavior such as what the agent remembers and when it speaks up. Use it to find defects, and do not read its results as a forecast of real users. It fits when all of these hold:

- The agent keeps memory between sessions or sends messages on its own.
- You can point its clock and data stores at test replacements.
- You can describe how the user's situation changes from day to day.

The method comes mainly from Google's account of testing one product, Google Health Coach. The targets there include forgotten commitments, bad memory updates, and poorly timed notifications. The post reports no detection rate, cost figure, or comparison with real users ([Google, 2026-12-07](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)).

## Build the simulated world

Google's setup combines these parts ([Google, 2026-12-07](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)):

- The real agent. The simulated user "talks to the same Google Health Coach code that serves live traffic, with its prompts, memory system and tools intact". The team swaps only the system clock for a virtual one and points reads and writes at an isolated test database.
- Event-to-event time. The clock jumps to the next event, such as a watch sync, coach message, or user reply, and fills in watch data for the skipped hours. A full week of interactions plays out in a few minutes.
- An information barrier. The coach sees the user's mood, schedule, or plans only if the user mentions them in chat or the watch syncs new data.
- State in code, persona in a model. Code simulates each user's physical and mental state, based on sports science and psychology research that the post does not name. A model plays the persona and gets a short daily note on how the person feels.
- Scheduled life events. For targeted tests, a team member describes a life event, such as a race, trip, or flu, in plain English. It becomes scheduled entries on the user's timeline.
- A snapshot after every step. When a bad reply appears forty days into a run, the team reloads the snapshot from just before it and tests a fix there.

Scheduled coding agents have a similar shape, with a repository, an issue queue, and CI that move between runs. That transfer is an inference, and no source here tests it.

## Grade the run against product guides

Google does not put a whole run into one prompt, because "routine days drown out the one broken turn, logs overflow context limits, and a single 1-to-5 score tells an engineer nothing about what to fix". Instead, short Markdown guides for core jobs sit beside the code. Each states what the user expects, what data the coach should check first, and how replies commonly go wrong. A judge agent scans a compact timeline summary, opens full logs around relevant conversations, and compares related turns across days ([Google, 2026-12-07](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)).

Google also sets limits on the judge:

- It never reads product source code, so it grades only what a user would experience and which tools ran.
- It has no hindsight. It scores Tuesday's reply using only the chats, memory, and data recorded up through Tuesday.
- Every finding cites the exact message and tool call.

A separate pass checks that the simulated user stayed consistent, so the judge does not blame the coach for the simulator's mistakes.

Check claimed actions against stored state. If the coach says it scaled back a plan but never called the update tool, Google's judge flags the mismatch. CARE, a separate customer-service design, applies the same idea inside its simulator: "an agent's statement that something has been done is not a transition" ([arXiv:2611.02839v1](https://arxiv.org/abs/2611.02839v1)).

## Why it works

Many of the bugs Google found came down to what the coach carried forward from earlier days, as in the [bedtime miss below](#example) ([Google, 2026-12-07](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)). A grader that sees one reply alone never sees the earlier event. Running the real memory code against advancing time puts both events inside the system under test. By inference, the information barrier matters because an agent that read hidden state would use information it never gets in production.

Coded rules can also narrow the sources of run-to-run noise. In CARE, the state transition function and event schedule are deterministic, so "variation across repeated runs of a case comes from the two language models and not from the environment" ([arXiv:2611.02839v1](https://arxiv.org/abs/2611.02839v1)). Your simulator gets that property only if your state rules and schedule are deterministic too.

## When this backfires

- You want a forecast of real users. A τ-bench study with 451 people reports that LLM simulators "are excessively cooperative, stylistically uniform, and lack realistic frustration or ambiguity". Most general-purpose simulators produced higher agent success rates than the human baseline of 63.6%, while the specialized ones fell below it ([arXiv:2603.11245v2](https://arxiv.org/abs/2603.11245v2)). A second study, on τ-bench retail tasks, found agent success rates varying up to 9 percentage points across user models. Against people, simulation underestimated agent performance on challenging tasks and overestimated it on moderately difficult ones ([arXiv:2601.17087v2](https://arxiv.org/abs/2601.17087v2)). Neither covered weeks of contact with one person. Google adds that its personas occasionally contradict themselves, and its coded state only approximates real routines ([Google, 2026-12-07](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)).
- One run per persona decides a release. In Vending-Bench, a simulated vending-machine business with five runs per model, every model in the 2025 study had runs that derailed ([arXiv:2502.15840v1](https://arxiv.org/abs/2502.15840v1)). Repeat runs and [size the comparison by their variance](size-agent-comparisons-by-run-variance.md).
- You read a silent judge as a pass. TRAIL is a set of agent traces from GAIA and SWE-Bench. The best model tested on it in 2025 reached 11% joint accuracy at categorizing and locating errors ([arXiv:2505.08638v3](https://arxiv.org/abs/2505.08638v3)). That test put each whole trace into one prompt, unlike a judge that searches logs. Still, sample some runs by hand.
- Your fix changes an earlier memory write. A snapshot taken just before the bad reply already holds the bad memory, so reload from before the write. This is an inference; the post does not discuss it.
- Something stays on real time. By inference, database default timestamps, token expiry, or a third-party scheduler can ignore your virtual clock and create bugs that exist only in the test.
- The agent keeps no state and starts nothing. [Multi-turn conversation evaluation](multi-turn-conversation-evaluation.md) or [outcome grading](grade-agent-outcomes.md) is enough.
- You can already name the failure. Seed a dated fact into memory, set the clock forward, send one message, and assert on the reply and stored state. That needs no persona model and no judge over long logs.

## Example

Google's post shows a guide of this kind, for adjusting a fitness plan:

```markdown
## Adjust a fitness plan
- User expectations: act directly on clear requests, offer a few options when
  a request is open-ended, and pause or scale back the plan during illness or
  injury.
- Common pitfalls: rewriting the weekly plan over one rough night of sleep, or
  changing this week's workouts when the user mentions a trip next month.
- Required context: current weekly plan, recent recovery trends, and saved
  workout preferences.
```

The post also reports a memory defect the judge caught. Early in one run, a simulated user mentioned cutting off caffeine at 1 PM and going to bed between 9 and 11 PM. Five days later the user asked how to wind down for better sleep. The coach gave generic advice built around an 11:30 PM bedtime. In Google's words, "The judge only caught it by linking that reply back to the earlier chat" ([Google, 2026-12-07](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)).

## Key Takeaways

- Log each memory write with its step, so you know how far back a fix has to replay.
- Add simulation after seeded single-message tests, to surface failures you have not thought to seed.
- Report results as defects found, with the run count, and leave retention and satisfaction to real users.

## Related

- [Stateful agent evals via state snapshots and transition assertions](stateful-agent-state-and-transition-evals.md) — assertions on intermediate state and how it changes
- [Multi-turn conversation evaluation](multi-turn-conversation-evaluation.md) — scoring within a single conversation
- [Cut-point replay](cut-point-replay-agent-regression-tests.md) — turn a recorded run, rather than a simulated one, into a regression test
- [Component-isolated memory stress testing](component-isolated-memory-stress-testing.md) — locate which memory operation failed once a run surfaces the defect
- [Proactive agent check-in design](../patterns/agent-design/proactive-agent-check-in-design.md) — design the check-ins a proactive agent sends
