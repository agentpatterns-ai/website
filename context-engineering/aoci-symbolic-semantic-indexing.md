---
title: "AOCI: Symbolic-Semantic Repository Indexing"
term: "AOCI"
description: "A persistent, query-independent blueprint pairing architectural coordinates with semantic content. It's read whole before any task, distinct from on-demand retrieval and token-fitted repo maps."
aliases:
  - AOCI
  - AI-oriented code indexing
  - symbolic-semantic indexing
tags:
  - context-engineering
  - agent-design
  - tool-agnostic
  - rag
  - arxiv
last_reviewed: 2026-06-13
maturity: emerging
---

# AOCI: Symbolic-Semantic Repository Indexing

> A persistent repository blueprint pairing each entry's symbolic architectural coordinates with semantic content, read whole before any task to give the agent global structure.

Canonical web edition: https://agentpatterns.ai/context-engineering/aoci-symbolic-semantic-indexing/ · CC BY 4.0

## The orientation problem AOCI targets

Retrieval, summarization, and agent exploration each build a different view at query time. The view varies between runs, and what persists is usually ad-hoc. Without global repository structure, agents focus narrowly on specific files and settle into local optimums. ([Liu et al., 2026](https://arxiv.org/abs/2605.02421); [Preprints 202510.0924](https://www.preprints.org/manuscript/202510.0924))

AOCI (AI-Oriented Code Indexing) inverts this. You build the index once. It persists across runs, stays query-independent, and the agent reads it whole before the task begins. ([Liu et al., 2026](https://arxiv.org/abs/2605.02421))

## The symbolic-semantic split

Each AOCI entry has two components:

| Component | Purpose | Example content |
|-----------|---------|-----------------|
| Symbolic | Architectural coordinates — where this thing sits in the system | Module path, layer, dependencies, public surface |
| Semantic | What it does and why — function, constraints, key design decisions | Role, invariants, error model, intended consumers |

An AST or call-graph extractor produces the symbolic component. An architect writes the semantic component in an ADR. AOCI's contribution is to treat them as a single artifact the LLM reads together. ([Liu et al., 2026](https://arxiv.org/abs/2605.02421))

```mermaid
graph TD
    R[Repository] -->|once, offline| I[AOCI Index]
    I -->|read whole| A[Agent context]
    A --> T[Task: edit, debug, review]

    Q[Query-time retrieval] -.->|per-task views, vary between runs| T

    style I fill:#2c3e50,color:#fff
    style Q stroke-dasharray: 5 5
```

## How it differs from adjacent approaches

AOCI sits alongside two patterns already on this site:

| Approach | When the index is built | What enters context | Best when |
|----------|------------------------|---------------------|-----------|
| AOCI blueprint | Once, offline; persistent | The whole index, read in a single pass before any task | Stable architecture; agent needs global frame before local edits |
| [Repository Map](repository-map-pattern.md) (tree-sitter + PageRank) | Per session, token-fitted | Top-ranked symbols sized to a budget; ranking is task-personalized | Large stable codebases; need cross-file orientation under tight token budgets |
| [Repository-Level Retrieval](repository-level-retrieval-code-generation.md) | Per query | Top-k chunks scored against the current task | The relevant slice is small and the task is well-specified |
| Agentic search (Claude Code's choice) | Never — no index | Whatever the agent fetches via Glob, Grep, Read | Living repos where freshness matters more than structure ([Vadim, 2025](https://vadim.blog/claude-code-no-indexing)) |

The repo map is still query-shaped (PageRank personalization weights files being edited). RAG is fully query-shaped. AOCI is query-independent. The same index serves every task, which is the point.

## Reported results

In the AOCI paper's evaluation across 4 projects, 3 LLMs, and 6 context conditions (2,160 evaluations), AOCI ranked second only to a theoretical upper-bound oracle. On 19 industrial tasks across 5 systems, AOCI produced zero final-state defects. Mainstream agent-based tools introduced defects in 12 tasks and consumed 4 to 130x more tokens (p < 0.001). The performance gap widens with task complexity. ([Liu et al., 2026](https://arxiv.org/abs/2605.02421v1))

These figures come from one team's evaluation and are not yet independently replicated. Treat them as a directional signal, not a settled benchmark.

Independent counter-evidence points the other way. The strongest independent benchmark of this category reaches the opposite conclusion. Gloaguen et al. evaluated AGENTS.md-style files (persistent context read before the task, the family AOCI belongs to) across SWE-bench Lite and CTXbench. They found these files did not significantly change task success versus no repository context, while raising inference cost over 20% on average as agents explored and tested more. Auto-generated files lowered success by 0.5% on SWE-bench Lite and 2% on CTXbench (p=87% and p=37%); human-written ones gained 2.4% on CTXbench (p=21%) at up to 19% more cost ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988v3); covered in [Evaluating AGENTS.md](../instructions/evaluating-agents-md-context-files.md)). AOCI was not tested directly but sits squarely in that read-whole category. Weigh its favorable single-source numbers against this signal before adopting.

## When this backfires

- Rapidly-changing monorepos — index decay outpaces rebuild cadence, so the blueprint misleads more than it orients. The same failure mode flagged for [tree-sitter repo maps](repository-map-pattern.md#when-this-backfires) applies, and is worse here because the AOCI artifact is heavier to rebuild.
- Heavy metaprogramming or runtime code generation — symbolic extraction misses methods generated by Rails `method_missing`, Python metaclasses, or macro-heavy Rust, so the symbolic half of every entry lies.
- Small or flat codebases — under about 20 files the agent can read the whole repo directly, so a separate blueprint adds cost without orientation gain.
- Large-context models on medium repos — when the model can hold the codebase plus task in context, AOCI's compression adds truncation risk for no benefit.
- Single-source evidence — the strong reported numbers come from one paper, so teams adopting on those numbers alone are extrapolating from one team's setup.

## Example

A representative AOCI entry for an authentication service in a Python monorepo might look like:

```yaml
# Symbolic component — architectural coordinates
path: src/auth/auth_service.py
layer: domain-service
imports: [src/models/user, src/crypto/jwt, src/config]
public_surface:
  - AuthService.authenticate(user_id, token) -> AuthResult
  - AuthService.refresh_token(token) -> TokenPair
  - AuthService.revoke_session(session_id) -> None

# Semantic component — function and constraints
role: "Sole entry point for credential verification and session lifecycle"
invariants:
  - "All authenticate() calls must go through rate-limit middleware"
  - "Tokens are signed with the active key only; previous keys verify but never sign"
error_model: "Returns AuthResult with explicit failure reason; never raises on bad credentials"
intended_consumers: [AuthMiddleware, AdminPanel.session_admin]
design_decisions:
  - "Sessions are server-side; tokens are opaque references, not JWT claims"
```

An agent reading this before any task knows the architectural role, the invariants it must preserve, and the consumers whose contract it must not break. It gets all of that without retrieving a line of implementation, and fetches the implementation on demand once it decides which file to edit.

## Key Takeaways

- AOCI's index has two owners: an AST or call-graph extractor produces the symbolic half automatically, and an architect writes the semantic half by hand in an ADR.
- Each entry pairs symbolic architectural coordinates with semantic content describing function and constraints — both halves are required.
- Position AOCI as a third option alongside agentic search and [per-query retrieval](repository-level-retrieval-code-generation.md). Choose by codebase stability, repo size, and model context window.
- Reported results are strong but single-source, and independent counter-evidence exists for the same file family. Verify before you adopt, not after.

## Related

- [Repository Map Pattern](repository-map-pattern.md) — token-fitted symbol map; same orientation goal, different artifact and lifecycle
- [Repository-Level Retrieval for Code Generation](repository-level-retrieval-code-generation.md) — per-query retrieval strategies AOCI sits beside
- [Semantic Context Loading](semantic-context-loading.md) — LSP-driven symbol navigation as a complement once the agent locates a target
- [Seeding Agent Context](seeding-agent-context.md) — codebase-side breadcrumbs that play the same orientation role for agentic-search agents
- [Layered Context Architecture](layered-context-architecture.md) — where a persistent blueprint fits among other context sources
- [Discoverable vs Non-Discoverable Context](discoverable-vs-nondiscoverable-context.md) — what belongs in a persistent artifact vs. left for the agent to find
