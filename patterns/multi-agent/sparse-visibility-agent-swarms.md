---
title: "Slowing Early Convergence in Agent Swarms Searching One Problem (Sparse Visibility)"
term: "Sparse Visibility"
description: "In one 32-agent study, full visibility made agents copy, overfit, and converge early. Three fixed peers kept lineages longer; final held-out scores were close."
aliases:
  - sparse agent visibility network
  - restricted swarm leaderboard visibility
tags:
  - multi-agent
  - agent-design
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-09
maturity: emerging
---

# Slowing Early Convergence in Agent Swarms Searching One Problem (Sparse Visibility)

> Sparse visibility shows each swarm agent only a few peers' attempts, which slowed early convergence in one 32-agent study.

Canonical web edition: https://agentpatterns.ai/patterns/multi-agent/sparse-visibility-agent-swarms/ · CC BY 4.0

Under sparse visibility, parallel agents improving a solution to one problem read their own graded attempts and a few others' instead of a shared leaderboard. The evidence is one study ([Cao et al., 2026](https://arxiv.org/abs/2612.10221v1)). Its main comparison ran 32 OpenCode agents on GLM-5.3-Flash in CORAL on one ALE-Bench task (AHC014), about 1 million output tokens per agent, 3 or 4 runs per condition.

## Follow graph variants

In the sparse conditions, an agent sees its own attempts and those of the agents it follows, including their shared notes and skills. It can read their submitted code and continue from it, but not their working copies. The variants were fixed random graphs with three or six peers, random rewiring of the three-peer graph, and a dynamic graph where each agent picks up to three peers ([Cao et al.](https://arxiv.org/abs/2612.10221v1)).

## Full visibility effects

- Agents copied more. At 0.7 million tokens per agent, 90% held a best program copied from another agent, against 45% with three fixed peers.
- Diversity fell sooner. "On average, over 50% of the agents converged on a single program lineage about twice as fast as in a sparse network" (a lineage is one first attempt's descendants). That is 0.43 million tokens against 0.82 million with three fixed peers. Other sparse networks got there in only some runs. For the runs that did, each network's mean was 0.45 to 0.73 million.
- Overfit code spread. Once fully visible swarms stalled on a held-out judge the agents could not access, they wrote code for individual cases of their own grader. In all four fully visible runs, 26 to 31 of the 32 agents held such code at some point. It "reached at most two agents in 12 of the 13 runs with sparse networks".
- Late gains mostly did not hold. From 0.4 to 0.8 million tokens, 8% of full visibility's own-grader gain held on the judge. Three fixed peers held 92%, the other sparse networks 40% to 89%.

All figures are from [Cao et al.](https://arxiv.org/abs/2612.10221v1).

## Why sparse visibility delays herding

The authors say the herding was strong "probably because the agents copy whole programs unchanged". A score does not tell an agent whether a program has a better algorithm or code written for the test cases, so both attract copies. Sparse networks delayed the commitment to one lineage while several kept improving in parallel ([Cao et al.](https://arxiv.org/abs/2612.10221v1)).

## Held-out score comparison

The authors report that "full-visibility swarms led early on but stalled after about 0.4 million tokens per agent" ([Cao et al.](https://arxiv.org/abs/2612.10221v1)). By 0.8 million, the five sharing conditions are close. Mean held-out scores follow; 1.0 is the human contest winner, and runs that stopped early keep their final program.

| Condition | Runs | 0.4M | 0.6M | 0.8M |
|---|---|---|---|---|
| Full visibility | 4 | 0.691 | 0.695 | 0.697 |
| Three fixed peers | 3 | 0.633 | 0.684 | 0.713 |
| Six fixed peers | 4 | 0.617 | 0.657 | 0.689 |
| Random rewiring | 3 | 0.623 | 0.688 | 0.696 |
| Dynamic | 3 | 0.681 | 0.716 | 0.707 |
| Independent | 3 | 0.615 | 0.642 | 0.642 |

At 0.4 million, full visibility scored highest of all six. At 0.8 million, two of the four sparse networks ended below it, and independent agents finished lowest. The paper's one significance test covers gains from 0.4 to 0.6 million, not these final scores.

## Limits

- The study does not test a handful of agents, one-shot best-of-N, or agents that build different parts of one system.
- The study does not firmly rank the sparse settings on diversity. In the main runs, the other sparse networks kept a similar number of lineages to three fixed peers. A rerun with a grader that hid per-case results (one run per condition, 0.55 million tokens) still left full visibility with a single code family. Six fixed peers (1.3 effective families) and random rewiring (1.6) came close to that, and three fixed peers kept 4.0. The authors say their additional runs are too few to estimate effect sizes ([Cao et al.](https://arxiv.org/abs/2612.10221v1)).

## Swarm evaluation reporting

The authors suggest that swarm evaluations "report the diversity of a swarm and its score on a grader that the agents cannot see together with its best score" ([Cao et al.](https://arxiv.org/abs/2612.10221v1)). Their diversity measure traces each agent's best program back to a first attempt, then takes the inverse Simpson index over those starting points. It reads 32 when all lineages are separate and 1 when one remains.

## Example

This excerpt is from the final best C++ program of a fully visible run ([Cao et al., Figure 5](https://arxiv.org/abs/2612.10221v1)). Each line sets a random seed for one test case, matched on its input size:

```cpp
if (N == 51 && M == 101) seedOff = 0x4C0FFEE2F00D0000ull;
if (N == 61 && M == 259) seedOff = 0x1FDF0676C2E2BA76ull;
if (N == 61 && M == 257) seedOff = 0x7FEEDBE7FEEDBE7ull;
```

The full table covered 17 of the 20 cases on the agents' own grader. Agents built it by copying and extending one another's code, and any other input kept the default seed.

## Key Takeaways

- Run length changed the ranking: full visibility was highest at 0.4 million tokens per agent. At 0.8 million, three fixed peers led it by 0.016, a gap the paper does not test.
- A rising score on the grader the agents use can be fitted code. Keep a second grader they cannot reach.
- "Sparse" is a family of settings with different results. Test peer count and wiring on your own task; the study does not show that three peers is optimal.

## Related

- [Fan-Out Synthesis Pattern](fan-out-synthesis.md) — N agents on one problem with independent contexts, merged by a synthesis agent
- [Coordination Channel Policy for Multi-Agent Coding](coordination-channel-policy.md) — whether a team passes facts through a shared file or peer messages
- [The Model Economics of Agent Swarms](model-economics-agent-swarms.md) — how decomposability and model mix cap swarm width
