---
title: "Pre-Change Impact Analysis: Dependency Maps That Prevent Agent Regressions"
term: "Pre-Change Impact Analysis"
description: "Build a graph of code-to-test dependencies and deliver it as a lightweight agent skill — agents query which tests are at risk before committing, cutting regressions by 70%."
tags:
  - testing-verification
  - agent-design
  - tool-agnostic
  - skills
aliases:
  - TDAD
  - dependency maps
  - test impact analysis
last_reviewed: 2026-05-27
maturity: established
---

# Pre-Change Impact Analysis: Dependency Maps That Prevent Agent Regressions

> Build a graph of code-to-test dependencies and deliver it as a lightweight agent skill — agents query which tests are at risk before committing, cutting regressions by 70%.

Canonical web edition: https://agentpatterns.ai/verification/pre-change-impact-analysis/ · CC BY 4.0

## The problem

AI coding agents fix issues but frequently break things that were working. On SWE-bench Verified, vanilla agent runs show a 6.08% test-level regression rate ([TDAD paper](https://arxiv.org/abs/2603.17973v2), Table 3). [METR's March 2026 review](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) of 296 SWE-bench Verified patches found roughly half would not be merged by maintainers — with regressions and code quality cited among top rejection reasons.

Agents lack visibility into which tests exercise the code they modify.

## The technique

Pre-change impact analysis gives agents a dependency map between source and test files. The agent queries the map before committing, runs at-risk tests, and self-corrects if any fail.

The [TDAD tool](https://github.com/pepealonso95/TDAD) (Alonso, Yovine, Braberman 2026) follows three steps:

1. Index — parse source files with an AST to build a dependency graph of functions, classes, imports, call targets, and inheritance.
2. Impact — traverse the graph from changed files to find affected tests.
3. Verify — run only impacted tests, then fix regressions before submission.

```mermaid
graph LR
    A[Changed Files] --> B[Dependency Graph]
    B --> C[Impacted Tests]
    C --> D{Tests Pass?}
    D -->|Yes| E[Commit Patch]
    D -->|No| F[Self-Correct]
    F --> C
```

### Graph structure

The dependency graph maps five edge types:

| Edge Type | Example |
|-----------|---------|
| CONTAINS | `utils.py` → `parse_config()` |
| CALLS | `process()` → `validate()` |
| IMPORTS | `api.py` → `models.py` |
| TESTS | `test_api.py` → `handle_request()` |
| INHERITS | `AdminUser` → `BaseUser` |

TDAD finds tests by naming convention (`test_*.py`), prefix matching, and proximity.

### Delivery as a lightweight skill

Deliver the dependency map as static text files, not a runtime API or graph database:

- `test_map.txt` — one line per source-to-test mapping, ready to grep
- `SKILL.md` — 20 lines of short guidance: fix, grep test_map, verify

The agent queries the map with `grep`, so it needs no special tools. The skill must work within the agent's existing tool set.

## The TDD prompting paradox

Procedural TDD instructions without dependency context make regressions worse, not better.

| Approach | Regression Rate | vs. Baseline |
|----------|----------------|-------------|
| Vanilla (no intervention) | 6.08% | — |
| Procedural TDD instructions | 9.94% | +64% worse |
| Dependency map + concise guidance | 1.82% | -70% better |

Source: [TDAD paper](https://arxiv.org/abs/2603.17973v2), evaluated on SWE-bench Verified with Qwen3-Coder 30B (100 instances).

Why procedural TDD backfires:

- Context consumption — verbose instructions consume tokens and push out the repository knowledge needed for accurate changes
- Unfocused ambition — without knowing which tests matter, agents touch more files and cause collateral damage
- Procedure without information — "run the tests" is useless without "run these tests"

Simplifying from 107 lines to 20 lines of short guidance quadrupled the resolution rate, from 12% to 50%.

The principle is context over procedure. When you design an agent skill, put decision-relevant facts ahead of step-by-step processes.

## Practical implementation

### Building the map

```bash
# Install TDAD from source (Python, MIT license)
git clone https://github.com/pepealonso95/TDAD.git
cd TDAD/tdad && pip install -e .

# Index a repository
tdad index /path/to/repo

# Query impact for changed files
tdad impact /path/to/repo --files src/module.py
```

TDAD uses Python's `ast` module. For other languages, [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) provides a unified parsing interface.

### Integrating with agent workflows

Place both files in the repository root. For CI, run impact analysis on the diff and execute only affected tests.

### Limitations

- Static analysis only — cannot capture dynamic dispatch, monkey-patching, or runtime-generated code
- Python-focused — AST parsing is language-specific, so multi-language repos need a parser per language
- Sparse test suites — weak test-code coupling reduces how well it works
- Smaller model bias — observed with 30B models on 32K context, so frontier models may differ

## After the edit: re-derive what consumers now need

A wrong dependency judgment can survive a later review. In one run that [Ding's preprint](https://arxiv.org/abs/2611.29242v2) traces (§5.2), an agent added a `preserveResets` field, then reasoned that it affected only truncation. It accepted that judgment again later, while ordinary rendering still ignored the field. Passing tests can miss such gaps too: in another run, a patch passes all 276 original evaluation checks and still drops a new query modifier on plugin paths (§6.1, §6.2).

The paper tests a review prompt after each code edit:

> Based on the code before and after the edit in the current context, check which existing dependency relationships or prior judgments have changed as a result of this edit. Review the changes in dependency relationships one by one.

Its introduction also says the agent is asked to write the updated judgments into the current context.

The original runs used `deepseek-v4-flash` and mini-swe-agent 2.4.6 on DeepSWE, and each comparison group holds 2,879 runs. Two groups resumed from a matching checkpoint in each original run, with the same context, code state and token-budget cap. One got the prompt above after every edit; the other got a general request to check implementation correctness and tests. The baseline is the archived original runs.

A terminal omission is an unmet obligation in an existing consumer, created by the agent's edit, that remains in the final patch. The counts include only runs where the task scope of every omission is undisputed ([Ding, 2026, Appendix D.3](https://arxiv.org/abs/2611.29242v2)):

| Group | Runs with terminal omissions | Share of runs |
|-------|------------------------------|---------------|
| Normal continuation (archived) | 290 | 10.1% |
| General correctness and test check | 276 | 9.6% |
| Dependency-review prompt | 69 | 2.4% |

The dependency-review group's overall task success rate was 1 percentage point above the archived baseline. This is a preprint, and its prompt intervention uses DeepSWE tasks only. The paper says the intervention does not isolate the contributions of reasoning capacity and workflow constraints, or show that trust in prior context caused every omission.

## Example

A developer tasks an agent with fixing a bug in `src/auth/session.py`. The agent uses TDAD to identify at-risk tests before committing:

```bash
# 1. Index the repository (run once, or on CI)
tdad index /path/to/repo

# 2. Query the test map for the changed file
grep "src/auth/session.py" test_map.txt
# => src/auth/session.py -> tests/test_session.py
# => src/auth/session.py -> tests/integration/test_auth_flow.py

# 3. Run only the impacted tests
pytest tests/test_session.py tests/integration/test_auth_flow.py

# 4. One test fails — agent self-corrects and re-runs
pytest tests/integration/test_auth_flow.py
# => PASSED
```

The `SKILL.md` the agent reads contains:

```markdown
Before committing any change:
1. Identify changed files
2. Run: grep "<changed_file>" test_map.txt
3. Run the listed tests
4. If any fail, fix and re-run before committing
```

Without the map, the agent would either skip tests entirely or run the full suite — missing regressions or wasting time.

## Key Takeaways

- Map dependencies before agents commit — A static text file mapping source to tests reduces regressions by 70%
- Context beats procedure — Targeted facts outperform prescriptive TDD workflows; verbose instructions can harm performance
- Keep skills minimal — 20 lines outperformed 107 lines by 4x on resolution rate
- Use standard tools — grep-able text files work within any agent's existing tool set
- Re-check after each edit — in one preprint's DeepSWE test with `deepseek-v4-flash`, a dependency-review prompt left 2.4% of runs with an undisputed-scope terminal omission, against 9.6% for a general check and 10.1% for archived runs ([Ding, 2026](https://arxiv.org/abs/2611.29242v2))

## Related

- [Test-Driven Agent Development](tdd-agent-development.md) — TDAD shows procedural TDD needs dependency context to be effective
- [Incremental Verification](incremental-verification.md) — Checkpoint patterns for catching errors close to their source
- [Golden Query Pairs as Regression Tests](golden-query-pairs-regression.md) — Regression *detection* via golden pairs; impact analysis is regression *prevention*
- [Deterministic Guardrails](deterministic-guardrails.md) — Pre-commit hooks and CI gates; impact analysis adds targeted test selection
- [Pre-Completion Checklists](pre-completion-checklists.md) — Verification gates before task completion; impact analysis provides the test list
- [Behavioral Testing for Agents](behavioral-testing-agents.md) — Dependency maps identify which behavioral tests to run
- [Red-Green-Refactor for Agents](red-green-refactor-agents.md) — Impact analysis supplies the "which tests" that TDD instructions alone lack

