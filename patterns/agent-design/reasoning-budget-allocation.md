---
title: "Reasoning Budget Allocation: The Reasoning Sandwich"
term: "Reasoning Budget Allocation"
description: "Allocate maximum reasoning compute to planning and verification phases, reduced compute to execution — rather than a fixed level throughout all steps."
aliases:
  - reasoning sandwich
tags:
  - agent-design
  - cost-performance
  - source:opendev-paper
  - tool-agnostic
  - reliability
last_reviewed: 2026-06-12
maturity: established
---

# Reasoning Budget Allocation: The Reasoning Sandwich

> Allocate maximum reasoning compute to planning and verification phases, reduced compute to execution — rather than using a fixed level throughout.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/reasoning-budget-allocation/ · CC BY 4.0

Learn it hands-on: [Reasoning Budget — The Sandwich](https://learn.agentpatterns.ai/harness-engineering/reasoning-budget/) — guided lesson with quizzes.

## The pattern

Not all steps in an agent workflow need the same depth of reasoning. Planning and verification are high-stakes. Execution is largely mechanical.

[LangChain's deep agent experiments](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/) tested a "reasoning sandwich" — extra-high at planning, high at execution, extra-high at verification (xhigh-high-xhigh). It scored highest on Terminal Bench 2.0 (66.5%), beating both continuous maximum reasoning (53.9%, penalized by timeouts) and uniform high reasoning (63.6%).

```mermaid
graph LR
    A[Planning<br/>Extra-high compute] --> B[Execution<br/>High compute]
    B --> C[Verification<br/>Extra-high compute]
```

## Phase breakdown

Planning gets extra-high compute. Map the problem space: requirements, approach, and risks. Errors here propagate through every later step.

Execution gets high compute. Follow the plan: write code and run commands. Reduced compute handles mechanical steps while [lowering per-step cost](../../token-engineering/cost-aware-agent-design.md).

Verification gets extra-high compute. Check output against requirements and run tests. A missed failure produces false completion.

## Dual-mode operation

The OPENDEV paper builds the sandwich into the architecture through two modes ([Bui, 2026 §2.2.2](https://arxiv.org/abs/2603.05344)):

- [Plan mode](../../workflows/plan-first-loop.md): planning goes to a Planner subagent whose schema holds only read-only tools ([subagent schema-level tool filtering](../multi-agent/subagent-schema-level-tool-filtering.md)), which removes state-machine complexity
- Normal mode: full tool access for implementation

Mode switching triggers via an explicit command (`/plan`) or planning-intent heuristics. This maps to the sandwich: [plan mode](../../tools/claude/plan-mode.md) (extra-high compute) to normal-mode execution (high) to verification (extra-high).

An optional thinking phase adds a separate inference call using a dedicated Thinking model before action selection ([Bui, 2026 §2.2.6](https://arxiv.org/abs/2603.05344)). It amplifies any phase that needs deeper reasoning.

## Extended thinking budget triggers

Extended thinking allocates a dedicated reasoning budget before the model generates its response — distinct from the think tool, which reasons mid-stream between tool calls.

In Claude Code, [adding "ultrathink" to a skill's content turns on extended thinking](https://code.claude.com/docs/en/skills), which allocates maximum thinking tokens for that skill.

### Maximum thinking as a cost-performance tradeoff

A [community analysis](https://claudelog.com/mechanics/ultrathink) treats maximum thinking on a balanced model as an alternative to model-tier upgrades. Exhausting the thinking budget on a cheaper model costs less than switching tiers. Evaluate this tradeoff before you move to a higher-cost tier for reasoning-heavy tasks.

This stacks with other techniques:

- Extended thinking — maximum reasoning tokens via a trigger keyword
- [Plan mode](../../tools/claude/plan-mode.md) — structured planning before execution
- Iterative critique — systematic [self-review cycles](../../code-review/agent-self-review-loop.md) to catch edge cases

Each layer adds cost. Combine them when the task warrants the investment.

### Applying budget triggers

- Claude Code skills: include "ultrathink" in `SKILL.md` content to [turn on extended thinking](https://code.claude.com/docs/en/skills)
- Claude API: set the `thinking` budget parameter per call — high for planning and verification, standard for execution
- Any tool with model routing: route planning and verification to a capable model, execution to a cheaper one

For tools without per-call configuration, approximate through prompt structure: more reasoning guidance in planning prompts, less in execution.

## Why it works

Different phases make structurally different cognitive demands ([Bui, 2026 §2.2.5](https://arxiv.org/abs/2603.05344)). Planning explores the possibility space and accounts for requirements, edge cases, and risks; errors here propagate downstream. Execution follows a decided plan and is largely mechanical. Verification compares output against requirements precisely, where a missed failure produces false completion. Uniform maximum compute on execution wastes budget on mechanical steps. As the LangChain benchmark showed, it also causes timeouts that lower completion rates. Concentrating compute where ambiguity is highest balances cost against quality.

## When to apply

The sandwich pays off when:

- Tasks have discrete planning, execution, and verification phases
- Planning mistakes are costly to repair after implementation begins
- Verification failures would be falsely reported as success

Single-step tasks and independent parallel tool calls see no benefit from added reasoning overhead.

## When this backfires

The 3% gap between the sandwich (66.5%) and uniform high (63.6%) does not always justify harness complexity. The sandwich is worse than uniform compute when:

- Phases are not cleanly separable. Exploratory debugging and interleaved planning and execution force misclassified routing, so the sandwich degrades to noisy uniform compute with routing overhead.
- Mode switching adds more bugs than it prevents. Teams without the budget for reliable [planner, executor, and verifier routing](discrete-phase-separation.md) do better with a single tier at uniform high reasoning.
- Verification is cheap relative to planning. When tests or types check correctness, extra-high model-based verification duplicates what the test harness already does.
- Execution dominates the trajectory. Bulk refactors and migrations spend most tokens in execution; reducing compute there saves little, while planning and verification contribute a small share of cost.

## FAQ

**When is uniform high reasoning the better choice?**

When phases are not cleanly separable. Exploratory debugging that interleaves planning and execution forces misclassified routing, so the sandwich degrades to noisy uniform compute plus routing overhead. Teams without the budget for reliable [planner, executor, and verifier routing](discrete-phase-separation.md) also do better with a single tier, since mode switching can add more bugs than it prevents.

**Which workloads get little from the sandwich?**

Single-step tasks and independent parallel tool calls, where added reasoning overhead buys nothing. Bulk refactors and migrations are the other case: they spend most of their tokens in execution, so reducing compute there saves little while planning and verification contribute a small share of cost. Where tests or types already check correctness, extra-high model-based verification duplicates the test harness.

**What if my tool has no per-call reasoning setting?**

Approximate the sandwich through prompt structure: more reasoning guidance in planning prompts, less in execution ones. Model routing is the other lever available in almost any tool — send planning and verification to a capable model and execution to a cheaper one, which reproduces the compute gradient without a per-call thinking budget parameter.

## Key Takeaways

- Planning and verification warrant extra-high reasoning compute; execution warrants high.
- The sandwich achieved the highest completion rate (66.5%) in LangChain benchmarks, outperforming continuous maximum reasoning (53.9%, penalized by timeouts) and uniform high reasoning (63.6%).
- Extended thinking triggers (e.g., "ultrathink" in Claude Code skills) front-load reasoning before generation — distinct from mid-stream think tool reasoning.
- Maximum-thinking on a balanced model may cost less than a tier upgrade for reasoning-heavy tasks — evaluate before switching tiers.
- Stack extended thinking with [plan mode](../../tools/claude/plan-mode.md) and iterative critique for tasks that warrant the added cost.
- Dual-mode operation (plan/normal) enforces the sandwich architecturally by restricting tool access per phase.

## Example

A Claude API implementation routing by phase:

```python
def text_of(message) -> str:
    # With thinking enabled, content starts with a thinking block, so select by type
    return "".join(b.text for b in message.content if b.type == "text")

def run_sandwich(task: str) -> str:
    # Planning — extra-high thinking budget
    plan = client.messages.create(
        model="claude-opus-4-5",
        thinking={"type": "enabled", "budget_tokens": 10000},
        max_tokens=16000,
        messages=[{"role": "user", "content": f"Plan: {task}"}],
    )

    # Execution — standard thinking budget
    result = client.messages.create(
        model="claude-opus-4-5",
        thinking={"type": "enabled", "budget_tokens": 2000},
        max_tokens=4000,
        messages=[{"role": "user", "content": f"Execute plan:\n{text_of(plan)}\nTask: {task}"}],
    )

    # Verification — extra-high thinking budget
    verdict = client.messages.create(
        model="claude-opus-4-5",
        thinking={"type": "enabled", "budget_tokens": 10000},
        max_tokens=16000,
        messages=[{"role": "user", "content": f"Verify result meets requirements:\n{text_of(result)}"}],
    )
    return text_of(verdict)
```

In Claude Code skills, add `ultrathink` to the skill content for planning and verification skills, and omit it for execution skills.

## Related

- [Discrete Phase Separation](discrete-phase-separation.md)
- [Heuristic-Based Effort Scaling](heuristic-effort-scaling.md)
- [Cost-Aware Agent Design](../../token-engineering/cost-aware-agent-design.md)
- [Code-Health-Gated LLM Tier Routing](auto-model-selection.md) — pre-generation model tier selection via code health metrics
- [Know When Not to Add Structured Reasoning](../anti-patterns/reasoning-overuse.md)
- [Cognitive Reasoning vs Execution: A Two-Layer Agent](cognitive-reasoning-execution-separation.md)
- [Reasoning Effort Over Tool Scaffolding for First-Try Reliability](reasoning-effort-over-tool-scaffolding.md) — the prior decision: spend a fixed budget on reasoning effort before adding tools
- [Effort as a Verification Dial: What a Higher Level Buys](effort-as-verification-dial.md) — which tasks the extra compute helps, measured by work type rather than by phase
- [Think Tool](think-tool.md)
- [Harness Engineering](harness-engineering.md)
