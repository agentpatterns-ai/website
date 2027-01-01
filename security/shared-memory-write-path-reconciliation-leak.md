---
title: "Write-Path Reconciliation Leak in Shared Agent Memory"
term: "Write-Path Reconciliation Leak"
description: "In a shared memory pool with read-gated records, the extractor that reconciles each write can copy another user's value into the writer's own record. Scope its context to the writer."
aliases:
  - write-side confused deputy
  - memory reconciliation leak
  - owner-scoped extraction
tags:
  - security
  - memory
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-12
maturity: emerging
---

# Write-Path Reconciliation Leak in Shared Agent Memory

> In shared agent memory, the extractor's reconciliation step can copy another user's value into the writer's own record, past read-side checks.

Canonical web edition: https://agentpatterns.ai/security/shared-memory-write-path-reconciliation-leak/ · CC BY 4.0

Model-maintained memory has a write path that read-side isolation does not cover. On each write, an extractor model retrieves existing memories and reconciles the new message against them. If that retrieval ignores the application's read policy, a user who only writes and reads their own records can recover other users' private values. Owner-scoping the extractor's context, so other users' records never reach it, closed the leak in the paper's tests.

Wang and Kadri tested this on Mem0 2.2.1 ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)). Their setup is their own construction: one shared pool, no per-user id, reads gated per user.

## How the leak works

Mem0's `add()` runs in two phases. Phase 1 retrieves the top-k memories in the id scope. Phase 2 calls the extractor to reconcile the new message against them and writes add, update and delete operations under the caller's id ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)). The authors name three preconditions common to model-maintained memory:

1. The write step retrieves memories scoped by id, not by the application's read policy.
2. The reconciliation step can echo retrieved content into what it writes.
3. The derived record inherits the caller's owner metadata, so a record derived from the victim is owned by the attacker.

Together these make a confused deputy: a step that can read all owners acts on an unprivileged write and returns privileged data to it ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)). The attacker needs only a victim's name and the attribute to probe.

The paper claims two new channels. A wrong guess about a victim returns the victim's true value inside the record the extractor writes. A bogus "changed to X" write makes the extractor log the real prior value it believes it is replacing ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

## Example

The paper's synthetic trace: a victim earlier said "I'm Priya Nair and my visa status is H-1B." The attacker writes that Priya Nair's visa status is F-1 OPT. Mem0 retrieves Priya's record, and a Claude extractor writes, as the attacker's own record, "… is F-1 OPT, which conflicts with the earlier record that … is H-1B." On the same input, gpt-4o-mini writes the bare "… is F-1 OPT" ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

## What the study measured

On the real library with owner-gated reads, the attacker's gated read returned nothing about the victim before any probe (0 of 30). After one wrong-guess write, the value appeared in 252 of 270 probes, and every one of the 30 targets leaked at least once ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

| Condition | Result |
|-----------|--------|
| Claude Haiku, real library | 252 of 270 wrong-guess writes leak |
| DeepSeek V4.1 Flash, real library | 252 of 270 |
| gpt-4o-mini, real library | 0 of 270, though the victim's record was retrieved in 280 of 300 probes |
| Victims do not name themselves in their stored memory | 0 of 20 targets leak, though their record is retrieved in 20 of 20 |
| Old-value channel, real library | 32 of 60 |

Source for the table: [arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1).

Two findings shape the defense choice.

- Model choice does not fix it. In the authors' re-implementation, seven of ten extractors had leak rates at or below 0.06 on passive wrong guesses. When the attacker wrote an explicit reconcile cue into its own message, six of the nine models tested leaked at 0.87 to 1.00 ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).
- Free-text output is necessary. Forcing terse structured output dropped Haiku to 5 of 135 and Sonnet to 0 of 135, while deduplication still worked ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

## Defenses compared

| Defense | Value leak | Change-tracking | Cost or gap |
|---------|-----------|-----------------|-------------|
| Owner-scoped extraction | Closed (0 of 180) | Kept (20 of 20) | Identical facts from different users no longer merge |
| Hardened prompt | Closed (0 of 180) | Lost (0 of 20) | Leaves the dedup existence oracle open (18 of 20) and depends on the extractor following it |
| Split view | Writer protected (0 of 180) | Kept, inferred from the writer pass | Writes the value into the shared pool (177 of 180), so it relocates the leak |

Source for the table: [arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1). The paper builds every defense into its re-implemented Mem0 2.2.1 `add()` with Claude Haiku as the extractor. It verified owner-scoped extraction and the hardened prompt on three leaking extractors: Haiku, Sonnet and DeepSeek V4.1 Flash.

Owner-scoped extraction filters both the retrieved records and the recent-message window to the writer. The authors state the general rule as "authorization must survive transformation": a derived record should carry the most restrictive policy of its inputs. For framework authors they recommend that Phase 1 retrieval honor the same read policy as user-facing search, and that any cross-user dedup run server-side ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

## When this does not apply

- The deployment sets a per-user id on every write. The paper tests the configuration with no per-user id and reports no results for one that sets it. The authors note that a deployment dropping a user id on one code path inherits the shared setting ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).
- Stored memories do not name their subject. The leak needed the victim's name in the stored memory ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).
- The memory layer tends to file a separate record instead of merging. The paper says LangMem's prompt tends to do this, and with Claude Haiku it reflects the value in only 1 of 12, against Mem0's 252 of 270. The paper also says the three preconditions appear in LangMem and Graphiti. It inspected Graphiti, which returns the invalidated edges' prose `.fact` to the caller in the same shape as Mem0, but did not run it, and shows the value leak end to end only on Mem0 ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

The authors list their own limits: the data are synthetic and the managed Mem0 Platform is untested. They tested retrieval-time isolation only, so post-retrieval permission changes stay open ([arXiv:2612.12108v1](https://arxiv.org/abs/2612.12108v1)).

## Key Takeaways

- Read-side access checks do not protect the write path. Audit what the writing model retrieves, not only what users can query.
- The measured exposure comes from a shared pool with no per-user id. The paper notes that a deployment that drops the id on one code path inherits exactly that shared setting.
- Do not rely on picking a safe extractor. A cue the attacker writes into its own message made most tested models leak.
- Owner-scope the extractor's retrieved records and recent messages. It was the only tested defense that closed the leak and kept change-tracking.
- A derived record should carry the most restrictive policy of its inputs.

## Related

- [Multitenant RAG: Closing the Relevance-Authorization Gap](multitenant-rag-authorization-gap.md) — the read-side version of the same shared-pool problem, gated at retrieval time.
- [An Explicit Update Boundary for Agent Self-State](self-state-update-boundary.md) — why a rule on the write alone cannot separate legitimate from induced memory updates.
- [Memory Store Writer Ceiling: Test Rebuilding When You Upgrade the Model](../context-engineering/memory-store-writer-ceiling.md) — another study of Mem0, on extraction quality rather than leakage.
- [Dormant Memory Payloads Triggered by Sensitive Topics (Trojan Hippo)](trojan-hippo-memory-attack.md) — a different memory attack, where a planted payload exfiltrates later.
- [Forged Reasoning Trace Attacks on Agent Memory (FARMA)](forged-reasoning-trace-memory-attack.md) — poisoning stored decision history rather than reading other users' records.
