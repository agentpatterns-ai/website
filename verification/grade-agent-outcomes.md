---
title: "Grade Agent Outcomes, Not Execution Paths"
description: "Evaluate agents by the final state they produce, not the sequence of steps they took to get there. Path-based evals penalize valid alternative solutions."
term: "Outcome Grading"
tags:
  - agent-design
  - testing-verification
  - evals
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: established
---

# Grade Agent Outcomes, Not Execution Paths

> Grade agent outcomes — the final state produced — not the execution path taken, so valid alternative solutions are not penalized as failures.

Canonical web edition: https://agentpatterns.ai/verification/grade-agent-outcomes/ · CC BY 4.0

Learn it hands-on with [the Grade the Outcome lesson](https://learn.agentpatterns.ai/verification/grade-the-outcome/), a guided lesson with quizzes.

## The problem with path-based grading

[Path-based evals](eval-blind-spots.md) check that an agent called tool X before tool Y, or edited file A before file B. This approach penalizes agents that find valid alternative solutions — a refactored approach, a different API call order, a more efficient sequence the eval author did not anticipate.

Frontier models regularly discover solutions their authors did not expect. Checking for a specific path marks these as failures and produces misleading results, making agents appear worse than they are. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Outcome grading

Outcome grading asks: "Is the system in the correct state?" rather than "Did the agent follow the expected procedure?"

For coding agents, the most reliable outcome graders are deterministic tests — they are objective, fast, and path-agnostic. A passing test suite is a correct outcome regardless of whether the agent took two steps or twenty.

Examples of outcome-based checks:

- Unit tests pass after the agent's code changes
- The database schema matches the expected state
- The API response contains the expected fields
- The file was created with the correct content

## Handling subjective outcomes

Not all outcomes are deterministic. When correctness involves code quality, readability, or style, combine outcome checks with LLM rubric graders. Specify the criteria (for example, "follows team conventions," "avoids global state") and have a model evaluate the result against them — rather than prescribing the steps the agent must take to achieve it. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Common grading bugs

Over-specification causes false negatives. Common examples:

- Exact string matching on numeric output that can legitimately be formatted different ways
- Checking for a specific function name when any functionally equivalent name is correct
- Asserting a particular import order or comment placement
- Requiring one file to be modified when the agent correctly refactored across multiple files

These bugs embed the eval author's implementation assumptions into the definition of correct, which narrows the agent's effective solution space and distorts evaluation results. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Example

The contrast below shows a path-based grader that produces false negatives versus an outcome-based grader that accepts any correct solution. Both evaluate an agent tasked with writing a function that returns unique sorted values from a list.

Path-based grader (fragile — fails valid solutions):

```python
def grade_path_based(agent_trace: list[dict]) -> bool:
    """Fails if the agent didn't call the tools in the expected order."""
    tool_calls = [step["tool"] for step in agent_trace if "tool" in step]
    # Assumes the agent must: read file → write function → run tests
    expected_sequence = ["read_file", "write_file", "bash"]
    return tool_calls == expected_sequence
```

This grader rejects an agent that reads multiple files first, or that runs the tests before finalizing the file, even if the final result is correct.

Outcome-based grader (accepts any correct implementation):

```python
import subprocess, textwrap

def grade_outcome(repo_path: str) -> dict:
    """Run the test suite; pass if all tests pass regardless of how the agent got there."""
    result = subprocess.run(
        ["python", "-m", "pytest", "tests/test_unique_sorted.py", "-q"],
        cwd=repo_path,
        capture_output=True,
        text=True,
    )
    passed = result.returncode == 0
    return {"passed": passed, "output": result.stdout + result.stderr}

# For subjective quality, add an LLM rubric grader alongside the test result:
def grade_code_quality(file_contents: str) -> dict:
    import anthropic
    client = anthropic.Anthropic()
    response = client.messages.create(
        model="claude-opus-4-5",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": (
                f"Rate this Python function on a scale of 1-5 for readability "
                f"and adherence to PEP 8. Respond with JSON: {{\"score\": <int>, \"reason\": \"<str>\"}}.\n\n"
                f"```python\n{file_contents}\n```"
            ),
        }],
    )
    return "".join(b.text for b in response.content if b.type == "text")
```

`grade_outcome` passes as long as the test suite is green — the agent may have taken two tool calls or twenty. The optional `grade_code_quality` function uses an LLM rubric to handle the subjective dimension without prescribing implementation steps.

## Why it works

Path-based grading structurally narrows the solution space because the same correct final state is reachable via many valid execution sequences. When an eval author encodes one anticipated path, every other valid path becomes a false negative. The number of valid paths grows combinatorially with task complexity — so path-based graders become [more misleading as agents and tasks grow more capable](behavioral-testing-agents.md). Outcome grading sidesteps this by anchoring correctness to the state the task requires, not the implementation choices the grader anticipated. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## When this backfires

Outcome-only grading breaks down in three categories:

- Side-effecting tasks: An agent that makes irreversible API calls, sends emails, or modifies production data on the way to a correct final state passes an outcome grader despite causing unintended damage. For tasks with destructive side effects, intermediate-step constraints or [pre-flight checks](incremental-verification.md) are necessary. Even a grader that checks end state can pass an unrequested extra write: all 42 confirmed false positives in one mutation audit of two benchmark verifiers were unrequested changes ([Abrich, 2026](https://arxiv.org/abs/2610.09142v3), [details](side-effect-aware-agent-evaluation.md#audit-the-verifier-you-already-have)).
- Compliance-critical paths: Some domains (finance, healthcare, security) require specific procedural steps regardless of the outcome. An agent that achieves the correct result while skipping a required audit step or approval gate is non-compliant even if the final state is correct.
- Trace-as-deliverable tasks: When the execution trace itself is the output — step-by-step reasoning chains, audit logs, explainability reports — [path quality](trajectory-decomposition-diagnosis.md) is the correctness criterion and outcome grading cannot evaluate it.

In these cases, combine outcome checks with targeted trajectory constraints scoped to the specific steps that matter, rather than prescribing the full path.

Industry practice as of 2025–2026 increasingly adopts hybrid evaluation that uses outcome metrics to determine correctness while retaining trajectory data for debugging and process improvement — not as a correctness gate, but as diagnostic signal. [Source: [Evaluating AI Agents in Practice – InfoQ](https://www.infoq.com/articles/evaluating-ai-agents-lessons-learned/)]

## FAQ

**Should I stop collecting trajectory data altogether?**

No. Industry practice through 2025–2026 keeps trajectory data while using outcome metrics to decide correctness — the trace serves debugging and process improvement rather than acting as the pass/fail gate [Source: [Evaluating AI Agents in Practice – InfoQ](https://www.infoq.com/articles/evaluating-ai-agents-lessons-learned/)]. Recording how the agent got there costs nothing; grading on it is what produces false negatives.

**Why do path-based graders get worse as agents improve?**

The same correct final state is reachable by many valid execution sequences, and the number of valid paths grows combinatorially with task complexity. An eval that encodes one anticipated path turns every other valid route into a false negative, so the mismatch widens exactly as tasks and models get more capable [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)].

**How do I grade a task that must follow a required procedure?**

Add targeted trajectory constraints scoped to the steps that matter — the audit entry, the approval gate, the pre-flight check — and leave the rest of the path free. Compliance domains and side-effecting tasks need this because an agent can reach a correct final state while skipping a mandated step or making irreversible calls on the way.

## Key Takeaways

- Grade the final environment state or test results, not the sequence of tool calls
- Deterministic unit tests are the most reliable outcome graders for coding agents
- Combine outcome checks with LLM rubric graders for subjective quality criteria
- Exact-match verifiers for format-sensitive fields are a common source of false negatives
- Path-based grading discourages valid alternative solutions and produces misleading metrics
- Outcome-only grading is insufficient for side-effecting tasks, compliance requirements, and trace-as-deliverable use cases

## Related

- [Eval-Driven Development: Write Evals Before Building Agent Features](../workflows/eval-driven-development.md)
- [Incremental Verification](incremental-verification.md)
- [Anti-Reward Hacking](anti-reward-hacking.md)
- [Behavioral Testing for Agents](behavioral-testing-agents.md)
- [Trajectory-Opaque Evaluation Gap](eval-blind-spots.md)
- [Trajectory Decomposition: Diagnose Where Coding Agents Fail](trajectory-decomposition-diagnosis.md)
- [Use pass@k and pass^k to Separate Agent Capability from Consistency](pass-at-k-metrics.md)
- [Stateful Agent Evals via State Snapshots and Transition Assertions](stateful-agent-state-and-transition-evals.md)
- [Action-Graded Severity for Agent Red-Team Outcomes](action-graded-severity-red-team-outcomes.md) — Extends outcome grading to harm severity, scoring red-team trajectories on an L0 to L6 scale
- [Score the Completion Path Beside Goal Success](completion-path-compliance.md) — How to check one approval gate without fixing the whole tool sequence
- [Behavior Specs: Grading the Trajectory, Not the Result](behavior-specs.md) — When the outcome is expensive or ambiguous to verify, declared behaviors give the process supervision an end-state check cannot
- [Profile Your Agent Test Suite Against Measured Practice](agent-test-suite-profiling.md) — Measures where a suite's effort actually sits before deciding whether to add anything, and names path assertions as the wrong way to close a coverage gap
- [Belief Checks for Agent Harness Changes](harness-change-belief-check.md) — The case outcome grading cannot see: the same task and model under two harnesses, where terminal success shows nothing and the agent's reading of the task state moves
- [Probing an Agent's Completion Claim in a Disposable Fork](completion-claim-probe.md) — What it takes to grade that final state during a run with no ground-truth verifier: a critic with execute access to a throwaway copy of it
