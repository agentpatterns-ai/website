---
title: "Contractual Skill Files: Inspectable SKILL.md for Enterprise Agents"
term: "Contractual Skill Files"
description: "Structure SKILL.md files as readable task contracts with named fields for permissions, evidence, and approvals — when audit beats churn."
aliases:
  - contractual skills
  - GovernSpec skill framework
  - skill contracts
tags:
  - instructions
  - tool-agnostic
  - skills
  - arxiv
last_reviewed: 2026-06-02
maturity: emerging
---

# Contractual Skill Files

> Structure `SKILL.md` as a fixed schema of governance fields when enterprise audit and multi-author review are the bottleneck — never as a runtime safety mechanism.

Canonical web edition: https://agentpatterns.ai/instructions/contractual-skill-files/ · CC BY 4.0

Contractual skill files are `SKILL.md` documents organized as a fixed schema of governance fields rather than free-form prose. The schema lets reviewers and downstream tools find intent, boundaries, and acceptance criteria without reading the whole file. In the framework's own evaluation, contractual structure beat no-skill and minimal-skill baselines on every model tested. But gains over information-rich plain skills were "small and mixed" — the framework improves checkability and maintainability rather than raw generation quality ([Liu, 2026](https://arxiv.org/abs/2605.22634)).

## When this pattern applies

