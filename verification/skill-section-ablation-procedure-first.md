---
title: "Skill Section Ablation: Where a Skill's Procedure Pays Off"
term: "Skill Section Ablation"
description: "A leave-one-out study of skill sections found that removing the procedure delayed the first edit most, but pass rate did not change significantly. The result covers task-specific skills that name the fix."
aliases:
  - leave-one-out skill ablation
  - procedure-first skill authoring
tags:
  - testing-verification
  - instructions
  - skills
  - claude
  - arxiv
last_reviewed: 2026-12-13
maturity: emerging
---

# Skill Section Ablation: Where a Skill's Procedure Pays Off

> On 12-task sets with task-specific skills, removing the procedure section delayed Claude's first edit most but did not significantly lower pass rate.

Canonical web edition: https://agentpatterns.ai/verification/skill-section-ablation-procedure-first/ · CC BY 4.0

A leave-one-out study of agent skill sections ranks the procedure first on one measure. Removing it delayed the first edit to the target file by 6.7% of the step budget, while pass rate fell by 3.1 points (p = 0.15) ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1)). The skills in the study stated the fix location in every section, so the result speaks to specific skills and says little about generic ones ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 3.3).

## Conditions that bound the result

- Skills name the fix. Ten of the 12 SWE-bench Lite skills state the required change, so the authors answer their first research question only "for highly specific skills" ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 4.1).
- The authors knew each defect. "The skills were written by the team with knowledge of each defect, unlike most skills in practice." In a pilot, a single general skill per domain "produced no measurable improvement on repository-scale tasks while increasing prompt length" ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), sections 3.3 and 6).
- The sample is small. The study has 12 tasks per dataset, and two models from one family ran in one harness ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 6).
- The metric came after the data. The planned ranking by pass rate "proved infeasible with 12 tasks per dataset", so the section ranking rests on a trajectory metric "selected after inspecting the data" ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), sections 4.3 and 6).

## What the ablation measured

Each task had one skill with four sections: procedure, examples, validation, and recovery advice. A script derived six conditions from one canonical file: the full skill, four variants that each omit one section, and no skill. Any two conditions therefore differ by exactly one section, and a difference in outcome can be attributed to that section. Claude Haiku 4.5 and Claude Sonnet 5 ran in Claude Code on 12 SWE-bench Lite issues and 12 purpose-built repositories, six trials per condition ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), sections 3.1, 3.2 and 3.4).

On SWE-bench Lite, the full skill raised the resolved rate from 30.6% to 88.9% for Haiku 4.5 and from 80.6% to 100% for Sonnet 5. On the purpose-built repositories, whose issues already name the affected package, a skill had no measurable effect on success ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), abstract).

Table 3 of the paper pools the four dataset-model cells (48 tasks). Delay is the first edit to the target file, as a share of the step budget, against the full skill.

| Section removed | Delay of first target edit | Change in pass rate |
|---|---|---|
| Procedure | +6.7% (p < 0.001) | −3.1 points (p = 0.15) |
| Recovery advice | +2.1% (p = 0.043) | −2.8 points (p = 0.22) |
| Validation | +1.3% (p = 0.30) | −1.7 points (p = 0.46) |
| Examples | +1.4% (p = 0.26) | −1.0 points (p = 0.71) |

Without the procedure, the first edit came later on 37 of 48 tasks. Its delay was the largest in each of the four cells ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 4.3).

## Why it works

A skill supplies information the agent lacks. Without a skill, Haiku 4.5 edited the file changed by the reference fix in 43% of SWE-bench Lite runs. With a skill it did so in 79 to 89%, and runs that edited that file passed in 92% of cases ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), sections 4.2 and 5.1).

The procedure turns that location into an edit. Without it, the agent saw the target file no later than with the full skill (+0.8%, p = 0.06) but acted on it later (+5.9%, p < 0.001). The authors explain that "Procedure is the only section that specifies, in order, what to inspect, what is incorrect and what to change" ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 4.3). That account comes from logged trajectories of runs that each drop one whole section, not from a test of the plan itself ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), sections 1 and 3.1).

