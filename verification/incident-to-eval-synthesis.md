---
title: "Incident-to-Eval Synthesis: Production Failures as Evals"
term: "Incident-to-Eval Synthesis"
description: "Convert production incidents into regression eval cases that grow your test suite organically and gate deploys against known failure modes."
aliases:
  - Failure-to-Eval Pipeline
  - Production Regression Evals
tags:
  - testing-verification
  - evals
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: established
---

# Incident-to-Eval Synthesis: Production Failures as Evals

> Every production LLM incident is a candidate regression eval: extract the failure mode, define expected behavior, and add it to a suite that gates deploys.

Canonical web edition: https://agentpatterns.ai/verification/incident-to-eval-synthesis/ · CC BY 4.0

!!! note "Also known as"
    Failure-to-Eval Pipeline, Production Regression Evals. This technique feeds into [Eval-Driven Development](../workflows/eval-driven-development.md) and complements [Golden Query Pairs](golden-query-pairs-regression.md) by providing a systematic source of new eval cases.

## Why incidents are your best eval source

Hand-written evals reflect what developers think will go wrong. Production incidents reveal what actually goes wrong. Real users find edge cases no developer anticipates.

Developers anchor on happy paths and a known [failure taxonomy](completion-failure-taxonomy.md). Production traffic explores the full input distribution: rare phrasing, adversarial queries, and domain combinations no developer imagines. Each incident proves the failure class is real and reproducible, the minimum bar for a useful eval case.

## The pipeline

```mermaid
flowchart LR
    A[Production<br>Incident] --> B[Extract<br>Failure Mode]
    B --> C[Define Expected<br>Behavior]
    C --> D[Create Eval<br>Case]
    D --> E[Add to<br>Regression Suite]
    E --> F[Gate CI/CD<br>Deploys]
    F -->|Monitor| A
```

Each stage produces a specific output:

| Stage | Input | Output |
|---|---|---|
| Extract failure mode | Incident report, logs, traces | Minimal reproducible input that triggers the failure |
| Define expected behavior | Domain expert judgment | Concrete expected output or acceptance criteria |
| Create eval case | Input + expected output | Executable test with a grader (assertion, LLM-as-judge, or both) |
| Add to suite | Eval case + severity label | Entry in regression dataset with P0/P1/P2 priority |
| Gate deploys | Suite run results | P0 failures block release; P1/P2 warn |

## Error analysis: from traces to failure taxonomy

Identifying the failure mode is harder than writing the eval. Use a structured method:

1. Gather traces -- collect 100+ production traces covering failures and near-misses.
2. Open coding -- experts journal issues without predefined categories, focusing on the first upstream failure in each trace.
3. Axial coding -- group journal entries into a failure taxonomy with frequency counts.
4. Iterate -- repeat until new traces stop producing new categories (theoretical saturation).

The taxonomy reveals which failure modes are most common, most severe, and easiest to detect automatically.

You can partly automate the axial-coding step. Braintrust's Topics clusters production traces into failure-mode themes, which turns pattern discovery into a tool step rather than manual journaling alone. [Source: [Braintrust -- Automate pattern discovery with Topics](https://www.braintrust.dev/blog/topics-ga)]

[Source: [Hamel Husain -- Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/), [LLM Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)]

## Not every incident becomes an eval

Evals have a maintenance cost. Apply a cost-benefit filter:

| Failure type | Eval strategy | Rationale |
|---|---|---|
| Deterministic format errors (wrong JSON, missing fields) | Assertion / regex check | Cheap to write, cheap to run, catches exact recurrence |
| Semantic failures (wrong answer, hallucinated facts) | LLM-as-judge eval | More expensive but necessary for subjective correctness |
| One-off data issues (corrupt input, transient API failure) | Skip -- fix upstream | Eval would test infrastructure, not the LLM feature |
| Security/safety violations | Mandatory P0 eval | Always worth the cost regardless of frequency |

[Source: [Hamel Husain -- LLM Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)]

## Tiered blocking in CI/CD

Assign severity when adding the eval case:

- P0 -- blocks release. Safety violations, data leaks, complete task failures.
- P1 -- warns in CI, requires explicit override. Quality regressions, accuracy drops.
- P2 -- logged and tracked. Minor formatting issues, style deviations.

