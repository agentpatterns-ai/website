---
title: "Testing That Failed Tool Calls Stay Failed Across Converters"
term: "Failure-Status Conversion Test"
description: "Test a tool-result converter at its consumer: send your converted failure, the same failure on the error channel, and a success, then compare branches."
aliases:
  - failure status preservation testing
tags:
  - testing-verification
  - tool-engineering
  - reliability
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-09
maturity: emerging
---

# Testing That Failed Tool Calls Stay Failed Across Converters

> A converter can keep a failed tool call's error text while the host framework treats the call as successful.

Canonical web edition: https://agentpatterns.ai/verification/failure-status-conversion-tests/ · CC BY 4.0

Test a result converter at the code that reads the error status, not at the object it builds. Feed that consumer a failure through your converter, the same failure through the host's error channel, and a successful control. If your converter's failure takes the success branch and the error-channel failure does not, the converter changes how the call is routed. The risk is that "the converted object can keep its error text while the host framework treats the call as successful" ([Dan, arXiv:2612.10809v1](https://arxiv.org/abs/2612.10809v1)). Success here means the framework's machine-readable status, not the model finishing the task.

## Run three matched cases

The consumer is the first local framework or open-protocol branch that reads the error channel of the converted result: an error field, an exception, or a rejected promise ([§II](https://arxiv.org/abs/2612.10809v1)).

| Run | What reaches the consumer |
|-----|---------------------------|
| Original failure | A failed source result, converted by your code |
| Channel failure | The same failure, placed on the error channel |
| Success control | A successful source result, converted by your code |

Hold the diagnostic text, call ID, and other non-status values constant across the two failure runs, and check that the hand-built result is valid under its API. Compare the branch the consumer takes, not whole objects. Then edit the converter and rerun through the public entry point to confirm the cause ([§II](https://arxiv.org/abs/2612.10809v1)).

Pair a real failure with a successful result containing error words such as "permission denied", so you see whether the consumer reads the status or the text. Pass the failure through every serializer to the consumer, with the error absent, empty, and non-empty, and check both the wire schema and the consumer's branch ([§V](https://arxiv.org/abs/2612.10809v1)).

## Take the expected result from the contract

A routing difference is not yet a defect. Check that the source flag is the outcome of this call rather than business data, find evidence linking it to the error channel, then look for tests or options that say otherwise ([§II-B](https://arxiv.org/abs/2612.10809v1)). "The correct oracle therefore comes from the contract rather than a blanket rule to throw or halt" ([§IV-B](https://arxiv.org/abs/2612.10809v1)). Keep documented exceptions as negative controls ([§V](https://arxiv.org/abs/2612.10809v1)). Microsoft Agent Framework (MAF) Go deliberately drops a process-local error when it serializes for persistence ([Table VI](https://arxiv.org/abs/2612.10809v1)).

## Assert policy state after each step

Where the consumer keeps an error budget, assert its counter after every call. The evidence comes from MAF Go, where leaving failed MCP calls uncounted is a permitted policy. The study compared it with edits that count them, over every failure and success sequence of 1 to 4 calls, at limits 0, 1, and 3, one tool call per iteration. There, "termination assertions miss 39 of 78 failure-containing sequence–limit combinations", and end-of-run counter checks still miss 18 where a later success resets the counter ([§V](https://arxiv.org/abs/2612.10809v1)).

Of 26 failure-containing sequences per limit, the stop-or-continue decision hid the difference in none at limit 0, 14 at limit 1, and 25 at limit 3 ([Table X](https://arxiv.org/abs/2612.10809v1)).

## Why it works

In all 9 paths that showed a routing difference, and in 25 of 31 comparison records, "the target object defaults to success unless the mapper explicitly activates the host error channel" ([§IV-B](https://arxiv.org/abs/2612.10809v1)). A converter that skips the channel can still build a valid object with readable error text.

## When this backfires

- No local code reads the status. The study screened out 15 outbound provider serializers whose remote consumer could not run deterministically offline ([§III-A](https://arxiv.org/abs/2612.10809v1)).
- The change breaks another contract. MAF Go's wrapper test requires a nil Go error. Returning an error from the wrapper to count MCP failures breaks that, while setting the error where the host result is built keeps it ([§IV-C](https://arxiv.org/abs/2612.10809v1)).

## What the study shows

One author examined nine conversion paths in five open-source implementations, at revisions pinned in September 2026 ([§III](https://arxiv.org/abs/2612.10809v1)). Check your current versions before assuming any behavior still holds.

| Verdict | Paths ([Table IV](https://arxiv.org/abs/2612.10809v1)) |
|---------|--------|
| Directly supported defect | 1: MAF Python |
| Conditional on an assumption | 5: Google ADK (2), LlamaIndex MCP (2), BeeAI TypeScript (1) |
| Unresolved | 2: LlamaIndex ordinary returns |
| Permitted policy | 1: MAF Go |

The sample supports mechanisms "rather than ecosystem-wide prevalence estimates", and "downstream LLM recovery from retained error text and production-patch safety remain outside scope" ([§VII](https://arxiv.org/abs/2612.10809v1)).

## Example

In MAF Python, a tool result sets `Content.exception` to "permission denied". An outbound AG-UI serializer writes the wire message, an inbound serializer rebuilds host content, and the Bedrock request encoder reads it. Editing each serializer alone and then both gave these results ([Table VIII](https://arxiv.org/abs/2612.10809v1)):

| Outbound edit | Inbound edit | Wire error | Rebuilt exception | Bedrock status |
|---------------|--------------|------------|-------------------|----------------|
| No | No | null | null | success |
| Yes | No | permission denied | null | success |
| No | Yes | null | null | success |
| Yes | Yes | permission denied | permission denied | error |

Two value states needed their own cases ([§IV-C](https://arxiv.org/abs/2612.10809v1)):

- The pinned AG-UI TypeScript schema rejects `error: null` on a successful result, so the revised edit omits the field when there is no exception.
- An empty error string crosses both fixed serializers, yet the encoder tests `if content.exception` and emits success. The inspected docs do not define an empty string, so the paper calls this "an interpretation gap rather than a second confirmed defect".

## Key Takeaways

- A suite that checks only that the converted object is valid and keeps its error text can pass while the consumer routes the call as a success.
- When you fix a dropped status, rerun the whole serializer chain. In the MAF Python case, the first fix changed the wire message and not the Bedrock request.
- Do not file a bug from a routing difference until you find the contract that requires the failure to survive. One of the nine paths differed by permitted policy.
- Where your contract counts failures, include a limit of 0. In the MAF Go enumeration, it was the one tested limit where every sequence with a failure changed its stop decision.

## Related

- [Auditing Agent Tool Chains for Silent Partial Success](tool-chain-silent-failure-audit.md) — a different fault, where a successful status covers incomplete data
- [MCP Server Design: Building Agent-Friendly Servers](../tool-engineering/mcp-server-design.md) — how a server reports the `isError` flag that some of these converters read
- [Five Design Decisions for MCP Servers and Clients](../tool-engineering/mcp-client-server-architecture.md) — protocol errors and tool execution errors, the two ways an MCP call reports failure
- [Mock-Boundary Validation for Agent-Built Systems](mock-boundary-validation-agent-built-systems.md) — the wider case for testing across a real integration boundary
