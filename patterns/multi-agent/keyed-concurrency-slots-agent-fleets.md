---
title: "Keyed Concurrency Slots for Agent Fleets: Leases and Fencing Tokens"
description: "A keyed, leased slot caps how many agent runs hold a shared resource at once. How to size the lease, and why a fencing token is a separate write-safety step."
tags:
  - multi-agent
  - tool-agnostic
last_reviewed: 2026-12-30
maturity: emerging
---

# Keyed Concurrency Slots for Agent Fleets: Leases and Fencing Tokens

> A keyed, leased slot caps how many agent runs hold one shared resource at once. Overlapping writes still need their own protection.

Canonical web edition: https://agentpatterns.ai/patterns/multi-agent/keyed-concurrency-slots-agent-fleets/ · CC BY 4.0

Use a keyed slot when independently started runs share an account or upstream that limits work in progress. Each run asks for a slot under a key with a limit of N holders. While N hold one, the next run waits in a queue.

The runtime example here is Vercel's Workflow SDK. Its `experimental_lock()` is experimental and available in `workflow` 5.11.0 and later on the Vercel, Local and Postgres Worlds ([lock API][lock]). On Vercel, a key is shared within one project and environment, and waiting runs suspend without using compute ([changelog][changelog]). Applying these workflow runs to agent fleets is this page's reading.

## Pick the control

The vendor separates four cases ([concurrency docs][concurrency]):

| Need | Control |
|---|---|
| The upstream limits requests in flight, or work on one resource must not overlap across runs | Keyed slot |
| The upstream limits how often you call, such as requests per minute | Rate limit |
| A second run for the same work should not start at all | Start token |
| Only the calls inside one run need a limit | Batched `Promise.all()` |

`concurrency` defaults to 1, which makes the slot a mutex. The SDK sets no maximum, but the backend may: Vercel accepts up to 256 ([lock API][lock]).

## Size the lease

The lease is the longest a slot can be held. It defaults to 1 hour, ranges from 1 minute to 1 day, and cannot be extended ([lock API][lock]). A [shared task board lease](shared-task-board-leases-dependencies-grants.md), by contrast, can be renewed.

Set it "longer than the work it covers can take, including step retries and any sleeps in between" ([concurrency docs][concurrency]). The slot also stays held while the workflow waits on a hook, until the lease runs out ([concurrency docs][concurrency]). Count an approval wait that uses a hook.

Expiry frees the slot without interrupting the workflow ([lock API][lock]):

- A step already running finishes.
- A new step, sleep, hook, lock or rate limit call throws `LockLostError`.
- A retry that would start after expiry does not run. A step started before expiry still gets its first attempt, however late that attempt runs.

So a step that outlives its lease can overlap the next holder. Catch `LockLostError`, release, and reconcile what the run did. If the run starts nothing new, check `leaseExpired` from `release()`.

## Limit load and protect writes separately

A slot bounds how many calls hold a key. It cannot stop work already running. A holder can overlap the next one after its lease expires, or after its run is canceled mid-step ([concurrency docs][concurrency]).

For a resource that must never see two holders, pass `slot.fencingToken` with the write. The resource refuses a token lower than the last one it accepted. The vendor calls this optional. It is for overlap that would do real damage, and it requires changing the resource. Token order is also not strict: under very heavy concurrency on one key, slots handed out close together can get tokens in either order ([concurrency docs][concurrency]).

The docs do not state the next point; it is an inference. Keep a fenced record to `concurrency: 1`. With more, two valid holders carry different tokens, and a last-token check on one row can reject the valid holder with the lower one. The [changelog][changelog] passes a token in a `concurrency: 100` export example and does not say what the warehouse does with it.

A third-party API that never compares tokens gets no protection from them. Make those calls [safe to retry](../agent-design/idempotent-agent-operations.md).

## Example

The vendor's fencing example uses the default single slot, and the database refuses an older token ([concurrency docs][concurrency]):

```typescript
async function writeBalance(accountId: string, balance: number, fencingToken: number) {
  "use step";
  const result = await db.query(
    "UPDATE accounts SET balance = $1, fencing_token = $2 WHERE id = $3 AND COALESCE(fencing_token, 0) <= $2",
    [balance, fencingToken, accountId]
  );
  if (result.rowCount === 0) {
    throw new FatalError("A newer holder of the lock has written this account");
  }
}

export async function updateBalance(accountId: string, balance: number) {
  "use workflow";
  await using slot = await experimental_lock(`account:${accountId}`);
  await writeBalance(accountId, balance, slot.fencingToken);
}
```

The `fencing_token` column needs a 64-bit integer type, such as Postgres `bigint`.

## Why it works

Calls on one key queue first come, first served. When every call asks for the same `concurrency`, starting more runs lengthens the queue instead of adding holders ([concurrency docs][concurrency]). Under very heavy concurrency the order is best effort.

The lease returns a slot from a stalled holder without that holder's help. For the same reason, expiry does not show that the holder stopped. The etcd docs say this of their own leases, where client and server each measure time on their own clock: "Owning a lease cannot guarantee the owner holds a lock of the resource" ([etcd][etcd]). A check at the resource is what rejects a stale write.

## When this backfires

- Step durations have a long tail. A short lease expires mid-work, and a long one lets a stalled run keep its slot longer.
- One run fans out on its own. Bounding that `Promise.all()` needs no shared key.
- Callers outside the project or environment share the upstream. On Vercel the key does not count them ([changelog][changelog]).
- Runs take several keys in different orders. "Nothing detects a deadlock". A short lease bounds how long one lasts, and cancelling one run in the cycle frees its slots at once. Take the locks one after the other, narrower first, in the same order everywhere, and not together with `Promise.all()` ([concurrency docs][concurrency]).
- You race the acquire against a timeout. The call keeps its place in the queue and later takes a slot. Keep the promise and release that slot when it arrives ([concurrency docs][concurrency]).
- Callers use different `concurrency` values on one key, for example across two deployments. A key shared by 8 and 32 runs at about 8 ([concurrency docs][concurrency]).
- The queue grows. A waiting call has no deadline, and past about 100,000 waiters on a key new calls fail with `LockWaitlistFullError` ([concurrency docs][concurrency]).

## Key Takeaways

- Match the control to what the upstream enforces before adding a slot.
- Budget the lease for retries, sleeps and hook waits, since you cannot renew it.
- Treat N slots as a load limit. Where overlap would do damage, this page infers that you need one holder plus a token check at the resource.

## Related

- [Shared Task Board for Agent Fleets](shared-task-board-leases-dependencies-grants.md) — a renewable, fenced lease on one task claim
- [Labels as Locks](../../workflows/labels-as-locks-pipeline.md) — lease-style claiming on a tracker and the stale-holder problem
- [Idempotent Agent Operations](../agent-design/idempotent-agent-operations.md) — making a repeated operation harmless
- [Pre-Write Change Intent Admission](pre-write-change-intent-admission.md) — admitting writes before agents make them

[changelog]: https://vercel.com/changelog/workflow-sdk-adds-concurrency-controls
[concurrency]: https://github.com/vercel/workflow/blob/fc56f2767c233c6f5a740636c8aaf012605a5690/docs/content/docs/v5/foundations/concurrency.mdx
[lock]: https://github.com/vercel/workflow/blob/fc56f2767c233c6f5a740636c8aaf012605a5690/docs/content/docs/v5/api-reference/workflow/lock.mdx
[etcd]: https://github.com/etcd-io/website/blob/d9d123fa7a4fb356e453f317f498d17bf22634f5/content/en/docs/v3.6/learning/why.md
