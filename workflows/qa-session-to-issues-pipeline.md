---
title: "Automate GitHub Issue Creation from QA Notes (QA Session to Issues Pipeline)"
term: "QA Session to Issues Pipeline"
description: "A multi-stage AI agent pipeline turns raw QA session documents into context-rich GitHub issues via deduplication, codebase investigation, and filtering."
tags:
  - workflows
  - testing-verification
  - tool-agnostic
  - agent-design
last_reviewed: 2026-06-12
maturity: established
---

# Automate GitHub Issue Creation from QA Notes (QA Session to Issues Pipeline)

> A multi-stage agent pipeline turns raw QA session documents into context-rich GitHub issues through deduplication, codebase investigation, and quality filtering.

Canonical web edition: https://agentpatterns.ai/workflows/qa-session-to-issues-pipeline/ · CC BY 4.0

Unlike [continuous triage](continuous-triage.md), this pipeline runs before issues exist. It converts unstructured QA notes, recordings, and bug reports into a smaller set of well-formed, codebase-anchored issues for human review.

## What codebase investigation adds

Without investigation, the pipeline just reformats raw notes. The codebase investigation stage is the discriminating filter. Each candidate issue gains relevant files, recent commits, and reproduction signals before the quality filter runs. That investigation is what separates the output from a plain reformatting pass.

The GitHub Security Lab's Taskflow Agent demonstrated the filtering benefit at scale: across 40+ repositories it generated 1,003 suggestions, narrowed those to 139 labeled potential vulnerabilities, and after manual review reported 19 as impactful — roughly 30 real-world vulnerabilities surfaced since August ([GitHub Security Lab](https://github.blog/security/ai-supported-vulnerability-triage-with-the-github-security-lab-taskflow-agent/)). The aggressive funnel is the point: most candidates never reach a human.

## Pipeline stages

```mermaid
graph TD
    A[QA Session Document] --> B[Stage 1: Extract Candidates]
    B --> C[Stage 2: Deduplicate & Cluster]
    C --> D[Stage 3: Investigate Codebase]
    D --> E[Stage 4: Quality Filter]
    E -->|Pass| F[Stage 5: Enrich & Draft]
    E -->|Drop| G[Discarded]
    F --> H[Stage 6: Create Issues]
```

### Stage 1: Extract candidates

Parse the QA session document and extract discrete candidate issues — each with a description, reproduction context, and severity signal. The prompt aims for breadth: capture every distinct item without auditing.

Output: a structured list of candidates with no filtering applied.

### Stage 2: Deduplicate and cluster

Group [related candidates](semantic-issue-search-natural-language.md) (same component, same symptom) into clusters. Merge the duplicates. Each cluster elects a single representative. This stage runs before codebase investigation to avoid wasting tokens on redundant lookups.

Output: a deduplicated candidate list with cluster membership noted.

### Stage 3: Investigate codebase

For each candidate, a fresh context window receives:

- The candidate description
- Tool access to search the codebase

The agent identifies relevant files, locates recent changes (`git log` / `git blame`), and tries to reproduce the failure path. This stage is the discriminating filter. Candidates that cannot be anchored to specific code paths are weak signal.

Output: each candidate annotated with file paths, recent commits, and reproduction confidence.

### Stage 4: Quality filter

A separate prompt evaluates the enriched candidates against explicit criteria:

| Criterion | Keep | Drop |
|-----------|------|------|
| Codebase anchor | File paths found | No relevant files located |
| Reproduction signal | Concrete path identified | Speculation only |
| Not already tracked | Not in open issues | Duplicate of existing issue |
| Severity | P0–P2 | Cosmetic or out-of-scope |

Discard candidates that fail the filter, and log the reason. Run this stage as a fresh context, not as a continuation of the investigation stage. A fresh context stops the investigator from validating its own findings ([Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)).

### Stage 5: Enrich and draft issue bodies

Passed candidates receive a structured issue body:

- Summary (1–2 sentences)
- Reproduction steps (numbered, concrete)
- Relevant files and line references
- Recent commits that may be causally related
- Suggested labels and assignments

Output: draft issue bodies in GitHub-compatible Markdown.

### Stage 6: Create issues

Bulk-create the drafted issues through the GitHub API, applying labels and assignments from the draft. Add a summary comment on the original QA session document that links to each created issue.

## Design decisions

