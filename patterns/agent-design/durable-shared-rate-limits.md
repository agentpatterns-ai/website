---
title: "Durable Rate Limits That Suspend Waiting Agent Runs"
term: "Durable Shared Rate Limit"
description: "One rate limit keyed across agent runs that suspends waiting runs without compute: when it fits, what it misses on tokens and retries, and how to use it."
tags:
  - agent-design
  - tool-agnostic
  - cost-performance
  - reliability
aliases:
  - cross-run rate limiting for agents
  - durable rate limit for workflow runs
  - shared rate limit that suspends runs
last_reviewed: 2026-12-31
maturity: emerging
---

# Durable Rate Limits That Suspend Waiting Agent Runs

> A durable rate limit paces call starts across agent runs that share a key, and suspends waiting runs instead of spending compute.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/durable-shared-rate-limits/ · CC BY 4.0

Use a durable shared rate limit when many background runs call one upstream that caps request rate, and waiting is acceptable. The callers that matter must use the same key within one budget. On Vercel, each project and environment has its own budget, even for the same key ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)). It controls when a call starts. It does not count tokens, pace step retries, or guarantee that no 429 arrives.

## How the slot reservation works

The limit holds one value per key: the next free slot. Each call takes that slot and moves it on by one interval. A run whose slot is now continues. A run whose slot is later suspends until then, the way a durable `sleep()` does ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).

Vercel's Workflow SDK ships this as `experimental_rateLimit()` ([Vercel changelog](https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits)). It uses the generic cell rate algorithm (GCRA), which spaces calls `period / limit` apart. At 60 per minute, calls on one key go ahead at most one per second across the runs that share it ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).

The API is experimental and needs `workflow` 5.8.0 or later. It runs on the Vercel, Local and Postgres Worlds. A run that calls it fails on a third-party World that does not declare rate limits, or with `WORKFLOW_SPEC_VERSION` set below `10` ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)).

## Choosing keys and settings

| Decision | Rule |
|---|---|
| Key scope | One key per upstream limit. Use a per-tenant key when the upstream limits each account separately ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)). |
| Environments | On Vercel, preview and production have separate budgets for the same key ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)). If both use one provider account, their rates add up there. |
| Settings | Set one `limit`, `period` and `burst` per key, and use a new key to change the limit. The key stores no limit, so each call applies its own settings ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)). |
| Burst | The default of 1 means none. With a larger value, a rolling period can see up to `limit + burst - 1` calls ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)). |
| Wait ceiling | A call that cannot get a slot within `maxWait` rejects at once and uses no capacity. Without it, a call waits up to 30 days ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)). |

Keys are stored as-is in the run's event log, so keep personal data out of them ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)).

## Why it works

Runs that do not coordinate call the upstream together. A shared key gives them one next slot to read and advance, so a thousand runs started at once call at the configured rate ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)). The run pauses the way `sleep()` does, so a long wait uses no compute ([Vercel changelog](https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits)).

## When this backfires

- Token-bound providers. The Claude Messages API meters requests, input tokens and output tokens per minute ([Claude rate limits](https://platform.claude.com/docs/en/api/rate-limits)). The SDK limit moves one interval per call, however large the prompt.
- Quota shared with other callers. Claude limits are set at the organization level ([Claude rate limits](https://platform.claude.com/docs/en/api/rate-limits)). Scripts that skip the key spend the same quota. So do other Vercel projects, even with the same key, because the rate is per project and environment ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)).
- Retries. A failed step retries without running the workflow code before it, so the retry does not wait for a new slot ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).
- Late wakes. A stall can bunch queued calls: at `limit: 10, period: "1s"`, a 5-second stall can release about 50 at once ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)).
- Latency. At 60 per minute with no burst, the last of 1,000 single-call runs that arrive together waits about 17 minutes, because calls go one second apart ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).
- Mixed tenants on one key. Calls take slots in arrival order, so one tenant's batch queues the tenants behind it. A call with a larger `burst` can go ahead of calls waiting with a smaller one ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).
- Canceled runs. A run canceled or failed while waiting keeps its slot, and later calls still queue behind it ([API reference](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/api-reference/workflow/rate-limit.mdx)).
- Multi-call steps. The limit goes before the step, so a step that sends several model requests takes one slot for all of them ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).
- Cost. Waiting uses no compute, but Vercel records each state change in an event log and bills Workflow Events ([Workflows pricing](https://vercel.com/docs/workflows/pricing)).

When calls are rare and an occasional 429 retry is cheaper than spacing every call, the SDK docs advise using `RetryableError` alone ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)).

## Example

Adapted from the Workflow SDK docs ([Rate Limits](https://github.com/vercel/workflow/blob/main/docs/content/docs/v5/foundations/rate-limits.mdx)). The workflow takes a slot before each model step, and the step still handles the upstream's 429:

```typescript
import { experimental_rateLimit, RetryableError } from "workflow";

async function callModel(prompt: string) {
  "use step";
  const response = await fetch("https://api.example.com/v1/complete", {
    method: "POST",
    body: JSON.stringify({ prompt }),
  });
  if (response.status === 429) {
    const seconds = Number(response.headers.get("retry-after") ?? "1");
    throw new RetryableError("Rate limited by the upstream", {
      retryAfter: seconds * 1000,
    });
  }
  return response.json();
}

export async function summarizeAll(docs: string[]) {
  "use workflow";
  const summaries = [];
  for (const doc of docs) {
    await experimental_rateLimit({ key: "model-api", limit: 60, period: "1m" });
    summaries.push(await callModel(doc));
  }
  return summaries;
}
```

Every run of `summarizeAll` draws on the `model-api` key.

Inngest applies the idea at a coarser grain. Its [throttling](https://github.com/inngest/website/blob/main/pages/docs/guides/throttling.mdx) is a first-in-first-out GCRA limit, optionally keyed, on how many function runs start in a period. It does not apply to steps inside a run, and two functions with the same key have separate limits.

## Key Takeaways

- Size the rate against the quota left after callers outside this budget: those that skip the key, and other Vercel projects or environments.
- Keep the 429 handler in the step even after the shared limit is in place.
- Where tokens run out before requests do, meter tokens at the client or a gateway.
- Set `maxWait` on any call whose result goes stale while it queues.

## Related

- [Agent-Client Admission Control for Agentic Traffic](agent-client-admission-control.md) — retry budgets, honored 429s and token-denominated buckets inside one client
- [Staggered Agent Launch](../multi-agent/staggered-agent-launch.md) — fixed start offsets that need no coordination infrastructure
- [Bounded Batch Dispatch](../multi-agent/bounded-batch-dispatch.md) — caps how much work runs at once, where this limit spaces call starts
- [Deep Agent Runtime](deep-agent-runtime.md) — the durable execution layer that lets a run pause and resume
- [Refilling Tool Budgets](refilling-tool-budgets.md) — rate-based rationing of one agent's own tool calls
