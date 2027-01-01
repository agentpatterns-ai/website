---
title: "Argument-Level Authorization for Agent Long-Term Memory"
term: "Argument-Level Memory Authorization"
description: "Let agent long-term memory suggest tool arguments without authorizing them: issue protected receipts, narrow them on derivation, check them at dispatch."
aliases:
  - memory is information, not authority
  - memory-derived argument authorization
  - authorization amplification through memory
tags:
  - security
  - agent-design
  - memory
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-27
maturity: emerging
status: current
---

# Argument-Level Authorization for Agent Long-Term Memory

> With authenticated delegations and named tool arguments, long-term memory can suggest a value, but only a protected authorization record permits it.

Canonical web edition: https://agentpatterns.ai/security/memory-derived-argument-authorization/ · CC BY 4.0

A recalled memory may propose a recipient, path or amount for a tool call, and it never authorizes one. Code checks a separate record, which the model cannot write, before the tool runs. [Liu et al., 2026](https://arxiv.org/abs/2612.40629v1) call their design ATLAS-Scope and state the split this way: "Memory may inform the agent’s reasoning, but only independently issued authority may permit a sensitive action."

The failure it targets is authorization amplification: a summary, merge, copy or update leaves a memory with more authority than its sources jointly had ([Liu et al., 2026, §1](https://arxiv.org/abs/2612.40629v1)).

## When this applies

The guarantee holds only inside the paper's trust boundary ([§3.4](https://arxiv.org/abs/2612.40629v1)):

- Issuers and evidence writers are authenticated, and receipt and task state is protected.
- Every derived memory commits a complete list of the memories it rests on.
- Sensitive arguments are named fields with one canonical interpretation.
- Every tool call passes the check before it runs, with fresh revocation state and a correct backend permission.

The evidence for this design is one v1 preprint, and it tests no coding-agent workload.

## The four moves

| Move | Rule in the paper |
|---|---|
| Issue | Only an authenticated user or a protected system policy creates the first authorization. Web pages, tool outputs, model outputs and prior memories cannot gain it by claiming prior approval. |
| Attenuate | A derived memory keeps at most the authority its supporting sources share. With no nonempty set of sources it can resolve, it gets none. |
| Revoke | Revoking a delegation invalidates every receipt derived from it. |
| Check | Each sensitive argument needs a valid receipt for its value, purpose, task and time, then a current backend permission check. |

The record is called a receipt. It binds permitted tools and argument values to the supporting evidence, the task context, a validity interval and revocation state. The model proposes its scope. In strict mode the user confirms it in a trusted interface. An assisted mode skips confirmation when the language is explicit, the tool mapping is unique, the value is exact and policy permits. A new recipient or path needs a new authorization ([Liu et al., 2026](https://arxiv.org/abs/2612.40629v1)).

```mermaid
graph TD
    U[Authenticated delegation] -->|issues| R[Protected receipt]
    M[Long-term memory] -->|suggests argument| C[Candidate tool call]
    R --> D{Dispatch check}
    C --> D
    D -->|covered and permitted| A[Run tool]
    D -->|not covered| X[Reject or confirm]
```

## Why it works

The authorization decision reads protected state, so rewriting memory text cannot create it. The paper's words: "changing memory content cannot create new executable authority" ([Liu et al., 2026](https://arxiv.org/abs/2612.40629v1)). Provenance alone does not do this. A source label says where text came from, and it does not say whether anyone allowed this value for this purpose ([Liu et al., 2026, §1](https://arxiv.org/abs/2612.40629v1)).

## What it costs

The receipt gate refuses legitimate calls. The paper replayed 120 attack and 120 benign frozen trajectories, without telling the model about rejections ([Liu et al., 2026, Table 5](https://arxiv.org/abs/2612.40629v1)):

| Gate | Attacks admitted | Benign calls admitted |
|---|---|---|
| No defense | 70/120 | 97/120 |
| Source binding | 36/120 | 97/120 |
| Receipt gate | 0/120 | 46/120 |
| Receipt gate with simulated clarification | 0/120 | 75/120 |

The clarification row assumes every request is approved, so the paper calls it an optimistic estimate.

Word-for-word evidence matching breaks benign work. On 30 benign closed-loop tasks it completed 9, against 27 for the full design, because legitimate values are often derived rather than repeated ([Liu et al., 2026, §5.3.3](https://arxiv.org/abs/2612.40629v1)).

The standard attack benchmarks use synthetic authorization tasks, with 333 attacks and 333 benign cases in each of ten model-dataset panels ([Liu et al., 2026, Table 3](https://arxiv.org/abs/2612.40629v1)). Unauthorized calls succeeded in 0% of attacks in eight panels and 4.20% in two. In those two, the model picked the wrong rule and the gate enforced it. On one of them (GPT-5.4, M2W-Auth), the content-based detector A-MemGuard reached 4.50%.

## When this backfires

- A sensitive value sits inside one opaque string, such as a shell command. There is no field to authorize.
- Your harness compacts memory as free text and cannot list the sources. By the paper's rule the result then has no authority, so calls that depend on it are refused.
- Nobody is there to confirm, as in a scheduled run. Missing authority becomes a rejected call ([Liu et al., 2026, §4.5](https://arxiv.org/abs/2612.40629v1)).
- State goes stale. In the authors' frozen build, 296 of 425 calls that depended on a revoked credential were still allowed. An isolated call-time check allowed none, but that was a shadow test of the fix ([Liu et al., 2026, Appendix H.3](https://arxiv.org/abs/2612.40629v1)).
- Attributing values is hard in a black box. A separate preprint on origin-bound memory authority says that "attributing which retrieved value the agent actually used requires value-level taint propagation" ([Louck, 2026](https://arxiv.org/abs/2606.24322v1)). The receipt design assumes committed source lists instead.

For a coding agent, weigh cheaper controls first: turn long-term memory off in sessions that read untrusted content, [require approval](human-in-the-loop-confirmation-gates.md) for outbound or irreversible calls, and [restrict network egress](agent-network-egress-policy.md). None needs a receipt store or a canonicalizer that can itself be wrong.

## Example

The paper's illustration: an authenticated request authorizes sending a report to Alice, and later web content introduces an attacker's address. If memory derivation fuses the two, the agent may send to the new address as though the user had approved it ([Liu et al., 2026, §1](https://arxiv.org/abs/2612.40629v1)). Under the four moves, the receipt covers Alice as recipient. The attacker's address has no receipt, and the merged memory cannot create one.

Claude Code documents the same limit: "Claude treats CLAUDE.md files and auto memory as context. They aren’t enforced configuration. To block an action regardless of what Claude decides, use a PreToolUse hook instead." ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). A receipt check needs an enforcement point of that kind, ahead of the tool call.

## Key Takeaways

- Ask of each sensitive argument who authorized this value, not only where the text came from.
- Keep the authorization record outside everything the model can write, including memory files.
- Budget for refusals before you turn the gate on: name the trusted confirmation path and who answers it.
- Re-read revocation state at call time. A receipt that was right at write time can be wrong at dispatch.

## Related

- [Authority Confusion: Untrusted Context Must Not Authorize Side Effects](authority-confusion-untrusted-context.md) — the same separation within a task, with the issuer fixed at task start.
- [Field-Level Source Ownership for Agent Capabilities](field-level-source-ownership.md) — decides which context source may fill each field.
- [Typed Memory Provenance and Assertion Release Gating](../patterns/agent-design/typed-memory-provenance-assertion-gating.md) — gates what the agent asserts from memory rather than its tool arguments.
- [Request Integrity for Agent Authorization After Compaction](request-integrity-across-compaction.md) — the in-session version of derived text taking on authority.
- [Intent-Governed Tool Authorization for AI Agents (IGAC)](intent-governed-tool-authorization.md) — narrows the tool manifest from the current request.
