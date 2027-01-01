---
title: "Behavioral Testing for Non-Deterministic AI Agents"
term: "Behavioral Testing"
description: "Test agent decision quality and end-state rather than exact execution paths. Define acceptable behavioral variance as a product decision."
tags:
  - agent-design
  - testing-verification
  - evals
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: established
---

# Behavioral Testing for Non-Deterministic AI Agents

> Agent outputs are non-deterministic. Test decision quality and end-state, not exact execution paths, and define acceptable behavioral variance as a product decision.

Canonical web edition: https://agentpatterns.ai/verification/behavioral-testing-agents/ · CC BY 4.0

Learn it hands-on with [Testing What It Decides](https://learn.agentpatterns.ai/verification/testing-what-it-decides/), a guided lesson with quizzes.

## Why traditional testing breaks down

Traditional tests assert exact outputs for given inputs. Agents produce different valid outputs for identical inputs — different tool call sequences, phrasings, and solution paths. Equality checks then yield false negatives on correct behavior and false positives on lucky runs.

Behavioral testing replaces "did the agent produce output X?" with "did the agent make good decisions and reach a valid end-state?" [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Why it works

Agents solve problems through search — selecting tools, observing results, updating plans. One task admits many valid paths because the solution space is under-constrained. End-state evaluation removes the path constraint: if the final state meets acceptance criteria, the agent succeeded regardless of route. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Separate deterministic from agentic components

Not every part of an agent system needs behavioral testing. A capability matrix isolates what to test and how:

| Component type | Testing method | Example |
|---|---|---|
| Deterministic | Traditional unit/integration tests | Tool input parsing, output formatting, API call construction |
| Agentic | Behavioral evaluation | Decision-making, tool selection, multi-step reasoning |

Mock tools to test agent reasoning without external dependencies. Tool output quality — concise, filtered, well-formatted — also needs evaluation: tool responses shape the context the agent reasons over downstream.

## Tiers by LLM call count: a vendor proposal

[Vercel's post](https://vercel.com/blog/agent-evals) (Fahmy and Selivanov, 16 November 2026) sorts tests for agent-facing software by the LLM calls they "typically need": deterministic tests (0), one-turn evals (1) and E2E evals (2+ across a whole task). It calls the count "a great proxy for the effort to build them, the time they take to run, and the cost of running them", and says the cheap tests "should make up the bulk of your test suite", after the practical test pyramid.

This is the vendor's proposal. It measures neither claim, its result tables are hypothetical (one says "numbers are illustrative"), and no independent measurement of call-count tiers was found. The count covers the agent's calls. The post does not say how to count a judge, so keep [grader cost](../training/eval-driven-development/grading-strategies.md) separate.

The selection rule is to "start with the problem you want to catch and pick the lowest tier that can catch it". For the post's Success stage, whether the agent completes the task correctly, that is the top tier, because each step "can look reasonable on its own, and the agent can still get the wrong outcome". A one-turn eval that pins the first command is a path check, so see [Grade Agent Outcomes](grade-agent-outcomes.md).

One observed result: Codex passed an impossible-request task almost every time, yet "9 out of 10 passes were the agent giving up without looking". No trial count is stated. A tighter E2E verifier fixed it.

To use the tiers, replay a failing transcript up to the bad step and test the single next call ([cut-point replay](cut-point-replay-agent-regression-tests.md)). If it reproduces, keep it as a one-turn eval and keep the E2E task for the outcome. For the metric, see [pass@k Metrics](pass-at-k-metrics.md).

## Three grading methods

Use the lightest method that covers each case:

| Method | Best for | Trade-off |
|---|---|---|
| Code-based | Exact match, regex, test suite pass/fail | Fastest and most reliable, but limited to verifiable outputs |
| LLM-as-judge | Open-ended outputs, style, completeness | Scalable and consistent with human judgment, but requires calibration |
| Human grading | Ambiguous edge cases, novel failure modes | Most flexible, but slowest — avoid when possible |

### LLM-as-judge

For free-form outputs, a calibrated LLM judge with a structured rubric approximates human judgment. Define scoring dimensions explicitly:

```python
RUBRIC = """Score the agent's response on each dimension (0.0-1.0):
- factual_accuracy: Are claims correct and supported?
- completeness: Does it address the full query?
- tool_efficiency: Were tools used appropriately (no redundant calls)?

Respond with JSON: {"scores": {...}, "pass": true/false, "explanation": "..."}"""
```

Track precision and recall of LLM graders against human assessments, and avoid class-imbalanced eval sets that distort headline accuracy. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

## Three-part eval foundation

Every agent eval system needs three components working in a feedback loop:

```mermaid
graph LR
    A[Agent under test] -->|runs against| B[Representative dataset]
    B -->|outputs graded by| C[Scorer library]
    C -->|regressions fed back to| A
```

Representative dataset: Start with ~20 queries. Small samples catch dramatic effect sizes (for example, 30% to 80% from a prompt change) without a large dataset upfront. [Source: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)]

Scorer library: Reusable grading functions — code checkers, LLM rubric evaluators, composite scorers — each returning a structured result.

Feedback loop: Every model, prompt, or tool change runs through the same dataset and scorers, catching regressions before deployment.

## Define acceptable variance

Pass rate thresholds are not fixed at 100% — they depend on the failures you tolerate. This is a product decision.

- File editing agent: 95% acceptable (formatting differences tolerable)
- Security scanning agent: 99.5% minimum (missed vulnerabilities are not tolerable)
- Research summarization agent: 85% acceptable (phrasing variance expected)

When pass rates drop below threshold, the eval suite blocks deployment. Revisit thresholds as capabilities evolve.

## Evaluate end-state, not process

For agents that modify persistent state across turns, evaluate final outcomes. A longer path that reaches the correct state beats a shorter path that does not. See [Grade Agent Outcomes, Not Execution Paths](grade-agent-outcomes.md) for implementation.

Cognition operationalizes this in Devin's test mode: rather than asserting on the execution path, the agent spins up the app in its own VM, clicks through it, and confirms the change works "the same way an engineer would," each run scaling out in parallel on its own dev server. [Source: [Cognition: Verifying Agentic Development at Scale](https://cognition.ai/blog/testing-development)]

## Example

A minimal behavioral eval that combines code-based and LLM-based grading for a coding agent:

```python
import subprocess, json, anthropic

client = anthropic.Anthropic()

def grade_deterministic(repo_path: str, test_file: str) -> dict:
    """Code-based grading: does the test suite pass?"""
    result = subprocess.run(
        ["python", "-m", "pytest", test_file, "-q"],
        cwd=repo_path, capture_output=True, text=True,
    )
    return {"method": "code", "passed": result.returncode == 0}

def grade_behavioral(question: str, output: str, rubric: str) -> dict:
    """LLM-as-judge grading: does the output meet behavioral criteria?"""
    response = client.messages.create(
        model="claude-opus-4-5",
        max_tokens=256,
        messages=[{"role": "user", "content": (
            f"Evaluate this agent output.\n\n"
            f"Task: {question}\nOutput: {output}\nRubric: {rubric}\n\n"
            f"Respond with JSON: {{\"score\": 0.0-1.0, \"pass\": true/false, "
            f"\"explanation\": \"...\"}}"
        )}],
    )
    return {"method": "llm", **json.loads("".join(b.text for b in response.content if b.type == "text"))}

# Combine both methods for a complete behavioral eval
deterministic = grade_deterministic("./repo", "tests/test_feature.py")
behavioral = grade_behavioral(
    question="Refactor the user service to use dependency injection",
    output=open("./repo/services/user.py").read(),
    rubric="Uses constructor injection, no global state, testable in isolation",
)
overall_pass = deterministic["passed"] and behavioral.get("pass", False)
print(f"Deterministic: {deterministic['passed']} | Behavioral: {behavioral}")
```

## Multi-agent considerations

Small prompt changes in one agent unpredictably alter subagent behavior. [Source: [Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system)] Monitor interaction patterns and establish golden trajectory baselines to catch regressions across decision points.

## When this backfires

Behavioral testing pays off only when outputs are genuinely non-deterministic:

- Constrained function-calling agents: [Structured JSON with a fixed schema](structured-output-constraints.md) needs equality checks. LLM grading adds cost without signal.
- High-volume regression suites: LLM-as-judge at thousands of cases per CI run is slow and expensive. Reserve it for the agentic layer; code-check structured outputs at scale. Grader cost at scale is itself a domain-grounded decision — LangChain describes co-designing efficient verifiers with Harvey for legal agents, trading verifier cost against domain economics. [Source: [Designing Efficient Verifiers for Legal Agents](https://www.langchain.com/blog/designing-efficient-verifiers-for-legal-agents)]
- Uncalibrated thresholds: Thresholds set without real failure data either block valid outputs or pass defective ones.
- Uncalibrated LLM judge: An LLM grader not calibrated against human experts introduces systematic bias that invalidates the eval pipeline.

## FAQ

**How many test cases do I need to start?**

About 20 representative queries. Small samples catch dramatic effect sizes — a prompt change moving pass rate from 30% to 80%, for example — without building a large dataset upfront. The dataset is one of three parts: it feeds the agent under test, a scorer library grades the outputs, and regressions flow back into the agent as a feedback loop.

**Does every part of an agent system need behavioral evaluation?**

No. A capability matrix splits the system: deterministic components — tool input parsing, output formatting, API call construction — take traditional unit and integration tests, while decision-making, tool selection, and multi-step reasoning need behavioral evaluation. Tool output quality deserves evaluation too, since concise, filtered, well-formatted responses shape the context the agent reasons over downstream.

**When does LLM-as-judge grading cost more than it returns?**

On constrained function-calling agents, where structured JSON against a fixed schema needs plain equality checks and LLM grading adds cost without signal. Also on high-volume regression suites: thousands of LLM-graded cases per CI run is slow and expensive, so reserve judging for the agentic layer and code-check structured outputs at scale. An uncalibrated judge adds systematic bias on top.

## Key Takeaways

- Separate deterministic from agentic components using a capability matrix
- Use code-based grading first, LLM-as-judge for open-ended outputs, human grading as a last resort
- Start with ~20 representative queries — small samples catch large effect sizes
- Define pass rate thresholds as a product decision, not an engineering target
- Evaluate end-state and decision quality, not execution paths
- Vercel's call-count tiers are an unmeasured vendor heuristic. For whether the task is done right, they point to E2E evals.
- In multi-agent systems, monitor cross-agent interaction patterns

## Related

- [Grade Agent Outcomes, Not Execution Paths](grade-agent-outcomes.md)
- [Golden Query Pairs as Continuous Regression Tests](golden-query-pairs-regression.md)
- [Eval-Driven Development](../workflows/eval-driven-development.md)
- [LLM-as-Judge Evaluation](../workflows/llm-as-judge-evaluation.md)
- [pass@k Metrics](pass-at-k-metrics.md)
- [CoT Robustness in Code Generation](cot-robustness-code-generation.md) — A/B measurement of chain-of-thought as a concrete behavioral-test application
- [Anti-Reward-Hacking: Rubrics That Resist Gaming](anti-reward-hacking.md)
- [Incident-to-Eval Synthesis: Production Failures as Evals](incident-to-eval-synthesis.md)