The contractual structure is worth its overhead under specific conditions ([Liu, 2026](https://arxiv.org/abs/2605.22634)):

- Enterprise audit contexts — reviewers, compliance, or security teams must find permissions, evidence requirements, and approval points without reading every skill end-to-end.
- Multi-author skill libraries — when several engineers write skills, a fixed schema keeps the inspection surface consistent across authors.
- Skills that touch high-risk tools — the framework's tool-calling experiments showed contractual skills usually reduce high-risk tool attempts across eight models, and the paper is explicit that they do not replace runtime tool guardrails ([Liu, 2026](https://arxiv.org/abs/2605.22634v2)).

If none of these apply, plain expanded skills perform comparably and cost less to maintain.

## The nine fields

The framework defines nine inspectable fields. Each answers a question a reviewer would otherwise have to infer ([Liu, 2026](https://arxiv.org/abs/2605.22634)):

| Field | Question it answers |
|-------|---------------------|
| Goals | What outcome counts as success |
| Input boundaries | What the skill accepts; what it rejects |
| Permissions | Which tools, paths, or APIs the skill may touch |
| Evidence requirements | What sources the skill must cite or verify |
| Output contract | The shape, fields, and format of the produced artifact |
| Quality criteria | What "good" looks like for the output |
| Verification steps | How the skill (or a downstream check) confirms the output |
| Human approval points | Where execution pauses for sign-off |
| Handoff rules | How the skill passes control to another skill or human |

Fields stay readable in markdown; they are not a YAML schema. The framework separates contractual skills from GovernSpec YAML contracts, MCP surfaces, tool adapters, runtime guardrails, tracing, and evals — each layer has different observability properties ([Liu, 2026](https://arxiv.org/abs/2605.22634)).

## Why it works

Contractual fields turn tacit skill assumptions into typed inspection surfaces. A reviewer finds the `permissions` block, `verification steps`, and `human approval points` without reading every paragraph. Automated tools do the same for cross-skill comparison and adapter compatibility. The framework's evaluation reports the mechanism cleanly: gains concentrate in checkability and maintainability, not output quality. Output quality still depends on model capability and runtime feedback ([Liu, 2026](https://arxiv.org/abs/2605.22634)).

The same mechanism underlies typed-debt detection at library scale: SkillOps requires typed precondition, operation, artifact, validator, and failure fields so redundancy, supersession, and type compatibility are machine-checkable — without that structure, detection collapses to body-hash comparison and string similarity over descriptions ([SkillOps, arXiv:2605.13716](https://arxiv.org/abs/2605.13716)).

## When this backfires

- Treated as enforcement. A `permissions:` field listing `git push` does not stop a runtime call. The framework states contractual skills are "most useful as a governance layer for making task intent, boundaries, and acceptance criteria explicit, rather than as a standalone safety mechanism" ([Liu, 2026](https://arxiv.org/abs/2605.22634v2)). Reading them otherwise produces false assurance and skipped runtime guardrails.
- Small teams with mature review. When engineers already read every skill before merge, the fixed schema adds maintenance overhead without changing what reviewers catch.
- Greenfield prototyping. Skills that change weekly outpace any fixed schema. Minimal-skill baselines are enough until the skill stabilizes.
- Compliance overload. The added field surface raises the rule count a model must honor. The [instruction compliance ceiling](instruction-compliance-ceiling.md) shows compliance degrades as rule count grows — more fields can produce more omission errors, not fewer.
- Library-level debt. Contractual fields multiply the surface where redundant clones, stale dependencies, and type mismatches accumulate. The library needs its own detectors and named actions ([SkillOps, arXiv:2605.13716](https://arxiv.org/abs/2605.13716)).

In the SEFZ study, 29.9% of 402 deployed `SKILL.md` files silently violated their own declared natural-language rules on benign inputs ([arXiv:2605.13044](https://arxiv.org/abs/2605.13044v1)). Restructuring those rules into named fields does not, on its own, make them honored at runtime.

## Where it sits in the stack

The paper separates contractual skills from neighboring layers ([Liu, 2026](https://arxiv.org/abs/2605.22634)):

```mermaid
graph TD
    A[Contractual SKILL.md<br>readable, static] --> E[Agent execution]
    B[GovernSpec YAML contracts<br>machine-checkable] --> E
    C[MCP surfaces + tool adapters] --> E
    D[Runtime guardrails<br>tracing + evals] --> E
    A -.documents.-> C
    A -.documents.-> D
    D -.enforces.-> E
```

The contractual layer documents intent; enforcement lives in runtime guardrails, validators, and skill evals. A team that invests only in the contractual layer has documented governance, not enforced it.

## Example: a permissions field that documents, not enforces

```markdown
## Permissions
- Reads: `docs/**/*.md`, `scripts/lint-page.py`
- Writes: `docs/**/*.md` (no other paths)
- Tools: `Read`, `Edit`, `Grep`, `Bash(uv run python scripts/lint-page.py:*)`
- Forbidden: `git push`, `git rebase`, network egress

## Verification
- After every edit, run `uv run python scripts/lint-page.py --check <file>`
- Block on any HIGH severity finding
```

The block is readable, locatable, and reviewable in five seconds. It enforces nothing — a runtime hook or harness deny rule does the actual stopping. The contractual fields document what the runtime layer must enforce.

## Key Takeaways

- Contractual fields raise checkability and maintainability, not output quality — the framework's own evaluation found gains over information-rich plain skills were small and mixed ([Liu, 2026](https://arxiv.org/abs/2605.22634)).
- Apply the pattern when audit, multi-author review, or high-risk tool surface make inspectability the bottleneck; skip it when skills are stable and small-team.
- Never read a contractual field as enforcement — runtime tool guardrails are still required ([Liu, 2026](https://arxiv.org/abs/2605.22634)).
- The nine fields are an authoring convention, not a YAML schema; keep them readable.
- Pair with library-time maintenance and skill evals — contractual structure does not detect runtime violations on its own ([arXiv:2605.13044](https://arxiv.org/abs/2605.13044)).

## Related

- [Skill File Linting](skill-file-linting.md) — the three mechanical checks that catch most structural defects before a governance schema is worth adding
- [Per-Step Preconditions and Postconditions in Skill Files](per-step-skill-preconditions.md) — the per-step layer under the nine fields, where declared intent becomes comparable against implementation
- [Typed Pseudocode for Skill Libraries](typed-pseudocode-skill-libraries.md) — the same typed-field idea aimed at execution correctness instead of audit, where the measured gain came from the invocation template rather than the schema
- [Skill Library Technical Debt](../tool-engineering/skill-library-technical-debt.md) — library-time maintenance signals and named actions that complement per-skill contracts
- [Skill Specification Violation Fuzzing](../verification/skill-specification-violation-fuzzing.md) — empirical evidence that declared rules silently fail on benign inputs; the testing layer contractual fields do not replace
- [Skill Evals](../verification/skill-evals.md) — paired with-skill versus baseline runs that measure whether the contract actually produces the claimed behavior
- [The Specification as Prompt](specification-as-prompt.md) — using formal artifacts as agent instructions; the contractual fields are a lighter-weight cousin for skills
- [The Instruction Compliance Ceiling](instruction-compliance-ceiling.md) — why adding more rule fields can worsen, not improve, compliance
