---
title: "Clarifying Question Menu Design"
term: "Clarifying Question Menu Design"
description: "First and recommended options go with more clicks when agents ask multiple-choice questions. Design the menu for learning or for a go-ahead, and read typed answers."
tags:
  - agent-design
  - human-factors
  - tool-agnostic
  - arxiv
aliases:
  - clarifying question menu
  - recommended option in agent questions
last_reviewed: 2027-01-01
maturity: emerging
---

# Clarifying Question Menu Design

> A clarifying question menu is a proposal. First and recommended options go with more clicks, so design it for the answer you need.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/clarifying-question-menu-design/ · CC BY 4.0

This applies to single-choice questions. The evidence is observational, from two public logs: open-source developers using coding agents (mostly Claude Code) and general users of a public agent platform ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

## What people do with the options

An answer confirms when it takes the first option, by click or in words. It redirects when it takes another option or gives an answer of the person's own. Otherwise it leaves the question open. Taking the first option agrees with the agent's proposal and adds no idea it lacked ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

| Population | Confirms | Redirects | Leaves open |
|---|---|---|---|
| Developers | 59% | 31% | 10% |
| General users | 33% | 46% | 21% |

## First place and the recommended mark

Developers click a first option marked as recommended in 68% of questions, and an unmarked first option in 50%. Within calls that mark only some of their questions, the gap is still 13 points. General users rarely see a mark. When they do, they click the marked first option in 52% of questions, against 31% for unmarked ones ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

These figures compare marked and unmarked questions as agents wrote them, without randomizing marks or order ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

Content explains part of the pull. Three language models judged shuffled, unmarked options on 1,197 clicked test questions. Adjusting for their judgments lowers the odds factor for first place from 2.2 to 1.4. The factor for the mark falls from 4.8 to 3.7 ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

## Design the menu for what you need back

The paper's advice depends on why the agent asks ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)):

| Purpose | Menu choice |
|---|---|
| Learn what the person wants | Test leaving the mark out, and keep the text field easy to reach |
| Get a go-ahead | A marked option gets it more often |

In the question's own text field, developers amended a listed option in 36% of texts and gave a new answer in 19%. For general users the shares are 34% and 35% ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

A message followed 1,850 of the 2,759 questions general users closed or left blank. Messages after closing most often asked something back among developers (41%) and turned to something else among general users (50%) ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

Question type matters for developers. In a random sample of 1,500 of their questions, they confirm 70% of go-ahead questions and 42% of fact questions ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

## Simulated users stay on the menu

In the paper's tests, a large language model (LLM) playing the user clicked more than people did. On the sampled developer and general-user questions, people clicked an option in 83% and 66%. Three Claude models as the user clicked one in at least 98% and 96%. Told how often people leave the menu, they still left it in at most 3%. GPT-6.3, on 200 calls, also clicked more than people did. The paper advises reporting two baselines that need no model: "always take the first option" for single clicks, and fixed answer rates for shares ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

## Why it works

The paper notes, "An agent's first option is a default, a recommendation and the top of a list at once." It cites earlier work showing that people tend to stay with a default, in part because they read it as the recommended course ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

Content counts too. The paper says randomizing marks and order in a live system would separate their effects on people from the reasons agents use them ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

## When this backfires

- Permission and irreversible steps: the paper says such questions have a purpose of their own, and an agent should keep them out of a budget for skipping interruptions ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)). For what a permission prompt leaves to the person, see [action-class permission gates](action-class-permission-gates.md).
- Unattended runs: nobody answers. The Claude Agent SDK also does not currently offer its question tool in subagents started through the Agent tool ([Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/user-input)).
- Asking has its own cost. In a controlled study of everyday decisions (N=180), participants who got clarifying questions accepted more responses unchanged, wrong ones included ([Zheng et al., arXiv:2611.01087v1](https://arxiv.org/abs/2611.01087v1)).
- Other products will have other rates, and questions asked in running text need a different measure of agreement ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)).

## Example

A coding agent asked a developer this question, shown in shortened form ([arXiv:2612.49042v1](https://arxiv.org/abs/2612.49042v1)):

```text
When a duplicate question is detected and no strategic
suggestions are available, what should happen?
  1. Substitute from agenda (Recommended)
  2. Skip the turn

Developer typed: "Can't we rephrase given the recommendation from (1)?"
```

The typed answer was not on the menu. Three simulated users, shown the same conversation, all took option 1.

Shipped tool text can build the default in. The [Codex `request_user_input` specification](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/tools/handlers/request_user_input_spec.rs#L71) tells the model:

```text
Provide 2-3 mutually exclusive choices. Put the recommended option first and suffix its label with "(Recommended)". Do not include an "Other" option in this list; the client will add a free-form "Other" option automatically.
```

If you host `AskUserQuestion` through the Claude Agent SDK, you add free text yourself. The documentation says to display an `Other` choice after Claude's options "that accepts text input" ([Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/user-input)).

## Key Takeaways

- Count a first-option click as agreement with the agent's proposal. It brings in no idea the agent did not already have.
- Decide on the recommended mark per question, from its purpose.
- Log typed answers and post-close messages. They show where your menus miss.
- Keep permission questions and irreversible steps out of any budget for skipping interruptions.
- Do not validate asking behavior on simulated clicks alone.

## Related

- [Interactive Clarification for Underspecified Tasks](interactive-clarification-underspecified-tasks.md) — when to ask, after exploring the codebase
- [Prompted Uncertainty Decomposition for Clarification Routing](prompted-uncertainty-decomposition-clarification.md) — whether the request or the agent's own plan is uncertain
- [Grill Me](grill-me-technique.md) — a recommended answer with each question, by design
- [Owner-Decides Architecture Gate](owner-decides-architecture-gate.md) — options without a recommendation at design choices
- [Decision Question Ledger](decision-question-ledger.md) — open choices filed with a default