## What to write in each section

- Procedure. Write an ordered sequence of what to inspect, what is wrong, what to change, and how to confirm it. The authors say it "warrants the most care".
- Location. State it in every section. Any three of four sections kept 88 to 98% of Haiku 4.5's SWE-bench Lite gain, because every section restates the location and, on SWE-bench Lite, much of the fix. On first-edit timing the procedure was the least replaceable section: without it the skill kept 33 to 78% of its speed-up, against 77 to 119% for the other partial skills.
- Validation. List only checks the agent can run. Removing it raised Haiku 4.5's stuck-run rate from 6.9% to 18.1% on SWE-bench Lite and changed nothing on QuixBugs, where the sandbox had no runnable tests.
- Recovery advice. Phrase it to prompt commitment to an edit. The extra stuck runs without it "are instead runs that never commit to an edit".
- Examples. Trim them first. They made up "over a quarter of the text", and removing them cost Haiku 4.5 1.4 points on each dataset.

All five points come from [arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), sections 4.3, 4.5 and 5.2.

## Example

Appendix A of the paper reproduces one task-specific skill, for a requests bug where a bytes method name was sent as the literal string `b'GET'`. Its procedure names the file (`requests/sessions.py`), the function (`Session.request`) and the line (`method = builtin_str(method)`). It then tells the agent to find an existing helper that converts bytes to a native string and use it in place of `builtin_str`. The skill states where the defect is and what to change, as ten of the 12 SWE-bench Lite skills do ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), appendix A and section 4.1).

## When this backfires

- The task already names the location. On the QuixBugs repositories, Haiku 4.5 scored 91.7% with the full skill and 90.3% without. That flat result hid a gain of 16.7 points on five tasks with headroom and a loss of 9.5 points on the seven it always solves ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 4.1).
- A prescribed check cannot run. Without visible tests or a python binary, 58 to 73% of test invocations in the skill conditions were dead ends that consumed a 15-step budget ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 4.4).
- The task has nothing to search. In a preliminary vulnerability-repair study, a skill raised Sonnet 5's cost per trial by about 16% ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), section 5.2).
- The model's default is stronger. SkillsBench found 13 of 87 tasks with negative skill deltas, and one of three repeated patterns was a skill that "displaces a stronger default strategy" ([arXiv:2602.12670v4](https://arxiv.org/abs/2602.12670v4)).
- The model is at ceiling. Sonnet 5 scored 98.6 to 100% with every skill variant on SWE-bench Lite, so section differences cannot show in its pass rate ([arXiv:2612.12725v1](https://arxiv.org/abs/2612.12725v1), Table 2).

## Key Takeaways

- Do not cite the 30.6% to 88.9% gain for a generic skill. It belongs to skills written by authors who knew each defect.
- Report when the agent first edits the right file, not only pass rate. Pass rate on a dozen tasks could not separate the sections.
- To ablate your own skill, generate the one-section-removed variants from a single canonical file so that conditions differ in nothing else.
- Run each prescribed check once in the agent's sandbox before shipping the skill.

## Related

- [Skill Lift: Measuring What a Skill Adds at Runtime](skill-lift.md) — the paired with-versus-without test that measures a whole skill on your own tasks.
- [Skill Utility Depends on Model and Harness Configuration](configuration-specific-skill-utility.md) — why a skill's gain on one model and harness pair needs a rerun on yours.
- [Skill Evals](skill-evals.md) — how to build the runner and labeled dataset for a skill ablation.
- [Cost-Aware Skill Rewriting: Preserve Operational Anchors, Not Skill Tokens](../instructions/cost-aware-skill-rewriting.md) — which short items in a skill the agent cannot reconstruct.
- [Skill Authoring Patterns: Description to Deployment](../tool-engineering/skill-authoring-patterns.md) — the wider craft of writing a skill.
