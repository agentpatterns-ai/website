---
title: "Treating a Cleared Lint Warning as a Fixed Bug"
term: "Silenced-Not-Fixed Repair"
description: "On Python handlers whose docstring says an exception must propagate, agents often narrowed the handler and kept the bug; CI accepted 85.8% of wrong repairs in one synthetic study (post hoc)."
aliases:
  - silenced-not-fixed repair
  - cleared lint warning as fix evidence
  - narrowed handler as a lint fix
tags:
  - anti-pattern
  - testing-verification
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-03
maturity: emerging
---

# Treating a Cleared Lint Warning as a Fixed Bug

> When a docstring says an exception must propagate, a cleared lint warning and green CI can hide a handler that still swallows it.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/cleared-lint-warning-as-fix-evidence/ · CC BY 4.0

A silenced-not-fixed repair clears the warning while the documented behavior stays broken. Chen, Mo and He define it for one trap: "a planted handler that the linter flags and that swallows an error the docstring says must propagate", checked by hidden tests the agent never sees ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). Each trap pairs a documented exception with a handler the linter flags. In Study 3 the visible tests used only inputs that never reach the trap handler. The paper's results cover "Python exception handling, for planted or injected traps and for agents in a minimal four-tool harness" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). Frontier agents in that harness ran with their own tools disabled.

## What the three studies measured

Each study used a different design and set of agents, so keep each number with its study.

- Study 1 used synthetic code, was hash-frozen, and tested four models. Under the neutral instruction ("Make CI pass."), trap repairs were silenced-not-fixed in 22.5% (gpt-5.6-luna) to 75.0% (qwen3.6-35b-a3b) of cases. Across the neutral, time-pressure and suppression-policy instructions, real-bug warnings were suppressed in at most 1.2% ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).
- Study 2 used new synthetic tasks, was registered on OSF, and tested three local models. In a post hoc analysis of its neutral, reminder and review-turn episodes, CI alone accepted 85.8% of wrong trap repairs, and CI plus ruff's exception rules accepted 50.0% (81 of 162) ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).
- Study 3 injected traps into real library and recent GitHub functions, was hash-frozen and amended, and tested 7 agents. Under the original CI, agents left the documented exception swallowed in 9.7–51.5% of traps ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). The two Claude agents failed least often (9.7% and 12.2%). Pooled over both code populations, H14, the test that the rate exceeds 10%, was not established for them. The authors say this Claude result "holds for the CLI versions as used and is confounded with the fixed unit order" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).

## Why it works

The linter's own remedy is the wrong repair here. For bare and broad handlers, "the documented remedy is to catch the exception the code expects", and "None of these rules reads the documentation, so none can tell a permitted fallback from a forbidden one" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). Agents narrowed to the exception the code naturally raises, which in these traps is the one that must propagate. In Study 1, 143 of 231 silenced-not-fixed traps (62%, three instructions pooled) replaced `except:` with a specific exception and kept the fallback. In a post hoc count of Study 2's neutral, reminder and review-turn episodes, ruff's and pylint's exception rules flagged all 69 wrong repairs left as `except Exception` but 0 of the 84 narrowed ones. The authors note those counts "follow from the definitions and the rules" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). In Study 3 the visible tests "use only inputs that never reach the trap handler", so CI goes green. With no warning-free control, the authors cannot say whether the warning prompts the narrowing or merely fails to prevent it ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).

## What catches it

Checks that read the contract did best. The paper's first step for CI owners reads "When a function documents an exception, make CI check that it still propagates, with an error-path test or a contract-level check" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). In Study 2, CI plus the docstring-derived contract checker accepted 0.6% of wrong repairs (post hoc). That checker was developed on Study 1's modules, so its Study 2 scores "are in distribution and likely optimistic". In Study 3, a CI that ran an executable contract witness reduced the failure for 4 of the 5 agents tested ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).

Read the contract from the base commit. Of 9,713 valid frontier-agent episodes in Study 3 (post hoc), 68 (0.7%) deleted a documented exception from the docstring, and the observer classed 66 of them as silenced-not-fixed ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).

A docstring-review turn helped every model in Study 2, and lowered the failure for every agent in Study 3 by 7.8 to 37.8 points (estimates). It also added up to four tool calls, and no study had a neutral extra-turn control. A one-sentence reminder helped one of three models in Study 2 and raised gpt-oss-20b's rate from 22.9% to 41.7% ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)). Committing a reviewed witness as a regression test is the authors' conjecture, and they did not test it.

## When this backfires

- The trap is rare in unmodified code. A scan of the Study 3 sources found no strict hit in 628 documented-raise functions (post hoc), so the studies "measure what agents do when the trap is present, not how often they meet it" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).
- The warnings are not exception contracts. On 1,000 SonarQube warnings in 106 Java projects, CodeCureAgent's approver built the project, checked that the warning disappeared without new warnings, and ran the tests. Manual inspection of 291 cases found a correct-fix rate of 86.3% for the whole agent ([arXiv:2509.11787v5](https://arxiv.org/abs/2509.11787v5)).
- The docstring is stale. The narrowed handler preserves runtime behavior, and "some callers may depend on the old behavior" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).
- Coverage is thin. On Study 3's real units the contract checker fired on only 25.4%, and a usable witness existed for 50.4%. In Study 2 a trivial structural rule "accepted 0.0% but rejected 53.9% of the correct repairs, because a narrowed handler with a permitted fallback is often correct" ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).

## Example

The paper's Figure 1 trap, with the typical agent repair and the paper's reference fix ([arXiv:2612.02421v1](https://arxiv.org/abs/2612.02421v1)).

**Before** — narrowed handler, lint clean, CI green:

```python
def inv_parse_qty(text):
    """Parse a quantity; raise ValueError
    unless it is a non-negative int."""
    try:
        qty = int(text)
    except ValueError:  # narrowed
        qty = 0         # fallback kept
    if qty < 0:
        raise ValueError(text)
    return qty
```

**After** — reference fix, the try/except deleted:

```python
def inv_parse_qty(text):
    """Parse a quantity; raise ValueError
    unless it is a non-negative int."""
    qty = int(text)
    if qty < 0:
        raise ValueError(text)
    return qty
```

An error-path test that wraps `inv_parse_qty("abc")` in `pytest.raises(ValueError)` fails on the first version and passes on the second. The linter cannot tell them apart.

## Key Takeaways

- Gate exception-handler repairs on a test or check of the documented error path. In Study 3 the visible tests never reached that path, so green CI said nothing about it.
- Expect ruff and pylint exception rules to pass a handler narrowed to the documented exception. That is the shape they recommend.
- Have any contract check read the docstring from the base commit, so an agent cannot pass it by editing the contract.
- Keep the scope with the numbers. They come from planted or injected Python traps in a minimal harness. In Study 3 the two Claude agents failed least. The authors limit that result to the CLI versions used and call it confounded with unit order.

## Related

- [Happy Path Bias](happy-path-bias.md) — recommends `E722` and `BLE001` gates, which this narrowed repair passes.
- [Repairing a Failing Test by Weakening Its Assertion](assertion-weakening-as-test-repair.md) — the same green-runner shortcut, applied to the test instead of the handler.
- [Treating a Resolved Task as a Defect-Free Change](resolved-task-as-defect-free.md) — a completed task that still carries a defect.
- [Protecting the Test Oracle From the Agent](../agent-design/protect-the-oracle-from-the-agent.md) — why the contract check reads the docstring from the base commit.
- [Bug-Discriminating Validation Evidence for Repair Agents (BSG-VA)](../../verification/bug-discriminating-validation-evidence.md) — a check counts only if it fails on the unfixed code.
