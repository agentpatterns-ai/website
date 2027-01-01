---
title: "Prompt Chaining: Sequential LLM Calls for Agent Workflows"
term: "Prompt Chaining"
description: "A prompt chain breaks a task into sequential LLM calls, each processing the previous call's output, with a gate check between stages."
aliases:
  - sequential prompting
  - prompt pipeline
  - chained prompts
tags:
  - agent-design
  - workflows
  - tool-agnostic
  - context-engineering
last_reviewed: 2026-06-13
maturity: established
---

# Prompt Chaining: Sequential LLM Calls for Agent Workflows

> A prompt chain breaks a task into sequential LLM calls, each processing the last step's output, with a gate check between stages.

Canonical web edition: https://agentpatterns.ai/context-engineering/prompt-chaining/ · CC BY 4.0

Related lesson: [Assembling the Prompt](https://learn.agentpatterns.ai/context-engineering/assembling-the-prompt/) covers this concept in a hands-on lesson with quizzes.

## Structure

A prompt chain is a directed sequence of LLM calls. Each call has:

- A single, well-defined responsibility
- The output of the previous call as its primary input
- Optionally, a programmatic gate that checks the output before passing it forward

```mermaid
graph LR
    A[Input] --> B[LLM Call 1<br/>Plan]
    B --> C{Gate 1}
    C -->|Pass| D[LLM Call 2<br/>Implement]
    D --> E{Gate 2}
    E -->|Pass| F[LLM Call 3<br/>Validate]
    F --> G[Output]
    C -->|Fail| H[Error / Retry]
    E -->|Fail| H
```

Per [Anthropic's effective agents post](https://www.anthropic.com/engineering/building-effective-agents), prompt chaining is the foundational sequential pattern — appropriate when a task has discrete phases that benefit from focused attention and intermediate verification. The [Anthropic cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) describes it as decomposing a task into sequential subtasks where each step builds on previous results.

## When to use

Chaining is the right choice when:

- The task has multiple distinct reasoning phases (plan → implement → validate)
- Earlier phases produce output that can be checked programmatically before proceeding
- Errors in early steps, if uncaught, would compound into later steps
- The intermediate outputs are valuable to inspect, log, or route conditionally

Do not chain when steps have no interdependency — parallel execution is more efficient and chaining adds unnecessary latency.

## Gate checks

The defining feature of a well-designed chain is the gate between steps. A gate is a programmatic check on the intermediate output:

- Does the plan include all required components? (The `gate_check` in the example below verifies named sections programmatically.)
- Does the implementation compile / pass syntax checks?
- Do the tests pass?

Gates intercept errors at the point they occur rather than at final output. A failed gate can trigger a retry of that step, escalate to human review, or terminate the chain with a structured error — all without polluting the next step with bad input.

## Single responsibility per step

Each call in the chain should do one thing. A call that plans and implements simultaneously defeats the purpose of the chain: errors in either phase contaminate the other, and the gate between planning and implementation cannot fire.

If a call is producing output that requires significantly different evaluation criteria in two parts, split it into two calls.

## Latency trade-off

Chaining adds latency proportional to the number of steps. This is the primary cost: sequential execution cannot be [parallelized](../patterns/multi-agent/fan-out-synthesis.md). The trade-off is worthwhile when:

- Accuracy matters more than speed
- Intermediate outputs need inspection or logging
- The task cannot be reliably completed in a single prompt

For tasks where speed dominates and single-prompt performance is acceptable, chaining introduces cost without benefit.

A second cost is compounding failure. Each call is a new, stochastic point of failure, so the probability that a long chain completes cleanly falls with every step — a well-documented [cascading-failure](https://dev.to/experilearning/avoiding-cascading-failure-in-llm-prompt-chains-9bf) risk in chained LLM systems ([Practical Considerations for Agentic LLM Systems](https://arxiv.org/abs/2412.04093)). Gates mitigate this only for failures a program can check; a plausible-but-wrong output that passes its gate still propagates downstream. Keep chains as short as the task allows, and reserve chaining for steps whose outputs are programmatically verifiable.

## Relationship to other patterns

Prompt chaining is the simplest multi-step agent architecture. More involved patterns build on it:

- Orchestrator-worker — the orchestrator uses a chain to decompose the task, then spawns parallel workers
- Evaluator-optimizer — a two-node chain where the second call evaluates and feeds back to the first
- Fan-out synthesis — multiple chains run in parallel, converging to a synthesis step

Understanding chaining is a prerequisite for these patterns because they all rely on the same gate-check mechanics.

## Key Takeaways

- A call combining two jobs skips the gate between them — split it so each phase gets checked separately
- Skipping a gate does not remove the error, it just moves the failure downstream to where it is harder to trace back to its source
- Chaining trades latency for accuracy and traceability; use it when accuracy is the priority
- Two independent steps add latency with no accuracy payoff — run them in parallel instead
- Learn gate-check discipline on a plain chain before reaching for orchestrator-worker or evaluator-optimizer — the same mechanics carry over

## Example

A three-step chain that drafts, reviews, and finalizes a technical specification:

```python
import anthropic

client = anthropic.Anthropic()

def text_of(message) -> str:
    return "".join(b.text for b in message.content if b.type == "text")

def gate_check(output: str, required_sections: list[str]) -> bool:
    return all(section.lower() in output.lower() for section in required_sections)

def run_spec_chain(feature_request: str) -> str:
    draft = text_of(client.messages.create(
        model="claude-opus-4-8",
        max_tokens=1024,
        messages=[{"role": "user", "content": f"Write a technical specification for: {feature_request}"}]
    ))

    if not gate_check(draft, ["overview", "requirements", "api design", "error handling"]):
        raise ValueError("Draft missing required sections — aborting chain")

    review = text_of(client.messages.create(
        model="claude-opus-4-8",
        max_tokens=512,
        messages=[{"role": "user", "content": f"""Review this specification for gaps and risks:

{draft}

Return JSON: {{"issues": [...], "approved": true/false}}"""}]
    ))

    import json
    review_result = json.loads(review)
    if not review_result.get("approved"):
        raise ValueError(f"Review failed — issues: {review_result['issues']}")

    final = text_of(client.messages.create(
        model="claude-opus-4-8",
        max_tokens=1024,
        messages=[{"role": "user", "content": f"""Finalise this specification addressing: {review_result['issues']}

Draft:
{draft}"""}]
    ))

    return final
```

Each step has a single responsibility. Gate 1 prevents incomplete drafts from reaching the reviewer. Gate 2 prevents unapproved drafts from reaching the finalizer.

## Related

- [Compositional Skill Routing for Large Skill Libraries](compositional-skill-routing.md)
- [Evaluator-Optimizer Pattern](../patterns/agent-design/evaluator-optimizer.md)
- [Fan-Out Synthesis Pattern](../patterns/multi-agent/fan-out-synthesis.md)
- [Sub-Agents for Fan-Out Research and Context Isolation](../patterns/multi-agent/sub-agents-fan-out.md)
- [Orchestrator-Worker Pattern](../patterns/multi-agent/orchestrator-worker.md)
- [Separation of Knowledge and Execution](../patterns/agent-design/separation-of-knowledge-and-execution.md)
- [Phase-Specific Context Assembly](phase-specific-context-assembly.md)
- [Prompt Layering](prompt-layering.md)
