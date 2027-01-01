---
title: "Trace Packing: Raw Span Storage for Replayable Agent Traces"
term: "Trace Packing"
description: "Braintrust's trace packing keeps raw agent spans and compresses what they share. Even no-reuse traces compress roughly twice as well, on one vendor's evidence."
tags:
  - observability
  - cost-performance
  - tool-agnostic
aliases:
  - raw span trace storage
  - raw-span trace compression
last_reviewed: 2026-12-16
maturity: emerging
---

# Trace Packing: Raw Span Storage for Replayable Agent Traces

> Trace packing stores each agent span intact and compresses what spans share; the evidence is one vendor's own benchmarks and production data.

Canonical web edition: https://agentpatterns.ai/observability/trace-packing-raw-span-storage/ · CC BY 4.0

Trace packing is Braintrust's name for a storage layout that keeps every span as the agent produced it and lets the database find the bytes spans share, instead of building a message dictionary. Braintrust reports that traditional application traces with no duplicated LLM messages also compress roughly twice as well with it; that you need control of the storage layout to adopt it is this page's inference. Every packing figure comes from Braintrust's own post, the packing algorithm is withheld, and the replay argument holds for designs that flatten branches into one message list ([Braintrust, 14 December 2026](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage)).

## Why each call repeats history

By default, the Messages API "is stateless, so you send the full conversation history with each request" ([Anthropic](https://platform.claude.com/docs/en/api/messages-examples)). Braintrust puts the cost this way: "By the time an agent makes its 100th LLM call, you may have already stored its first message 100 times." Deduplicating messages collapses that growth from quadratic to linear, but Braintrust found "this turns out to leave a lot of compression and runtime performance on the table" ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage)).

## Why a flattened message list breaks replay

Braintrust illustrates the replay argument with a scenario. An agent forks and runs two subagents. One compacts its history and the other rewinds a few turns and changes the prompt prefix. "To replay the trace, you need to know exactly what each subagent sent to the model on each call. You lose that information if you flatten both branches into a single list of messages" ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage)).

The loss comes from flattening. A dictionary that keeps an ordered reference list per call still records what each call saw (this page's inference). Yu et al. tested a reference-based store on seven persisting agent frameworks: their content-addressed store "reduces retention" by 4.8 to 32.7 times against the frameworks' defaults while "preserving all properties checked by our restoration tests, including every reconstructability score" ([Yu et al., 2026](https://arxiv.org/abs/2607.11149v3)). Their score asks whether, given call boundaries, retained bytes can reconstruct "the conversation history the model received" at a step, and the paper lists "R covers history only" as a limit. Its text reports no fork or rewind test.

## What Braintrust measured

Braintrust compared on-disk size across three workloads that it describes by reuse, its term for message overlap across spans. The workloads are internal coding agent traces (88.2% reuse), production agent traces (92.4%), and traditional application traces from Brainstore (no reuse). ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage))

| Layout | Coding agent | Production agents | Database traces |
|---|---|---|---|
| Uncompressed spans | 2,940.96 MB | 1,499.03 MB | 2.19 MB |
| Langfuse + ClickHouse | 637.91 MB | 309.48 MB | 246.10 kB |
| Message dedup + ClickHouse | 279.78 MB | 68.22 MB | 246.27 kB |
| Trace packing | 13.52 MB | 16.95 MB | 115.46 kB |

The message dedup row is "a prototype we built to deduplicate messages directly in ClickHouse", so the gap of "almost 21 times as much space as trace packing" on coding agent traces compares Brainstore's layout with a Braintrust prototype on another engine. Across customers Braintrust "didn't find a clear relationship between the number of spans per trace and compression ratio", only "consistent improvements across the board". ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage))

The 96.7% figure is a separate point. Loop, one Braintrust agent that runs many SQL queries, has spans that "are 96.7% tool calls, and only 3.3% LLM calls", and Braintrust concluded "not every span should be compressed the same way" ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage)). The split describes Loop and not coding agents.

## Why it works

Traces share more than repeated history: "Between traces you have shared prompts, compacted context that no longer matches exactly, and large amounts of application state serialized across spans and fields." Keeping spans intact lets the database use all of it, because "Brainstore can compress the parts they have in common even when no two messages match exactly". Braintrust also orders documents by trace ID, so reading a full trace touches "contiguous blocks of the file". It withholds the algorithm ("we didn't want to make this too easy to replicate"), so the mechanism rests on the vendor's account ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage)).

## How to apply it without the algorithm

1. Measure reuse on your own traces before choosing a layout.
2. Store each call's request as it was sent, not rebuilt from references.
3. Keep one trace's spans together, as Braintrust does by ordering on trace ID.
4. Compare against message dedup on a low-reuse sample too, and check single-span P99 latency.

## When this backfires

- You cannot change the layout. Braintrust credits Brainstore, "our database", so a team on a store it does not control gets a dictionary or a general codec at best (this page's inference). ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage))
- Tail latency matters. On Loop traces, single-span P99 rose from 491 ms with dictionary Zstd to 535 ms with trace packing. Braintrust says "We intentionally read more data up front with trace packing", and for a full trace within a segment trace packing "cut the median number of reads in half". ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage))
- You need to reproduce the result. The 13.52 MB figure depends on a withheld algorithm. ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage))
- Replay needs more than the stored request. The request-side and cut-point pages under Related cover what else a replay records.

## Example

Braintrust's own query case: a tool returns an error and the agent sends it back to the LLM on its next ten calls, and you want every span containing that error. With raw spans, you search the spans. "With a separate message dictionary, finding the original message is only part of the work. You also need to find every span that references it" ([Braintrust](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage)).

## Key Takeaways

- Check layout control and reuse rate before adopting the idea.
- Replay breaks when branches flatten into one list; that per-call references can avoid this is this page's inference.
- Treat the 13.52 MB figure as one vendor's result, and the almost 21 times gap on coding agent traces as a comparison with its own prototype.
- Keep the Loop tool-call split attached to Loop.

## Related

- [Agent-Trace Data Layer: Storage for Hours-Long Traces](agent-trace-data-layer.md) — choosing a purpose-built store once traces outgrow general backends
- [Record the Request Side to Make a Transcript Replayable](request-side-transcript-recording.md) — what a replay still needs beyond messages
- [Trajectory Projection: A Flattened View of Agent Traces](trajectory-projection.md) — a flattened, ordered message list built for reviewing behavior
- [Cut-Point Replay: Test a Fix Against a Recorded Agent Run](../verification/cut-point-replay-agent-regression-tests.md) — turning a stored run into a regression test
- [Prompt Caching: Architectural Discipline for Agents](../context-engineering/prompt-caching-architectural-discipline.md) — cache-safe forking for compaction
