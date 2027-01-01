---
title: "Grill Me: Developer-Initiated Plan Interrogation"
term: "Grill Me"
description: "Invert the usual developer-instructs-AI flow: explicitly prompt the agent to challenge your plan, surfacing gaps and hidden assumptions before any code is written."
tags:
  - agent-design
  - instructions
  - tool-agnostic
aliases:
  - grill me technique
  - plan interrogation technique
last_reviewed: 2026-08-03
maturity: adopted
---

# Grill Me: Developer-Initiated Plan Interrogation

> Direct the agent to challenge your plan rather than execute it — surfacing hidden assumptions and decision gaps before implementation begins.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/grill-me-technique/ · CC BY 4.0

## The inversion

The default agent workflow runs one way: developer specifies, agent executes. Grill Me reverses the direction for one focused session. You describe your plan, and the agent interrogates it. It asks probing questions until every branch of the decision tree is resolved.

You start the inversion, and it is exhaustive. Unlike the agent-initiated [Agent Pushback Protocol](agent-pushback-protocol.md), it fires on demand rather than when the agent detects a specific concern. You task the agent to be difficult — not helpful in the "implement this" sense but helpful in the "expose what I haven't thought through" sense. This runs before any code is written.

## How it works

Matt Pocock's [grill-me skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) implements this as three directives to the agent:

1. Interview the developer relentlessly about every aspect of the plan
2. Walk every branch of the decision tree, resolving dependencies one at a time — ask one question at a time, providing a recommended answer for each
3. If a question can be answered by exploring the codebase, explore the codebase instead of asking

The one-question-at-a-time constraint matters: it prevents the session from collapsing into a questionnaire the developer answers superficially. The recommended-answer per question prevents interrogation fatigue — the agent proposes, the developer confirms or corrects, and the session stays productive.

The codebase-first heuristic cuts noise: the agent resolves questions whose answers already exist in code, without developer input, so the session stays focused on genuine unknowns.

For the skill's own reference page, see [AI Hero, /grill-me](https://www.aihero.dev/skills-grill-me).

The "walk every branch of the decision tree" framing predates the skill. Frederick Brooks catalogs this approach as a central design discipline in [The Design of Design (ACM Digital Library)](https://dl.acm.org/doi/10.5555/1738960), where making the design tree explicit is what separates rigorous design from premature commitment.

## When to trigger it

Grill Me earns its overhead when:

- The feature involves decisions that could go multiple ways and the wrong choice is expensive to reverse
- The spec exists but feels underspecified — you sense there are branches you haven't walked
- You're about to hand a plan to an agent for unattended execution and want confidence before it runs
- A design review is appropriate but no human reviewer is available

Skip it for single-step tasks, reversible experiments, and changes where the decision space is already fully constrained by external requirements.

## Distinction from related patterns

Three patterns involve agents and plan gaps; they differ in who triggers them and when:

| Pattern | Who triggers | When | Goal |
|---------|-------------|------|------|
| Grill Me | Developer | Before implementation, explicitly | Exhaust all decision branches |
| [Agent Pushback Protocol](agent-pushback-protocol.md) | Agent | During execution, when detecting a concern | Surface a specific implementation or requirements concern |
| [Interactive Clarification](interactive-clarification-underspecified-tasks.md) | Agent | When underspecification is detected | Resolve the minimal information gap needed to proceed |

Grill Me is exhaustive by design. The pushback protocol and interactive clarification are targeted — they fire on detection of a specific problem. Grill Me fires unconditionally and walks everything.

## In a workflow pipeline

Grill Me functions as the first gate in a pre-implementation pipeline. Pocock's five-skill library uses it as the entry point: grill-me produces shared understanding, which feeds a PRD session, which decomposes into implementation tasks ([daily-use skill library](../../workflows/daily-use-skill-library.md)):

```mermaid
graph LR
    A[Grill Me<br>Surface all branches] --> B[Write a PRD<br>Document decisions]
    B --> C[PRD to Issues<br>Decompose to tasks]
    C --> D[Implement]
```

The session output — the resolved decision tree — becomes the input for a PRD or specification step, making the interrogation findings durable across the stateless boundary of a new agent session.

## When this backfires

The technique adds cost without value in three conditions.

Constrained problems with one valid solution. When external requirements (an API contract, a regulatory rule, an existing interface) fully determine the answer, interrogation produces confirmation rather than discovery.

Fast-iteration loops on reversible work. If the cost of a wrong assumption is one failing test rather than a shipped feature, implementation reveals gaps faster than interrogation.

No downstream artifact. If you do not capture the session findings in a durable artifact such as a [spec-driven](../../workflows/spec-driven-development.md) plan, agent statelessness erases them. The next session starts cold. Run Grill Me only when the output feeds a durable artifact.

AI Hero catalogs further anti-patterns specific to `/grill-me` and `/grill-with-docs` — common ways plan stress-testing goes wrong before agentic implementation begins ([AI Hero, 9 things people get wrong with /grill-me and /grill-with-docs](https://www.aihero.dev/things-people-get-wrong-with-grill-me-and-grill-with-docs)).

## Example

The complete grill-me skill from [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) is a minimal instruction set — the [daily-use skill library](../../workflows/daily-use-skill-library.md) characterizes it as "three sentences" — that changes agent behavior at this decision point:

```
Interview me relentlessly about every aspect of this plan until we reach a
shared understanding. Walk down each branch of the design tree, resolving
dependencies between decisions one-by-one. For each question, provide your
recommended answer. Ask the questions one at a time. If a question can be
answered by exploring the codebase, explore the codebase instead.
```

Invoke it by including this text in your system prompt or as a slash command skill, then describe your plan. The agent shifts from executor to interrogator for the duration of the session.

## Key Takeaways

- Grill Me inverts the developer-instructs-AI flow: the agent challenges the plan, not executes it
- Three constraints drive the technique: one question at a time, recommended answer per question, codebase-first resolution
- Trigger it before non-trivial features where wrong assumptions are expensive; skip it for reversible single-step tasks
- The technique is exhaustive by design — it differs from pushback protocol (agent-initiated, targeted) and interactive clarification (agent-initiated, gap-specific)
- Capture session output in a durable artifact — without a PRD or written spec, agent statelessness discards the findings

## Related

- [Agent Pushback Protocol](agent-pushback-protocol.md)
- [Interactive Clarification for Underspecified Tasks](interactive-clarification-underspecified-tasks.md)
- [Critic Agent Pattern](critic-agent-plan-review.md)
- [Clarifying Question Menu Design](clarifying-question-menu-design.md) — how a recommended option relates to clicks in multiple-choice menus
- [Daily-Use Skill Library](../../workflows/daily-use-skill-library.md)
- [Spec-Driven Development](../../workflows/spec-driven-development.md)
- [Discrete Phase Separation](discrete-phase-separation.md)
- [Living-Docs-Grounded Agent Design Conversations](../../instructions/living-docs-grounded-design-conversations.md) — grounding the same design interrogation in current domain docs so the Q&A anchors in shared vocabulary
- [Generated Questionnaires: Eliciting Someone Else's Context](../../context-engineering/generated-questionnaires.md) — the sibling skill for questions a grilling session cannot close because the answers are in someone else's head
