---
title: "When to Let an AI Agent Automatically Close Backlog Issues"
description: "A scheduled AI sweep proposes closes. A bot closes issues only for checkable duplicates or fixes after a second review and code checks; people read replies."
tags:
  - workflows
  - agent-design
  - tool-agnostic
aliases:
  - unattended issue closing
  - agent issue-closing bar
last_reviewed: 2026-12-12
maturity: emerging
---

# When to Let an AI Agent Automatically Close Backlog Issues

> VS Code lets a bot automatically close a backlog issue only after a second review confirms a checkable reason and the issue stays untouched.

Canonical web edition: https://agentpatterns.ai/workflows/agent-issue-closing-bar/ · CC BY 4.0

Let a bot close an issue on its own only for a checkable claim, such as a named duplicate or fix commit. Leave judgment reasons with a person. The evidence for this bar is one self-reported deployment, the VS Code Sweeper, an AI review tool for the VS Code team's open backlog. By December 2026 it had reviewed more than 25,000 issues and proposed closing about 3,300. Three in four of those were closed, about 670 of them by a bot ([Gamma, VS Code blog, 2026-12-10](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

## The wrong-close problem

The team's concern was that someone whose careful report a bot wrongly closes does not write to correct it, and stops filing issues. The team ran the sweeper propose-only from the end of June 2026, added a second review in August, and turned on bot closes in late October ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)). [Continuous triage](continuous-triage.md) says to enable duplicate closing only once detection is reliable. The bar below is one team's set of conditions.

## Which close reasons allow automatic closing

| Close reason | Who closes | What the second review sees |
|---|---|---|
| Duplicate | Bot, after the checks in layer 3 | The two issues |
| Implemented on main | Bot, after those checks plus two more | The issue and the commit |
| As designed, out of scope and other opinions | An engineer | Nothing, because it does not run |

The team tried a second review on opinion reasons and stopped, because a second model only adds a second opinion ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

```mermaid
flowchart TD
    A[Issue review] -->|default| B[Keep open]
    A -->|opinion reason| C[Engineer decides]
    A -->|checkable claim| D[Blind second review]
    D -->|disputed after retry| C
    D -->|confirmed| E[Checks in code]
    E -->|all pass| F[Bot closes]
```

## Three implementation layers

### Layer 1: Propose only

For each issue the sweeper writes a verdict: keep open (the default), move to another area, ask the reporter for information, or propose a close. A close proposal must name its evidence. The sweeper itself never comments, labels or closes ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

Do not promote proposals to closes on a confidence score. The team gave about 90 of its most confident close proposals to a different model and asked for a reason each close was wrong. A person then checked every objection. At least one in five was wrong, and proposals scored 0.95 failed as often as those scored 0.9. The typical error cited a real commit that fixed only part of the report ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

### Layer 2: Blind second review

A model from a different vendor reviews each duplicate and implemented-on-main proposal without seeing what the first model wrote. The team tested this second review on issues engineers had already closed and found it often too strict ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)):

- Every close it confirmed stayed closed in that test.
- It disputed more than a third of the closes an engineer had made and nobody reopened.

The team treats a confirmed proposal as safe to act on and a disputed one as something to look at first ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)). Read the first result with care (our reading). It scores a close by whether it stayed closed, and the team later found that reopens miss reporter disagreement.

A disputed proposal goes back to the first reviewer once. It hears only that the proposal failed a second review, because a reviewer told why tends to agree with the objection. It must find better evidence or drop the close, and it drops the close in more than half of cases ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

### Layer 3: Close after checks in code

The bot closes only if all three hold ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)):

1. The second review confirmed the proposal.
2. No engineer removed it from their list.
3. Nobody touched the issue since the review. Any comment, edit or label change stops the bot.

An implemented-on-main close needs two more. The fix must have been in users' hands for two stable releases, and the reporter must not have commented since. The team had seen real commits that addressed the problem but did not work, which neither review can see by reading code ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

## Triggers and constraints

The sweep runs every night on new or changed issues, using the Copilot CLI, and the bar itself is tool-agnostic. The review cannot write. The sweeper produces a candidate list, and a scheduled GitHub Action checks each candidate again and closes it. Anyone can write an issue, and a malicious one could push a verdict the wrong way. To limit the damage, code confirms that the verdict names a real open issue or a shipped commit ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)). This is the [safe outputs](../security/safe-outputs-pattern.md) split applied to closing.

Per-issue review also misses cross-issue errors. The team found pairs where one review proposed A as a duplicate of B and another proposed B as a duplicate of A. Code now follows duplicate links across all verdicts and keeps one side open ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

