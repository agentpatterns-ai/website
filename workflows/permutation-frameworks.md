---
title: "Permutation Frameworks for Batch Code Generation"
term: "Permutation Frameworks"
description: "Define constrained code templates with shared signatures, then use agents to generate reliable variations at scale — shifting the developer to reviewer."
tags:
  - tool-agnostic
  - agent-design
  - workflows
  - code-generation
last_reviewed: 2026-06-12
maturity: adopted
---

# Permutation Frameworks for Batch Code Generation

> Define constrained code templates with shared signatures, then use agents to generate reliable variations at scale — shifting the developer role from implementer to reviewer.

Canonical web edition: https://agentpatterns.ai/workflows/permutation-frameworks/ · CC BY 4.0

## The pattern

Many codebases contain families of similar features: API endpoints with the same middleware chain, UI components with shared props interfaces, test suites following identical setup and teardown patterns. Building each by hand is linear work. A permutation framework defines the shared structure once, then tells the agent to generate each variation within strict constraints ([ClaudeLog: permutation frameworks](https://claudelog.com/mechanics/permutation-frameworks/)).

This technique needs upfront work to define the constraints. Without explicit boundaries, the agent produces inconsistent output across variations — what the ClaudeLog source calls "permutations of slop."

## Building the framework

A permutation framework has three components.

Start with reference implementations. Build several features by hand with matching function signatures, file structures, and naming conventions. These give the agent concrete examples to pattern-match against. More reference implementations reduce the ambiguity the agent resolves at generation time — each example narrows the range of plausible outputs.

Add a constraint specification. Define it explicitly in your instruction file (CLAUDE.md, copilot-instructions.md, or equivalent):

- The shared function signature or interface each variation must implement
- Which files to create or edit — and which to leave untouched
- Step-by-step implementation sequence
- Naming conventions derived from the variation's parameters

```markdown
## Feature Generation Constraints

Each new filter must:
1. Create `src/filters/{filter-name}.ts` implementing the `Filter` interface
2. Add the filter to the registry in `src/filters/index.ts`
3. Create `src/filters/__tests__/{filter-name}.test.ts` following the pattern in `date-range.test.ts`
4. Do NOT modify any existing filter files
5. Use the filter name as the display label, title-cased
```

List the variation parameters. Give the agent the variations to generate, with any per-variation data it needs:

```markdown
Generate filters for:
- `currency` — filters transactions by ISO 4217 currency code
- `merchant-category` — filters by MCC code ranges
- `amount-threshold` — filters transactions above/below a specified amount
```

## Variance as a diagnostic

Variance across generated permutations measures constraint quality directly. If three generated variations follow different file structures or use different error handling, the constraints are underspecified.

Track variance systematically. Generate several variations, `diff` them against each other, and find where they diverge for no reason. Each divergence point maps to a constraint gap. Tighten the constraint, regenerate, and measure again. This loop — generate, measure variance, refine constraints — converges on a stable framework.

## The role shift

With a well-defined framework, the developer's work changes:

| Without framework | With framework |
|---|---|
| Write each implementation | Define constraints once |
| Debug each variation individually | Review generated variations for constraint adherence |
| Linear scaling with feature count | Review-limited scaling |

The bottleneck moves from implementation speed to review throughput. This pairs well with [parallel agent sessions](parallel-agent-sessions.md) — multiple agents can generate different variations simultaneously, each working from the same constraint specification.

## Why it works

Explicit constraints narrow the range of plausible outputs the model draws from when generating each variation. Without constraints, the model resolves structural ambiguity at generation time, choosing file layout, error handling style, and naming patterns, and those choices vary across runs. Constraints pre-resolve those decisions. The model can see from the instruction file and [reference implementations](architectural-foundation-first.md) which choices are fixed, so it no longer samples freely over them. Structural variance then collapses toward zero, leaving only variation-specific logic to differ. The instruction file and reference examples act as in-context constraints that reduce randomness in generated output ([Domino, grammar-constrained decoding](https://arxiv.org/html/2403.06988v1) shows the stronger, formal version of this idea, masking the model's output distribution token by token).

## When it works and when it breaks

The technique works when:

- Features share a genuine structural pattern (same interface, same file layout, same test shape)
- The variation points are well-defined (a name, a config value, a data type)
- Reference implementations exist and are consistent with each other

It breaks when:

- Variations require fundamentally different logic, not just parameter substitution
- The shared interface is not stable — changing it invalidates all generated variations
- Reference implementations are inconsistent, giving the agent conflicting patterns to follow

## Example

A payments team needs 12 transaction filters, each implementing the same `Filter` interface. They build three by hand — `date-range`, `status`, and `amount` — ensuring identical file structures, test patterns, and registry integration.

Their `CLAUDE.md` constraint specification:

```markdown
## Filter Generation

Reference: src/filters/date-range.ts, src/filters/status.ts, src/filters/amount.ts

Each new filter must:
1. Create `src/filters/{name}.ts` exporting a class implementing `Filter`
2. Constructor accepts `FilterConfig` — no additional constructor params
3. `apply(transactions: Transaction[]): Transaction[]` is the only public method
4. Register in `src/filters/index.ts` — append to the `FILTER_REGISTRY` map
5. Create `src/filters/__tests__/{name}.test.ts` mirroring date-range.test.ts structure
6. Do NOT modify existing filter files
```

Agent prompt for batch generation:

```
Generate filters for the following, using the constraints in CLAUDE.md:
- currency — filters by ISO 4217 code on transaction.currency
- merchant-category — filters by MCC code ranges on transaction.mcc
- card-type — filters by transaction.cardType enum (debit, credit, prepaid)
```

After generating all three, the team diffs them against each other:

```bash
diff src/filters/currency.ts src/filters/merchant-category.ts
diff src/filters/currency.ts src/filters/card-type.ts
```

The diffs show only variation-specific logic differs — file structure, error handling, and test shape are identical. Any unexpected divergence maps to a constraint gap to tighten before the next batch.

## Key Takeaways

- Permutation frameworks trade upfront constraint investment for reliable batch generation — define the template once, generate N variations
- Explicit examples, step definitions, and file-to-edit lists directly reduce output variance across generated permutations
- Measure variance across generated outputs as a diagnostic for constraint quality — divergence points map to constraint gaps
- The developer role shifts from writing implementations to reviewing generated variations and refining constraints
- Pairs with parallel agent sessions for simultaneous variation generation

## Related

- [Example-Driven vs Rule-Driven Instructions](../instructions/example-driven-vs-rule-driven-instructions.md)
- [The Specification as Prompt](../instructions/specification-as-prompt.md)
- [Parallel Agent Sessions](parallel-agent-sessions.md)
- [Oracle-Based Task Decomposition](../patterns/multi-agent/oracle-task-decomposition.md)
- [Skeleton Projects as Scaffolding](skeleton-projects-as-scaffolding.md)
- [Spec-Driven Development](spec-driven-development.md)
- [Lay the Architectural Foundation by Hand Before Delegating](architectural-foundation-first.md)
