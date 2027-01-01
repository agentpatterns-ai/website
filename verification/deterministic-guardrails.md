---
title: "Deterministic Guardrails Around Probabilistic Agents"
description: "Wrap agent output in hard, deterministic checks — linting, schema validation, CI gates — that enforce correctness regardless of what the agent produces."
term: "Deterministic Guardrails"
tags:
  - testing-verification
  - tool-agnostic
last_reviewed: 2026-06-12
maturity: established
---

# Deterministic Guardrails Around Probabilistic Agents

> Wrap agent output in hard, deterministic checks — linting, schema validation, CI gates — that enforce correctness regardless of what the agent produces.

Canonical web edition: https://agentpatterns.ai/verification/deterministic-guardrails/ · CC BY 4.0

Learn it hands-on with the [Guardrails Beat Guidance guided lesson](https://learn.agentpatterns.ai/verification/guardrails-beat-guidance/), which includes quizzes.

## The core distinction

Telling an agent "don't break any links" is a prompt — probabilistic, sometimes ignored. Running a link checker on every URL in a pre-commit hook is a guardrail — deterministic, always runs, cannot be reasoned around.

Agents are probabilistic and will sometimes produce bad output — the premise behind [trust without verify](../patterns/anti-patterns/trust-without-verify.md). Guardrails pass or fail, every time, for every output. Use both: prompts guide agent behavior, guardrails enforce properties of the output.

A guardrail enforces the properties it can decide from the output, which is not the same as filtering bad work. How much a deterministic layer actually discards is a measurable question, and [per-layer suppression accounting](per-layer-suppression-accounting.md) is how to answer it for your own gate.

## Guardrail categories

### Pre-commit hooks

Hooks run before a commit is accepted, catching problems at the point of introduction. Claude Code supports [`PreToolUse` and `PostToolUse` hooks](https://code.claude.com/docs/en/hooks) that intercept agent tool calls.

Common pre-commit guardrails:

- URL validation: follow every link and check it resolves, which catches hallucinated citations
- Secret detection: scan for API keys, tokens, and credentials before they reach the repository
- Formatting: enforce consistent code style without relying on the agent to apply it correctly
- Linting: static analysis catches syntax errors and undefined variables the agent introduced — [Ruff's official docs](https://docs.astral.sh/ruff/) report it running 10 to 100 times faster than legacy tools such as Flake8 and Black, so this check adds negligible time to the loop

### CI gates

CI checks run after a commit is pushed, providing a second layer independent of the local environment. [GitHub Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent) executes automated tests and linters within its development environment — inside a hard 59-minute session limit — before opening a PR; CI workflows run only after a human approves them.

Common CI guardrails:

- Test suites: automated tests the agent must not break
- Type checking: compile-time or static type analysis across the full codebase
- Build verification: the artifact must build without errors
- Coverage thresholds: fail the build when total coverage drops below a floor, since [`pytest --cov-fail-under=N`](https://pytest-cov.readthedocs.io/en/latest/config.html) exits non-zero below `N`

### Schema validation

Structured agent output — JSON review results, research notes, frontmatter blocks — can be validated against a schema. Invalid structure is rejected before downstream processing begins.

- Review agents that output `{"verdict":"PASS|FAIL","issues":[...]}` can be validated with JSON Schema
- Frontmatter blocks can be validated for required fields (`tags`, title structure)
- API responses from agent tool calls can be validated before the agent acts on them

### PostToolUse validation

Claude Code's [`PostToolUse` hooks](https://code.claude.com/docs/en/hooks) run after the agent executes a tool call. You can validate the result of the action before the agent continues:

- Validate that a file the agent wrote conforms to a template
- Check that a URL the agent navigated to actually loaded
- Confirm that a command the agent ran exited with code 0

## Layering guardrails

No single guardrail catches everything. Layer them:

```mermaid
graph TD
    A[Agent produces output] --> B[Pre-commit hooks]
    B -->|Pass| C[CI gates]
    B -->|Fail| D[Reject / agent retries]
    C -->|Pass| E[Human review]
    C -->|Fail| D
    E -->|Approve| F[Merge]
    E -->|Reject| D
```

Each layer catches what the previous missed:

- Pre-commit hooks catch obvious errors fast, before they enter the repository
- CI gates catch integration errors that only manifest in the full build
- Human review catches semantic errors that automated tools cannot assess

## What guardrails cannot do

Guardrails check properties, not intent. A URL validator confirms a link resolves — not that it points to the claimed content. A linter confirms syntax, not logic. A schema validator confirms structure, not correctness — the syntactic-vs-semantic limit detailed in [structured output constraints](structured-output-constraints.md).

Design guardrails to be specific. "File is valid YAML" is weaker than "file matches the required schema with all required fields present."

## When this backfires

Guardrails impose fixed costs that do not scale linearly with value. The pattern is worse than the alternative when:

- Coverage is thin but visible. Cheap checks create the impression of verification without covering the errors that actually ship, the false-confidence failure mode in [Layered Accuracy Defense](layered-accuracy-defense.md).
- CI latency dominates the agent loop. When every iteration waits on a multi-minute test matrix, agents batch fixes into larger, less reviewable diffs. Move heavy checks to merge gates and keep pre-commit hooks fast.
- Hook noise trains bypass behavior. Aggressive checks that fire on legitimate exploratory work push operators toward `--no-verify`. Once bypass is normal, the deterministic guarantee is gone.
- The guardrail drifts from the property. A rule written years ago can encode a stale invariant: the check passes while the thing it protected has changed. Guardrails need the same maintenance as the code they guard.

## Anti-pattern

Relying solely on prompt instructions for properties that can be checked programmatically. "Don't include broken links" in a system prompt is a suggestion. A pre-commit hook that curls every URL is a guarantee.

## Key Takeaways

- Prompts guide behavior; guardrails enforce output properties — use both
- Pre-commit hooks catch errors before they enter the repository
- CI gates provide a second layer independent of the local environment
- Schema validation rejects malformed structured output before downstream processing
- PostToolUse hooks validate agent actions after they happen
- Guardrails check properties, not intent — design them to be specific
- Anti-pattern: using prompts alone to enforce things that can be checked programmatically

## Example

A Python project uses Claude Code to write code. Three guardrail layers enforce quality:

Pre-commit hook (`pre-commit-config.yaml`):
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.4
    hooks:
      - id: ruff          # linting — catches syntax errors and undefined names
      - id: ruff-format   # formatting — enforces style regardless of agent output
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.3
    hooks:
      - id: gitleaks      # secret detection — blocks API keys before they reach the repo
```

CI gate (`.github/workflows/ci.yml`):
```yaml
- run: pytest --tb=short          # test suite must pass
- run: pyright src/               # type checking across full codebase
- run: pytest --cov=src --cov-fail-under=80  # coverage threshold — exits non-zero below 80%
```

PostToolUse hook (`.claude/settings.json`):
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{ "type": "command", "command": "ruff check $CLAUDE_TOOL_INPUT_PATH" }]
    }]
  }
}
```

Each layer is independent: the PostToolUse hook catches issues file-by-file as the agent writes; the pre-commit hook catches anything missed before the commit lands; CI catches integration failures the local environment did not surface.

## FAQ

**Why might a guardrail pass even though something is still wrong?**

Guardrails check properties, not intent. A URL validator confirms a link resolves, not that it points to the claimed content. A linter confirms syntax, not logic. A schema validator confirms structure, not correctness — the same syntactic-vs-semantic limit described in [structured output constraints](structured-output-constraints.md). Specific guardrails narrow this gap; vague ones widen it.

**When do guardrails do more harm than good?**

Guardrails impose fixed costs that don't scale with value, so they backfire in specific situations: coverage that looks thorough but misses what actually ships, CI latency so high that agents batch fixes into large diffs, hook noise that pushes people toward `--no-verify`, and rules that drift from the property they were meant to protect as the codebase changes.

**How much faster is Ruff than older linters like Flake8?**

[Ruff's official docs](https://docs.astral.sh/ruff/) report it running 10 to 100 times faster than legacy tools such as Flake8 and Black. That speed is why a pre-commit linting guardrail — catching syntax errors and undefined variables the agent introduced — adds negligible time to the commit loop, even though it runs on every commit.

## Related

- [Layered Accuracy Defense](layered-accuracy-defense.md)
- [Incremental Verification: Check at Each Step, Not at the End](incremental-verification.md)
- [Hooks for Enforcement vs Prompts for Guidance](../instructions/hooks-vs-prompts.md)
- [PostToolUse Hooks: Automatic Formatting and Linting After Every File Edit](../tools/claude/posttooluse-auto-formatting.md)
- [Data Fidelity Guardrails](data-fidelity-guardrails.md)
- [Structured Output Constraints](structured-output-constraints.md)
- [Test-Driven Agent Development: Tests as Spec and Guardrail](tdd-agent-development.md)
- [Replacing the LLM Filter Stage With a Fine-Tuned Classifier](fine-tuned-classifier-over-llm-filter-stage.md)
- [Verification Ledger](verification-ledger.md)
- [Slop Detectors Fail as Per-Item Review Gates](slop-detection-as-review-gate.md)
- [Enforcement Modes in Spec-First Agent Frameworks](../patterns/agent-design/spec-first-framework-enforcement-modes.md)
- [Verification as a Tool, Not an Instruction](tool-provided-verification.md)