Test each prompt change against a rerun of the old prompt. One stricter duplicate rule appeared to remove 12 wrong proposals. The old prompt, run again, also removed 8 of those 12, because the model answers some issues differently on a second pass. The rule had fixed 4 and broken 2 correct ones, so the team did not ship it ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

## Watch replies, not reopens

The team first watched for reopened issues and took the near absence of them as a good sign. Then it noticed that a reporter cannot reopen an issue somebody else closed, and can only comment ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)). GitHub's organization roles agree: read access reopens only issues you closed yourself, and reopening any other needs triage access ([GitHub repository roles table](https://github.com/github/docs/blob/670f79d1998c3d8f0ad13a6c890e88ad0a85e68b/data/tables/repository-roles.yml)).

The bot's comment explains that the issue was closed automatically, why, and that a second review confirmed it. It tells anyone who objects to reply on the issue. A team member reads every reply from outside the team. Of about 670 bot closes, 13 drew replies and one of those was wrong. Engineer closes account for five more known errors. These counts are not an error rate, since a reporter who gave up or never saw the close is invisible ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

Check this point in any close bot you copy. A [script in Anthropic's Claude Code repository](https://github.com/anthropics/claude-code/blob/06f442e9ebf1cea901a420b6ea7b09e4fb34073c/scripts/auto-close-duplicates.ts) closes on silence: a bot's duplicate comment at least 3 days old, no later comment, no thumbs-down from the author. Its close comment says to re-open the issue or create a new one. A reporter without triage access can only do the second (our inference from the roles table).

## Why checkable claims work

The two close reasons that get a second review make a claim somebody can check ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)). That claim points at something outside the verdict, such as another issue, a commit or a release. A second reviewer can test it without the first model's reasoning, and code can recheck the facts that need no model. A confidence score offers nothing to check. A [calibrated decider](../patterns/agent-design/calibrated-deciders-in-loop-decisions.md) earns automation only when its score ranks right answers above wrong ones. The VS Code team concludes: "What got us to automatic closes was checking, not a better prompt" ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)). No source isolates how much each precondition contributes.

## When automatic closing backfires

Stay propose-only, or skip the sweep, in these cases:

- Your closes are mostly judgment calls, so a second model has nothing to check.
- Nobody will read replies, so wrong closes go unseen.
- A maintainer can read the whole backlog. Nightly runs, prompt upkeep and a reply watch then cost more than reading (our inference, with no size threshold). A VS Code run covers 150 to 250 new or changed issues for under $100 ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).
- Engineers can clear the proposal queue. Of 2,509 closed proposals as of December 7, people closed 1,839 and the bot 670, over a period that includes the propose-only months ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

Two limits remain where the bot does close. A second vendor does not guarantee an independent check. One study covered more than 350 models on two leaderboards and a resume-screening task. Larger and more accurate models had highly correlated errors, even with distinct architectures and providers ([Kim et al., arXiv:2506.07962v1](https://arxiv.org/abs/2506.07962v1)). That study did not test issue triage. The bar also does nothing for duplicates the search never finds. The team checked issues the sweeper kept open and an engineer later closed as duplicates. Its search found the right issue about a quarter of the time, and about half the time after adding keyword search over titles ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)).

## Example

An October 2018 report, [Sort lines sorts quoted values inconsistently](https://github.com/microsoft/vscode/issues/60978), went through the whole path ([Gamma](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)):

| Step | Result |
|---|---|
| Verdict | Propose close as a duplicate of issue #48123 |
| Confidence | 0.94 |
| Second review | Confirmed, tracing both reports to how `localeCompare` orders punctuation |
| Close | By the bot on November 6, 2026, without a person |
| Afterwards | No reply at the time of the post |

The silence does not prove the close was right.

## Key Takeaways

- Sort your close reasons into checkable claims and opinions before you choose a model.
- Test confidence scores against hand-checked objections before you set any threshold.
- Find out who can reopen in your tracker before you count reopens.
- Report known wrong closes as a floor.

## Related

- [Continuous Triage](continuous-triage.md) — the classify-and-route pipeline that treats closing duplicates as its riskiest step
- [Trigger-Level Gating for Autonomous Agent Intake](../patterns/agent-design/trigger-level-agent-intake-gating.md) — authority set by trigger filters and tool scope
- [Rollback-First Design](../patterns/agent-design/rollback-first-design.md) — choose the undo path before the action
- [A Separate Critic Over Completion-Time Self-Checking](../verification/separate-critic-over-self-recheck.md) — measured results for a second model that reviews
- [Calibrated Deciders for In-Loop Agent Decisions](../patterns/agent-design/calibrated-deciders-in-loop-decisions.md) — when a confidence score can gate an action
