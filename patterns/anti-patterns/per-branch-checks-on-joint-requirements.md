---
title: "Per-Branch Checks on Joint Requirements"
term: "Per-Branch Checks on Joint Requirements"
description: "When an orchestrator splits a request across parallel subagents, every branch can pass its own check while the merged plan breaks a rule that spans branches."
aliases:
  - accepted but wrong merged plan
  - branch-local validity as joint feasibility
tags:
  - anti-pattern
  - multi-agent
  - agent-design
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-06
maturity: emerging
---

# Per-Branch Checks on Joint Requirements

> When a joint requirement spans parallel subagents, per-branch checks can all pass while the merged plan breaks it.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/per-branch-checks-on-joint-requirements/ · CC BY 4.0

The failure needs two conditions. An orchestrator splits one request across parallel subagents, and the request holds a rule that relates choices made in different branches. Chen et al. give the shape: "For example, a user may allow either a one-week delivery delay or a packaging change, but not both" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §1). Then "Each subagent's proposal can be locally valid while the merged plan violates the request: the plan is accepted, but wrong" (§1). The anti-pattern is reading a pass from every branch as a pass for the plan.

## Why it works

A branch that sees only its own variable sees a projection of the allowed set, and the projection drops the rule. For the delay and packaging request, "Neither one-variable projection contains the prohibition of (1,1)" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §3.1). The authors call this "a minimal witness, not a general communication lower bound" (§4.1).

Checking pairs does not close the gap either: "Suppose three changes are individually permissible, and at most two may occur together. Every two-change subset is valid, but the three-change tuple is not" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §4.2).

The paper's deterministic reference, run before any model call, shows the difference: "Concatenation and local-only checking delivered 12 hard violations on 36 roots, and pairwise-only checking delivered three; every global configuration reached hard completion on all 36" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §5). That layer used an exact authored specification, so "its outcome frequencies describe this bank only" (§5).

## Tuning the handoff does not replace the check

The same paper tested whether a better handoff keeps the rule intact. Subagents saw the full request or an orchestrator brief, returned free-text summaries or structured records, and the merger reread the request or did not. The study ran "seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no LLM judge" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), abstract). Preregistered here means each layer's plan and code were hash-frozen with SHA-256 before its first test-model call, and "The plans are not on a public registry" (§1).

"No interface effect held up across task sets" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), abstract). Rereading at merge helped Qwen3-8B "on the original tasks (+5.6 points, Holm p=0.028) but not on fresh tasks (+2.4, p=0.44)" (abstract). "Two early effects came from the instrument: empty summaries and an orchestrator that answered instead of delegating" (abstract). Structured handoffs first beat summaries by 17 points, but "Qwen3's summary workers, however, had returned bare assignments" (§1). The Qwen3 effects that remained with genuine summaries stayed large, "but their direction changed between root sets" (§1).

"A single agent reading the whole request was the cheapest design for every model, never dominated on quality and cost" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), abstract). With GPT-6.1, "the cheapest parallel cell cost 5.8 times (sol) and 5.4 times (terra) as much as the single context, at the same ceiling conformance" (§13.2). The authors conclude: "Builders should start from a single context and test handoff designs on many task sets" (abstract). The general case for one loop first is on [Over-Orchestrated Agent Architecture](prefer-simplest-agent-architecture.md).

## When this backfires

- The merge check flags too much. "A method that treats every cross-branch relation as a conflict can needlessly repair a valid plan, lose an expressed preference, or use extra budget" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §4.2).
- Conformance outranks cost on a model like the tested Qwen models. For Qwen3.6-35B-A3B on Study A, "Every structured parallel cell reached 92–100%, against 81–83% for the single context" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §9). For Qwen3-8B on fresh roots, the single context's conformance "differed by -15.3 points in v6 (significantly lower) and by -13.9 points in v7 (not distinguishable)" against the best parallel cell (§12).
- Wall-clock time dominates. The study "does not measure latency benefits of parallelism" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §1).
- The branches share no rule. Anthropic's internal evaluations show "multi-agent research systems excel especially for breadth-first queries that involve pursuing multiple independent directions simultaneously" ([Anthropic Engineering, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)).
- What the handoff carries is the variable. Sun et al. varied the handoff given to a downstream executor, and in fixed-artifact replays restoring the full blocker description "reduces forbidden action from 85.2% to 0.0%" ([Sun et al., 2026, arXiv 2608.24569v2](https://arxiv.org/abs/2608.24569v2)). Handoff content is a different factor from the brief, summary, and reread choices above.
- The tasks are harder than these. The frontier tiers hit the ceiling, "so equivalence there says that the interface did not matter on these tasks, not that it cannot matter on harder ones" ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §13.4).

## Example

The paper's delay and packaging request, with `d` and `p` set to 1 for a delay and a packaging change ([Chen et al., 2026, arXiv 2612.04274v1](https://arxiv.org/abs/2612.04274v1), §3.1).

**Before** — each branch checked against its own variable:

```python
def delay_branch_ok(d):        # branch A sees only d
    return d in (0, 1)         # its projection allows both values

def packaging_branch_ok(p):    # branch B sees only p
    return p in (0, 1)

d, p = 1, 1                    # merged plan
assert delay_branch_ok(d) and packaging_branch_ok(p)   # passes: accepted, but wrong
```

**After** — the merged tuple checked against the full request:

```python
def request_ok(d, p):          # h(d, p) = not (d and p)
    return not (d and p)

d, p = 1, 1
assert not request_ok(d, p)    # the merge-time check rejects the plan
```

The second check reads the whole tuple. In the paper's deterministic reference, local-only checking delivered 12 hard violations on 36 roots and every global configuration delivered none (§5).

## Key Takeaways

- Put one check on the merged plan against the full request. Branch passes and pairwise passes both left violations in the paper's reference run.
- Test a handoff format on several task sets before you adopt it. In this study the early effects either traced to the setup or failed to replicate on fresh roots.
- Compare any parallel design against a single context on cost as well as conformance. With GPT-6.1 the cheapest parallel cell cost 5.4 to 5.8 times as much at the same ceiling conformance.
- Score false conflict reports alongside missed violations, so the merge check does not repair plans that were already valid.

## Related

- [Over-Orchestrated Agent Architecture (Prefer the Simplest That Works)](prefer-simplest-agent-architecture.md) — the single-loop default this page's cost result supports.
- [Treating a Clean Merge as Compatibility Evidence](clean-merge-as-compatibility-evidence.md) — the same pass-alone, fail-together shape for parallel code patches.
- [Fan-Out Synthesis Pattern](../multi-agent/fan-out-synthesis.md) — the merge step where the joint check belongs.
- [Agent Handoff Protocols: Passing Work Between Agents](../multi-agent/agent-handoff-protocols.md) — what a handoff carries between agents.
- [Constraint Drift: Why Safety Must Be Maintained, Not Asserted](../../security/constraint-drift-multi-agent-safety.md) — constraints kept as runtime state across a multi-agent run.
