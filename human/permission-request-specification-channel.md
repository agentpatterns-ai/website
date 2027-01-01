---
title: "Permission Requests as a Specification Channel"
description: "Developers use permission requests to add requirements as well as to authorize. What one field study shows, and where to ask once approval is automated."
tags:
  - human-factors
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-25
maturity: emerging
status: current
---

# Permission Requests as a Specification Channel

> Automating a permission request also removes a moment where developers added requirements to a step before it ran.

Canonical web edition: https://agentpatterns.ai/human/permission-request-specification-channel/ · CC BY 4.0

A permission request asks whether a step may run. Developers also use it to say how the step should be done. A classifier or an allow rule can take over only the first job. Plan for the second if you review actions singly, your briefs leave choices open, and someone is there to answer.

## What developers typed

One field study analyzed 88,787 tasks from Claude Code sessions that developers shared from open-source repositories between January and September 2026 ([Chen et al., arXiv:2612.36092v1](https://arxiv.org/abs/2612.36092v1)). It is observational, on one product and one dataset.

Refusals were rare: 96.5% of inferred file-edit requests in the default mode carried no refusal marker. Where developers did respond, the study found ([paper §5](https://arxiv.org/abs/2612.36092v1)):

- In the default mode, 29% of refusals came with typed text. The rest told the agent to stop and wait.
- Across the default and accept-edits modes, 64% of the 437 typed texts told the agent to change approach, scope or order. A danger came up in 4% to 5%, depending on the coding pass.
- Of the 280 texts that redirected the agent, 88% stated a requirement that no earlier prompt in the session had stated. 69% chose among options that would have worked.
- After 86% of those texts, the agent's next relevant action followed the text. The measure stops at the developer's next prompt.

A requirement held in a project instruction file or an earlier session counts as not stated. New requirements about a step that would have worked were only 12% of default-mode refusal markers.

## What automating the decision changes

The same 37 developers and repositories refused 11.4 of every 1,000 file edits that were held for approval in the default mode, and 0.3 of every 1,000 that ran without a request in accept-edits mode ([paper §5.1](https://arxiv.org/abs/2612.36092v1)). In auto mode, file edits inside your working directory run without a prompt, apart from protected paths ([permission modes](https://code.claude.com/docs/en/permission-modes#how-the-classifier-evaluates-actions)). When the classifier blocks a call, the agent gets a reason and no new instruction from you.

The study followed 47 developers who moved from ask-first modes to auto mode. Relative to developers who had not moved, the share of their tasks with a refusal fell by 2.3 percentage points from 4.0% ([paper §5.6](https://arxiv.org/abs/2612.36092v1)). Interruptions and plan feedback showed no clear increase. The authors could not determine where the requirements went. The data does not show that auto mode loses them or produces worse work.

## Give specification its own moment

The paper proposes separating the two decisions and lists checkpoint triggers to test, such as recording work in version control or choosing among several workable implementations ([paper §6.4](https://arxiv.org/abs/2612.36092v1)). None is proven. In Claude Code:

- To change a step before it runs, answer No and press `Tab` to type why (most prompts offer this, but WebFetch and browser prompts do not). Claude receives the comment and continues. A bare No in the main conversation stops the turn, and a comment on Yes reaches Claude after the action has run ([permissions](https://code.claude.com/docs/en/permissions#add-a-comment-when-you-answer-a-permission-prompt)).
- To keep a prompt in auto mode, add an [ask rule](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves) for the commands where you tend to have opinions.
- To get asked about design choices, say so in your prompt. Auto mode nudges Claude away from clarifying questions unless your prompt or a skill explicitly relies on them ([permission modes](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode)).
- Move a preference you keep typing into your instruction file.

## Why it works

The paper's authors give three reasons a permission request carried requirements: it "shows the concrete step before the step runs", it holds the agent so you have time to answer, and its answer can carry text ([paper §6.2](https://arxiv.org/abs/2612.36092v1)). The study did not test these features one at a time.

## When this backfires

- Nobody watches the run. A checkpoint in an unattended job has no one to answer it, and in `dontAsk` mode a call matched by an ask rule is denied ([permission modes](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)).
- The brief and instruction files already settle the choices. The pause then only costs time: the median inferred file-edit request in the study's default mode waited 10.4 seconds.
- Prompts arrive in bulk. Anthropic says that per-action prompting leads to approval fatigue, "where people stop paying close attention to what they're approving" ([auto mode engineering post](https://www.anthropic.com/engineering/claude-code-auto-mode)).
- You already steer by interrupting. In Anthropic's data, users with more experience auto-approve more and also interrupt more ([measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)). That compares account tenure, not auto mode on and off.

## Example

This [ask rule](https://code.claude.com/docs/en/permissions#manage-permissions) keeps a prompt on staging and committing, even in auto mode:

```json
{
  "permissions": {
    "ask": ["Bash(git add *)", "Bash(git commit *)"]
  }
}
```

In the study, staging and committing were 9% of the ordinary commands issued in the asking modes and 24% of the refused ones ([paper §5.2](https://arxiv.org/abs/2612.36092v1)). A rule matches the command text Claude writes, so a differently written command can slip past it ([permissions](https://code.claude.com/docs/en/permissions#bash-rule-limits)).

## Key Takeaways

- Before you widen an allow list or switch modes, name where you will now state your preferences.
- Keep an ask rule for the few commands you usually want to redirect.
- Judge a permission design by the requirements people add under it, as well as by misses and false alarms.

## Related

- [Six-Shape Approval Response Taxonomy](../patterns/agent-design/approval-response-taxonomy.md) — how an SDK host returns redirections and edits from a prompt
- [Classifier-Gated Auto-Permission](../patterns/agent-design/classifier-gated-auto-permission.md) — the design that takes over the authorization decision
- [Requirement-Keyed Checkpoints](../patterns/agent-design/requirement-keyed-checkpoints.md) — resume safely when a later requirement withdraws an earlier one
- [Late Requirement Arrival in Agent Sessions](../workflows/late-requirement-arrival.md) — what it costs when a requirement shows up after the first edit
- [Steering Running Agents](../patterns/agent-design/steering-running-agents.md) — the channels you open yourself during a run
