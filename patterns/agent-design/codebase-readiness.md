---
title: "Codebase Readiness for Agents: Agent-Friendly Code"
term: "Codebase Readiness for Agents"
description: "Agents produce better output in codebases with strong types, comprehensive tests, and documented decisions — the same qualities that improve code for humans."
tags:
  - agent-design
  - tool-agnostic
aliases:
  - agent-friendly code
  - codebase readiness
last_reviewed: 2026-06-12
maturity: emerging
---

# Codebase Readiness for Agents: Agent-Friendly Code

> Agents produce better output in codebases with strong types, comprehensive tests, consistent patterns, and documented decisions — the same qualities that improve code for humans.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/codebase-readiness/ · CC BY 4.0

## Agent-hostile versus agent-friendly

Agents do not work from requirements. They pattern-match against existing code. A codebase with weak types, no tests, inconsistent patterns, and undocumented decisions gives agents nothing to match against, so they invent. [Laying the architectural foundation first](../../workflows/architectural-foundation-first.md) is meant to close that gap.

The fix is not better prompts. It is better code.

## Readiness dimensions

### Types

Strong type annotations tell agents what functions expect, what they return, and what invariants the code maintains. When types are absent or are `any`/`unknown`, agents fill in with guesses. Type errors from the compiler become [backpressure](agent-backpressure.md) — immediate, precise feedback the agent can act on.

### Tests

A complete test suite gives agents a yes-or-no answer to "did I break anything?" Agents can run tests, read failure output, fix the issue, and run again without human help. A codebase without tests forces every agent output through human review.

### Consistent patterns

Agents extrapolate patterns from what they observe. Inconsistent code produces inconsistent agent output — the case for [convention over configuration](../../instructions/convention-over-configuration.md). If three modules do the same thing three different ways, an agent writing a fourth will pick one arbitrarily, or invent a fourth way.

### Decision comments

Agents revert intentional choices when they do not know the choice was intentional. A comment that explains why an unusual approach was taken — "Using X instead of Y because Y does not handle Z" — survives context resets and stops agents from "fixing" deliberate decisions.

### Directory structure

Agents navigate by convention, one item on the [repository bootstrap checklist](../../workflows/repository-bootstrap-checklist.md). A clear, predictable directory structure lets agents work out where new files belong without asking. Flat directories with mixed concerns force agents to guess.

### Project instructions

[AGENTS.md and equivalent project instruction files](https://agents.md) provide [non-discoverable context](../../context-engineering/discoverable-vs-nondiscoverable-context.md): decisions you cannot infer from code alone. These cover architecture choices, external constraints, and "do not do X because" rules. The AGENTS.md format is now an [open standard stewarded by the Linux Foundation's Agentic AI Foundation](https://www.infoq.com/news/2025/08/agents-md/), with wide adoption across coding-agent tools.

## Readiness signals

| Signal | Agent-Friendly | Agent-Hostile |
|--------|---------------|---------------|
| Types | Strict, complete | `any`, untyped |
| Tests | High coverage, meaningful | None or low coverage |
| Patterns | Consistent across modules | Mixed, inconsistent |
| Comments | Decision points documented | None |
| Files | Small, single-responsibility | Large, mixed-concern |
| Project instructions | Present and current | Absent |

## Compounding investment

Improving codebase readiness benefits agents and human developers in the same way — it is the same work. Adding types, writing tests, and documenting decisions are not agent-specific investments. They pay off whether or not an agent is involved.

## When readiness investment backfires

Readiness work has real costs and does not always win out. Consider deferring it when one of these holds:

- The code is throwaway. Prototypes, spikes, and one-off scripts may never survive long enough to repay the investment. Strict types and test scaffolding slow the exploration loop that [agent-driven greenfield work](../../workflows/agent-driven-greenfield.md) depends on.
- Patterns are premature. Locking in conventions before you understand the shape of the problem produces rigid scaffolding that agents then faithfully extend in the wrong direction. Early code is often better left malleable.
- The codebase is large enough that local readiness does not help. Pattern-matching breaks down across enterprise codebases with hundreds of thousands of files, however clean any single module is ([Qodo, 2025](https://www.qodo.ai/reports/state-of-ai-code-quality/)). Readiness is necessary but not sufficient at scale: retrieval, sub-agents, and architectural boundaries carry more weight than local hygiene.
- Documentation drifts faster than it helps. Large AGENTS.md files and verbose decision comments that go stale produce false confidence — agents trust out-of-date guidance and make it worse. If you cannot maintain the prose, terser is safer.

## Example

The two TypeScript snippets below show the same utility function before and after codebase readiness improvements. The agent-hostile version gives an agent nothing to pattern-match: no types, no test, no explanation of the deliberate behavior.

```typescript
// Before: agent-hostile
// No types, no tests, no decision comment
export function paginate(items, page, size) {
  return items.slice((page - 1) * size, page * size);
}
```

```typescript
// After: agent-friendly
/**
 * Returns a single page of items from a zero-indexed array.
 *
 * NOTE: `page` is 1-based (first page = 1), not 0-based.
 * This matches the API contract defined in docs/conventions/pagination.md.
 * Do not change to 0-based without updating the API contract first.
 */
export function paginate<T>(items: T[], page: number, pageSize: number): T[] {
  if (page < 1) throw new RangeError(`page must be >= 1, got ${page}`);
  if (pageSize < 1) throw new RangeError(`pageSize must be >= 1, got ${pageSize}`);
  return items.slice((page - 1) * pageSize, page * pageSize);
}
```

```typescript
// paginate.test.ts
import { paginate } from "./paginate";

test("returns correct slice for page 1", () => {
  expect(paginate([1, 2, 3, 4, 5], 1, 2)).toEqual([1, 2]);
});

test("returns correct slice for page 2", () => {
  expect(paginate([1, 2, 3, 4, 5], 2, 2)).toEqual([3, 4]);
});

test("throws on zero page", () => {
  expect(() => paginate([], 0, 10)).toThrow(RangeError);
});
```

The decision comment explains the 1-based convention and where the contract lives. An agent extending or refactoring this function will preserve the behavior rather than silently switching to 0-based indexing because "that is the usual convention".

## Key Takeaways

- Agent output quality correlates with codebase quality — weak types, no tests, and inconsistent patterns produce worse agent output.
- Decision comments prevent agents from reverting intentional choices — the [non-discoverable context](../../context-engineering/discoverable-vs-nondiscoverable-context.md) code alone cannot convey.
- Consistent patterns give agents correct examples to extrapolate from.
- Improving codebase readiness for agents and improving it for humans are the same task.

## Related

- [Agent Backpressure](agent-backpressure.md)
- [Convention Over Configuration](../../instructions/convention-over-configuration.md)
- [The Ralph Wiggum Loop](../../loop-engineering/ralph-wiggum-loop.md)
- [Getting Started: Setting Up Your Instruction File](../../instructions/getting-started-instruction-files.md)
- [Agent-Driven Greenfield Projects](../../workflows/agent-driven-greenfield.md)
- [Repository Bootstrap Checklist](../../workflows/repository-bootstrap-checklist.md)
- [Lay the Architectural Foundation First](../../workflows/architectural-foundation-first.md)