Fresh context per stage. Each stage receives only the output of the prior stage, not the accumulated chain. This prevents context exhaustion on long QA documents and reduces stage-to-stage noise. The GitHub Security Lab Taskflow pipeline stores intermediate results in a database between stages rather than passing through a single prompt ([GitHub Security Lab](https://github.blog/security/ai-supported-vulnerability-triage-with-the-github-security-lab-taskflow-agent/)). See [Loop Strategy Spectrum](../loop-engineering/loop-strategy-spectrum.md) for when fresh context or accumulated context is the right choice.

Separate investigator and filter. The agent that performs codebase investigation should not be the same prompt that makes the keep or drop decision. A fresh context evaluating the annotated candidates works as triage, not self-validation — directly analogous to the audit stage in the [vulnerability triage pipeline](ai-powered-vulnerability-triage.md).

Parallel investigation. Codebase investigation is embarrassingly parallel: each candidate is independent. Use the [orchestrator-worker pattern](../patterns/multi-agent/orchestrator-worker.md) to fan out Stage 3 across candidates, then gather results before Stage 4 ([Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)).

Start simple. Google ADK's recommendation applies directly: "Do not build a nested loop system on day one. Start with a sequential chain, debug it, and then add complexity." ([Google: ADK Multi-Agent Patterns](https://developers.googleblog.com/developers-guide-to-multi-agent-patterns-in-adk/)). A 3-stage collapse (extract → investigate → create) is a valid starting point before you add deduplication and quality filter stages.

## Collapsing the pipeline

The 6-stage shape is descriptive. In practice:

| Collapsed | Expanded |
|-----------|----------|
| Extract + Deduplicate | Stages 1–2 |
| Investigate + Filter | Stages 3–4 |
| Enrich + Create | Stages 5–6 |

Start at 3 stages. Add the deduplication stage when duplicate candidates become a recurring problem. Add the separate filter stage when investigation quality is high enough that a fresh evaluator adds signal.

## When automation backfires

A skilled triager working a small QA session can produce better-anchored issues in under an hour than this pipeline will, with no orchestration cost. The pipeline pays off on sustained volume. If your sessions are small or your triager is strong, the setup tax dominates.

The pipeline is the worse choice under these specific conditions:

- Small batches. Fewer than roughly 10 candidates per session: deduplication and fresh-context fan-out add more overhead than they save compared with a direct human pass.
- Low codebase-anchor yield. If most QA observations are UX, copy, or process complaints rather than code-path failures, Stage 3 rejects nearly everything and the pipeline becomes an expensive filter for issues a human would have classified on sight.
- Unstable component boundaries. Active refactors invalidate `git log` and path-based investigation — recent commits and file locations referenced by Stage 3 mislead rather than inform.
- Tight dedup thresholds. Stage 2 can collapse distinct bugs with similar symptoms (two different race conditions that both surface as "payment timeout"), silently destroying signal before Stage 3 runs.
- Non-deterministic agents handling related tasks. When the same pipeline also closes, assigns, or escalates issues, implicit assumptions about state and ordering compound across stages ([GitHub: Multi-agent workflows often fail](https://github.blog/ai-and-ml/generative-ai/multi-agent-workflows-often-fail-heres-how-to-engineer-ones-that-dont/)).

## Example

A team runs a QA session against a React + Node API and records 18 observations in a shared document. The pipeline uses Claude Code with GitHub tool access to process them:

Stage 1 — Extract. The agent parses the QA document and produces 18 candidate objects:

```json
{ "id": "C-07", "summary": "Checkout fails silently when cart contains expired promo",
  "reproduction": "Add promo SUMMER24, wait for expiry, click checkout",
  "severity": "P1", "component": "checkout" }
```

Stage 2 — Deduplicate. Three candidates describe the same symptom (payment timeout on slow connections). The agent clusters them and elects a single representative. Result: 15 unique candidates.

Stage 3 — Investigate. Each candidate is dispatched to a fresh agent context with codebase search tools. For C-07, the investigator runs:

```bash
# Find checkout handler
grep -rn "applyPromo\|validatePromo" src/
# Check recent changes
git log --oneline -10 -- src/checkout/promo.ts
```

The agent locates `src/checkout/promo.ts:142` where `isExpired()` returns silently instead of throwing, and identifies commit `a3f91bc` ("skip promo validation for speed") as the likely cause. Nine of 15 candidates get anchored to specific files and commits.

Stage 4 — Filter. A separate agent evaluates each annotated candidate. Six of the unanchored candidates are dropped (no codebase evidence or cosmetic-only). Result: 6 candidates pass.

Stage 5 — Enrich and Stage 6 — Create. The surviving candidates become GitHub issues through the API:

```bash
gh issue create \
  --title "Checkout fails silently with expired promo code" \
  --label "bug,P1,checkout" \
  --body "## Summary
Silent failure when cart contains expired promo code.

## Reproduction
1. Add promo code SUMMER24 to cart
2. Wait for promo expiry (or mock expiry in test env)
3. Click checkout — no error displayed, order not submitted

## Relevant code
- src/checkout/promo.ts:142 — isExpired() returns without throwing
- Introduced in a3f91bc (skip promo validation for speed)

## Suggested fix
Throw PromoExpiredError in isExpired() and handle in checkout flow."
```

Human review covers 6 issues instead of 18 raw notes. Each issue includes the files to inspect and the commit that likely introduced the problem.

## Key Takeaways

- The codebase investigation stage is the discriminating filter — without it, the pipeline is a reformatter
- Use fresh context windows per stage; store intermediate results in structured form rather than passing accumulated chains
- Separate the investigator from the quality filter to avoid self-validation
- Fan out Stage 3 in parallel across candidates — each lookup is independent
- Start with 3 collapsed stages; add deduplication and filter stages incrementally

## Related

- [Continuous Triage](continuous-triage.md) — automates processing of already-filed issues; this pipeline generates those issues from raw QA artifacts
- [Semantic Issue Search from Chat vs Query Syntax](semantic-issue-search-natural-language.md) — the find-before-create dedup step that keeps this pipeline from filing duplicate issues
- [AI-Powered Vulnerability Triage](ai-powered-vulnerability-triage.md) — analogous 3-stage pipeline for security analysis; the fresh-context-per-stage and separate-audit principles apply directly
- [Issue-to-PR Delegation Pipeline](issue-to-pr-delegation-pipeline.md) — what happens after issues are created
- [Oracle Task Decomposition](../patterns/multi-agent/oracle-task-decomposition.md)
- [LLM-as-Judge Evaluation](llm-as-judge-evaluation.md)
- [Parallel Agent Sessions](parallel-agent-sessions.md)