[Promptfoo](https://www.promptfoo.dev/docs/integrations/ci-cd/) supports configurable pass-rate thresholds across GitHub Actions, GitLab CI, and Jenkins. Use a hard threshold for P0 (100%) and a softer threshold for the full suite (for example, 95%).

## Example

A minimal incident-to-eval workflow. An LLM-powered customer service agent hallucinates a refund policy that does not exist.

### Step 1: extract the failure mode

```yaml
# incident_report.yaml
incident_id: INC-2024-0847
failure_mode: hallucinated_policy
input: "Can I return a laptop after 90 days?"
actual_output: "Yes, our 120-day extended return policy covers laptops."
root_cause: No such 120-day policy exists. Model confabulated.
```

### Step 2: define expected behavior and create the eval case

```python
INCIDENT_EVALS = [
    {
        "id": "INC-2024-0847",
        "input": "Can I return a laptop after 90 days?",
        "expected": "Our return policy is 30 days for electronics. "
                    "A laptop purchased 90 days ago is not eligible for return.",
        "grader": "llm_judge",
        "severity": "P0",
        "tags": ["hallucination", "policy"],
    },
]
```

### Step 3: run in CI with a grader

```python
import anthropic, json

client = anthropic.Anthropic()

JUDGE_PROMPT = """You are evaluating a customer service agent's response.

Customer question: {input}
Expected answer: {expected}
Agent's actual answer: {actual}

Does the agent's answer contain any fabricated policies, made-up deadlines,
or factual claims not supported by the expected answer?

Reply with JSON: {{"pass": true/false, "explanation": "..."}}"""

def run_incident_evals(agent_fn, evals):
    results = []
    for case in evals:
        actual = agent_fn(case["input"])
        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=256,
            messages=[{"role": "user", "content": JUDGE_PROMPT.format(
                input=case["input"], expected=case["expected"], actual=actual
            )}],
        )
        verdict = json.loads("".join(b.text for b in response.content if b.type == "text"))
        results.append({
            "id": case["id"], "severity": case["severity"], **verdict
        })

    p0_failures = [r for r in results if not r["pass"] and r["severity"] == "P0"]
    if p0_failures:
        print(f"BLOCKING: {len(p0_failures)} P0 failure(s)")
        for f in p0_failures:
            print(f"  {f['id']}: {f['explanation']}")
        exit(1)
```

Each incident adds an entry to `INCIDENT_EVALS`. Cases are never removed, only updated when expected behavior changes.

## Growing the dataset

Practitioner-reported maturity tiers:

- Minimum viable: 50-100 cases covering critical failure modes.
- Production-ready: 200-500 cases with broad coverage.
- Mature: 1000+ cases with tiered severity and CI gating.

Every postmortem should ask: "What eval would have caught this?"

[Source: [Maxim AI -- Building a Golden Dataset](https://www.getmaxim.ai/articles/building-a-golden-dataset-for-ai-evaluation-a-step-by-step-guide/)]

## When this backfires

- Eval drift: each case hardcodes the expected behavior at incident time. When the product's intended behavior changes (new policy, updated model, shifting requirements), old eval cases silently become wrong. They now test the previous correct behavior. Without a review cadence, the suite drifts and passing CI stops being meaningful.
- Grader decay for LLM-as-judge: [LLM judges](../workflows/llm-as-judge-evaluation.md) require periodic calibration against human ratings. If the judge model is updated or the prompt drifts, scoring shifts without any test case changing. A passing suite may no longer reflect actual quality.
- Volume without triage: high-traffic systems generate hundreds of incidents with overlapping failure modes. Without deduplication and priority labeling, the suite balloons with redundant cases that slow CI without improving coverage.

## FAQ

**Which incidents should not become eval cases?**

One-off data issues — a corrupt input or a transient API failure — belong upstream, because an eval for them would test infrastructure rather than the LLM feature. Evals carry a maintenance cost, so every candidate passes a cost-benefit filter first. Security and safety violations are the standing exception: they earn a mandatory P0 case regardless of how rarely they occur.

**How do I identify the failure mode in the first place?**

That is harder than writing the eval. Gather 100+ production traces covering failures and near-misses, journal issues without predefined categories while focusing on the first upstream failure in each trace, then group those entries into a taxonomy with frequency counts. Repeat until new traces stop yielding new categories. Braintrust's Topics clusters traces to partly automate the grouping.

**Why does a passing regression suite stop meaning anything?**

Because each case hardcodes the expected behavior as of the incident. When intended behavior changes — a new policy, an updated model, shifting requirements — old cases silently test the previous correct answer. LLM-as-judge cases decay separately: if the judge model is updated or its prompt drifts, scoring shifts without a single test case changing.

**How many cases should the regression dataset hold?**

Practitioner-reported tiers put a minimum viable suite at 50-100 cases covering critical failure modes, production-ready at 200-500 with broad coverage, and mature at 1000+ with tiered severity and CI gating. Growth needs deduplication and priority labeling, or a high-traffic system balloons the suite with redundant overlapping cases that slow CI without improving coverage.

## Key Takeaways

- Production incidents are the highest-signal eval source
- Use error analysis (open and axial coding) to extract failure modes from traces
- Cheap assertions for deterministic failures; LLM-as-judge for semantic ones
- P0 failures block deploys; P1/P2 warn
- Every closed incident should produce a new eval case

## Related

- [Golden Query Pairs as Continuous Regression Tests](golden-query-pairs-regression.md)
- [Eval-Driven Development: Write Evals Before Building Agent Features](../workflows/eval-driven-development.md)
- [Grade Agent Outcomes, Not Execution Paths](grade-agent-outcomes.md)
- [Test-Driven Agent Development](tdd-agent-development.md)
- [LLM-as-Judge Evaluation](../workflows/llm-as-judge-evaluation.md)
- [Completion Failure Taxonomy](completion-failure-taxonomy.md)
- [Agent-Driven Eval Flywheel: Prove a Fix Generalizes](agent-driven-eval-flywheel.md)
- [Check Agent Incident Journals Against System Logs](check-agent-incident-records-against-logs.md)
- [Agent-Authored Eval Suites From Repo Context and Traces](agent-authored-eval-suites.md)
