---
title: "Prompt Caching for Agents: Immutable Prefixes and Cache Invalidation"
term: "Prompt Caching"
description: "Prompt caching for agents pairs an immutable prefix, stateless requests, and cache-safe compaction with hit-rate monitoring and session-matched TTLs."
aliases:
  - Keep Agent Loop Prompts Stateless
  - Stateless Agent Loop Design
tags:
  - context-engineering
  - agent-design
  - cost-performance
  - tool-agnostic
  - long-form
last_reviewed: 2026-10-17
maturity: established
---

# Prompt Caching for Agents: Immutable Prefixes and Cache Invalidation

> Prompt caching constrains how agents compose, extend, and compact context so repeated turns reuse immutable prefixes without cache invalidation.

Canonical web edition: https://agentpatterns.ai/context-engineering/prompt-caching-architectural-discipline/ · CC BY 4.0

Practice with [The Immutable Prefix guided lesson](https://learn.agentpatterns.ai/context-engineering/caching-static-first/) and its quizzes.

!!! info "Also known as"
    Keep Agent Loop Prompts Stateless, Stateless Agent Loop Design

## Why prompt layout controls caching

Prompt caching reuses [KV cache](https://www.dailydoseofds.com/p/kv-caching-in-llms-explained-visually/) representations of previously computed tokens. When a new request shares an exact prefix with a cached request, the provider skips recomputation for the shared portion. Cached reads cost [10% of the base input price on Anthropic's API](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), while cache writes cost 125 to 200%. A single cache-busting change wipes out savings across every subsequent call. The prompt layout — what goes where, what can change, what must not — decides whether you pay 10% or 100% on every turn.

Claude Code v2.1.302 moved one instruction block for that reason. Anthropic's changelog records the change as "Changed where the Claude in Chrome instructions sit in the system prompt so that new conversations can read them from the shared prompt cache" ([Claude Code changelog](https://code.claude.com/docs/en/changelog#2-1-302)).

## The immutable prefix pattern

Agent systems that achieve high cache efficiency share a common layout: a stable prefix followed by a growing tail.

```mermaid
graph LR
    subgraph "Cached Prefix (stable across turns)"
        A[System Prompt] --> B[Tool Definitions]
        B --> C[Project Instructions]
    end
    subgraph "Dynamic Tail (grows each turn)"
        C --> D[Conversation History]
        D --> E[Latest User Message]
    end
```

The [Bui (2026) paper on OpenDev](https://arxiv.org/abs/2603.05344v3) describes this as "modular prompt composition": core identity and policies form the stable prefix; conversation history occupies the dynamic suffix. [Manus reports](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) that KV-cache hit rate is "the single most important metric for a production-stage AI agent," noting a 10x price differential on Claude Sonnet.

## What invalidates the prompt cache

Prefix caching requires exact byte-level matches. Three patterns consistently bust the cache:

- Adding or removing tools mid-session. Tool definitions sit in the prefix, so changing them invalidates everything after. Keep the tool list static across the session — [Anthropic's caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) confirm that modifying tool definitions (names, descriptions, parameters) invalidates the entire cache. When the agent genuinely needs a different set of tools per phase, gate callability per request rather than editing the array: see [Mask Tools Instead of Removing Them](mask-tools-instead-of-removing.md).
- Switching models. Model-specific instructions go into the prefix, so a model change [invalidates the cache](https://openai.com/index/unrolling-the-codex-agent-loop/) for the entire session. Treat model switches as context boundaries.
- Mutating the prefix to convey state. Timestamps, config, or metadata in early sections bust the cache on every call. Place variable state in the dynamic tail instead.

Long-running deep agents stress all three rules at once: file-system tools and dynamically spawned subagents can each rewrite the prefix mid-run. [LangChain's deep-agents guidance](https://blog.langchain.com/blog/deep-agents-prompt-caching) frames cache discipline as a framework-level concern — pin the tool list and keep subagent system prompts stable so a spawned subagent does not re-emit a mutated prefix that invalidates the parent's cache.

## Stateless requests and ZDR compatibility

The caching layout only works when each request is a pure prefix extension of the prior one. Resend the full conversation history on every call.

```
Turn 1: [system prompt] + [user message 1]
Turn 2: [system prompt] + [user message 1] + [assistant turn 1] + [user message 2]
Turn 3: [system prompt] + [user message 1] + ... + [user message 3]
```

Turns 2 and 3 hit the cache for all tokens before the new content. [Source: [Unlocking the Codex Harness](https://openai.com/index/unlocking-the-codex-harness/)]

This design also satisfies Zero Data Retention (ZDR) requirements. ZDR prohibits persisting user data server-side, so session-based APIs are incompatible. Stateless requests have no server-side session dependency. [Source: [Unlocking the Codex Harness](https://openai.com/index/unlocking-the-codex-harness/)]

The same harness code works across providers, because the full conversation state lives in the client.

The trade-off is that the request payload grows with conversation length. Mitigate it with [observation masking](observation-masking.md), [context compression](context-compression-strategies.md), and truncation policies. How often such a policy fires decides whether the history can be cached at all — see [Batched Context Eviction for Cache Reuse](batched-context-eviction.md).

## Cache-safe forking for compaction

Naive compaction rebuilds the prompt from scratch, losing the cached prefix. Cache-safe compaction [preserves the prefix and appends a compaction instruction as new content](https://arxiv.org/abs/2603.05344) in the dynamic tail.

Fork the conversation: keep the identical prefix, append a summary of prior history as a new user message, then continue. The prefix cache carries over to the forked context.

## Monitoring cache health

Anthropic's API returns `cache_creation_input_tokens` (tokens written), `cache_read_input_tokens` (tokens served from cache), and `input_tokens` (uncached). [Source: [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)]

Track `cache_read_input_tokens` / total as a session metric. The healthy baseline for `cache_creation_input_tokens` depends on where the breakpoints sit. With prefix-only breakpoints (`cache_control` on the system prompt and tools, conversation uncached), a healthy session shows near-zero creation after the first turn. With incremental conversation caching — a breakpoint placed on the latest message each turn, so earlier breakpoints keep serving reads while each turn writes only the new content — every healthy turn reports creation roughly equal to the previous turn's delta (new user message plus tool results). [Source: [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)]

The alarm signal is magnitude, not presence: creation tracking the per-turn delta is healthy; a mid-session creation spike approaching the full prefix size signals a prefix change.

### Verify the request and the usage meter

Correct answers do not prove that caching works or that your usage meter reports it correctly. Zhang and colleagues studied 120 caching defects across 10 open-source agent systems; 108 defects (90%) caused no observable runtime failure. Their selected fixes describe failure mechanisms, not the prevalence of caching defects across all agents. [Zhang et al., arXiv:2610.34817v2](https://arxiv.org/abs/2610.34817v2)

The study separates prefix stability, provider capability, and accounting safety. Use those categories to check your integration:

- Compare the outgoing prefix across turns, including tool definitions and any reassembled history.
- Check model support and cache markers against dated official provider documentation; record the documentation date with your test.
- Compare raw returned usage fields with the values your parser, cost calculation, and dashboard use.
- Repeat the test across turns and context changes. A static check of one invocation cannot establish that later prefix assembly stays correct.

This checklist applies the study's request-side and read-side defect categories. Its static detector, CacheLint, leaves cross-turn mutation and prefix reassembly outside its grammar; runtime checks remain necessary. [Zhang et al., arXiv:2610.34817v2, sections V–VII](https://arxiv.org/abs/2610.34817v2)

## Claude Code SDK cache invalidation

Claude Code's SDK `query()` method contained a bug (fixed in [v2.1.72](https://github.com/anthropics/claude-code/releases/tag/v2.1.72)) that caused cache invalidation on every call, reducing input token costs up to 12x when fixed. Cache misses are silent — the API charges the full rate without erroring. Monitor `cache_read_input_tokens` against `cache_creation_input_tokens`; anomalies indicate structural problems.

## When prefix caching backfires

Prefix-first discipline loses to the alternative in three conditions:

- Memory-augmented agents with shifting context. In systems like MemGPT, archival documents and recalled conversations move across turns. Prefix caching misses the reuse because the same content sits at a different offset; block-based caching recovers more. [Source: [MemGPT: Where Prefix Caching Fails](https://medium.com/@tensormesh/memgpt-where-prefix-caching-fails-and-non-prefix-caching-succeeds-c6f3351bcc69)]
- Mostly-dynamic prompts. If the prefix stabilizes for only a few turns, you pay the 25 to 100% write premium repeatedly without enough reads to amortize it. An uncached flow is cheaper. [Source: [Don't Break the Cache (arxiv 2601.06007)](https://arxiv.org/abs/2601.06007v2)]
- Memory-bound deployments. Each live prefix occupies KV memory on the server. In self-hosted or high-concurrency setups, reserved cache slots cap concurrent requests; letting caches expire can raise throughput. [Source: [Don't Break the Cache (arxiv 2601.06007)](https://arxiv.org/abs/2601.06007)]

Audit the hit-rate trace first; if reads do not dominate writes after a few turns, the cost is not paid back.

## Anthropic, OpenAI, and Gemini caching

The architectural discipline above decides whether caching activates at all; the economics decide whether it pays. Prompt caching skips recomputation for repeated token prefixes — you pay more on the first request (cache write) to pay less on subsequent ones (cache read). Net savings depend on session length, request frequency, and provider pricing.

| | Anthropic | OpenAI | Google Gemini |
|---|---|---|---|
| Discount on cached tokens | 90% (reads cost 0.1x base) | 90% (reads cost 0.1x base) | ~90% (implicit); ~90% (explicit) |
| Cache write cost | 1.25x (5-min TTL) or 2x (1-hour TTL) | 1.25x | No write premium (implicit); hourly storage fee (explicit) |
| Activation | Explicit breakpoints (up to 4) or automatic mode | Explicit breakpoints or implicit mode | Implicit (automatic, no guarantee) or explicit (manual) |
| Minimum tokens | 1,024--4,096 (varies by model) | 1,024 | Not documented for implicit |
| TTL | 5 min or 1 hour (configurable) | 30 min (`prompt_cache_options.ttl`, the only supported value) | 1 hour default (explicit, configurable); undocumented (implicit) |
| Cache sharing | Workspace-isolated (since Feb 2026) | Organization-level | Not documented |
| Storage fees | None | None | $1.00--$4.50/MTok/hour for explicit caching |

Sources: [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [OpenAI prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching), [Better prompt caching for GPT-6](https://openai.com/index/better-prompt-caching-for-gpt-6), [Gemini caching](https://ai.google.dev/gemini-api/docs/caching), [Gemini pricing](https://ai.google.dev/pricing)

Read the OpenAI column as GPT-5.6 and later, which includes GPT-6. Earlier models are a different product on every row that moved: no explicit breakpoints, "no additional cache-write charge", a model-dependent cached-input rate, and lifetime set through `prompt_cache_retention` rather than `prompt_cache_options.ttl` (`"24h"`, or `"in_memory"` at roughly 5 to 10 minutes idle). That split is why the GPT-4.1 worked example below still shows no write premium. On the current generation the two providers price the cache almost identically, a 0.1x read against a 1.25x write on both, with OpenAI's 30-minute window sitting between Anthropic's 5-minute and 1-hour tiers. Any break-even derived from the write-to-read ratio therefore carries across with only the window length changed. [Source: [OpenAI prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)]

Anthropic's per-model minimum tokens before a breakpoint activates: 1,024 (Sonnet 4/4.5, Opus 4/4.1), 2,048 (Sonnet 4.6, Haiku 3.5), 4,096 (Opus 4.5/4.6, Haiku 3, Haiku 4.5). [Source: [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)]

## Break-even economics and monitoring

Break-even turns matter more than the headline discount. Take a coding agent with a 4,000-token stable prefix, 200 new tokens per turn, over 50 turns:

### Anthropic (Claude Sonnet, $3/MTok uncached)

| | No caching | With caching |
|---|---|---|
| Prefix cost | $0.60 | $0.06 (cache reads at $0.30/MTok) |
| Cache write (turn 1) | -- | $0.015 (4K tokens at $3.75/MTok) |
| Dynamic tail cost | $0.77 | $0.77 |
| Total input cost | $1.37 | $0.84 |
| Savings | -- | 38% |

### OpenAI (GPT-4.1, $2/MTok uncached)

| | No caching | With caching |
|---|---|---|
| Prefix cost | $0.40 | $0.20 (cache reads at $1/MTok) |
| Cache write | -- | automatic, no premium |
| Dynamic tail cost | $0.51 | $0.51 |
| Total input cost | $0.91 | $0.71 |
| Savings | -- | 22% |

Per-session cache savings = `prefix_tokens` × `turns` × `base_price` × `discount_rate` − `cache_write_cost`. Caching can lose money in three economic conditions even when the prefix is stable:

- Short sessions (1--2 turns): Anthropic's 1.25x or 2x write premium needs 2--3 reads to recoup.
- High parallelism: simultaneous requests each miss the cache and pay the write, because the entry only becomes available after the first response begins. Sequence the first request before fanning out.
- Google explicit caching: storage fees ($1.00--$4.50/MTok/hour) exceed read savings unless the cache is hit several times per hour.

[Source: [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)]

Monitor per provider:

- Anthropic: `cache_read_input_tokens` against `cache_creation_input_tokens` — high reads; creation near-zero after turn 1 with prefix-only breakpoints, or tracking the per-turn delta under incremental conversation caching. Alert when creation approaches the full prefix size, not merely on nonzero creation.
- OpenAI: `usage.prompt_tokens_details.cached_tokens`, non-zero on turns 2+.
- Google: explicit caching hit metadata.

A creation-token spike mid-session signals prefix mutation, not a pricing question.

## Choosing cache TTL by session shape

Anthropic's prompt cache defaults to a 5-minute TTL: a cached prefix is evicted 5 minutes after its last read, and the next request pays the full cache-write cost. The 1-hour TTL is an opt-in alternative — writes cost 2x base input (against 1.25x for 5-minute) but the entry stays warm for an hour. In Claude Code, opt in via `ENABLE_PROMPT_CACHING_1H=1` (added in v2.1.108, April 14, 2026); at the raw API level, set `cache_control: {"type": "ephemeral", "ttl": "1h"}` on the breakpoint. [Source: [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [Claude Code changelog](https://code.claude.com/docs/en/changelog)]

The decision reduces to session shape:

| Session shape | Idle gap pattern | TTL |
|---|---|---|
| Autonomous loop, no human in the middle | Continuous turns, < 5 min apart | 5-minute |
| Interactive code review | Mixed: most < 5 min, some 5–30 min | 1-hour |
| Agent waiting on side-agents or human review | Mostly 5–60 min idle | 1-hour |
| Walk-away workflows (return next day) | > 60 min idle | Neither — cache will expire |

A third option sits between paying the 1-hour premium and letting the entry die: replay the prefix on a timer so the 5-minute entry never expires. That trade has its own break-even and its own failure modes — see [Prompt Cache Keepalive for Agent Pauses](prompt-cache-keepalive-agent-pauses.md).

For walk-away sessions on the one-hour tier, Claude Code can instead compact the idle conversation just before expiry: see [Compact Before Cache Expiry, Not at Context Pressure](compact-before-cache-expiry.md).

## TTL cost model and troubleshooting

The break-even is the multiplier ratio, not the prefix size. A 1-hour cache write costs 2x base input; two consecutive 5-minute writes cost 2 × 1.25x = 2.5x. When a session idles longer than 5 minutes but resumes within the hour, the 1-hour write is strictly cheaper than rewriting the 5-minute cache on resume. Skidmore (2026) derives the closed form for the related *refresh against let-expire* decision: `T = 5 × (W / R) = 5 × (1.25 / 0.10) = 62.5 min`, with token count and per-token price canceling out — the crossover is identical for a 5K Sonnet prefix and a 500K Opus prefix. [Source: [Skidmore: 62.5-minute rule](https://skids.dev/blog/anthropic-cache-tokenomics/)]

| Model | Base input | 5-min write | 1-hour write | Cache read |
|---|---|---|---|---|
| Opus 4.7 | $5/MTok | $6.25/MTok | $10/MTok | $0.50/MTok |
| Sonnet 4.6 | $3/MTok | $3.75/MTok | $6/MTok | $0.30/MTok |
| Haiku 4.5 | $1/MTok | $1.25/MTok | $2/MTok | $0.10/MTok |

Source: [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).

Verify the flag is doing work via the `usage` block, which separates 5-minute and 1-hour writes — the system prompt and tool definitions should appear in `ephemeral_1h_input_tokens` on turn 1 and in `cache_read_input_tokens` thereafter. If they keep landing in `ephemeral_5m_input_tokens` or `cache_creation_input_tokens` mid-session, the flag is not honored or a prefix mutation is busting the cache before the longer TTL can help.

The longer TTL backfires in the same prefix-mutation cases as the default cache, plus three of its own:

- Walk-away workflows past one hour: the cache evicts anyway, so you paid 2x for nothing. At T = 90 min, holding a 500K Opus prefix costs $1.375 more than letting it expire.
- A session-wide flag with mixed block sizes: `ENABLE_PROMPT_CACHING_1H` paints every breakpoint with the 1-hour premium. Set `ttl: "1h"` per breakpoint for finer control, 1-hour blocks before 5-minute blocks in the same request.
- 20-block lookback exhaustion: each breakpoint scans at most 20 content blocks backwards, and a long tool-heavy session can exceed that depth and silently miss the cache regardless of TTL.

[Source: [Skidmore](https://skids.dev/blog/anthropic-cache-tokenomics/)]

## Key Takeaways

- Before adding anything new to the prompt, ask whether it changes within the session. If it does, put it in the dynamic tail, never the prefix.
- Three cache-busters: modifying tool definitions, switching models, injecting variable data into the prefix.
- Resending full history is required for caching and ZDR alike, so budget for the payload growth with compression or truncation policies rather than trimming history ad hoc.
- Verify a compaction step preserved the prefix byte-for-byte — prefix caching tolerates no reordering, so even a close-but-approximate summary in place of the prefix forces a full cache miss.
- Watch for creation approaching the full prefix size, not merely nonzero creation — that gap is what separates routine per-turn writes from a prefix mutation.

## Example

A Python harness that maintains an immutable prefix and appends each new turn to the dynamic tail:

```python
import anthropic

client = anthropic.Anthropic()

SYSTEM_PROMPT = "You are a senior code reviewer..."
TOOL_DEFINITIONS = [
    {"name": "read_file", "description": "Read a file from disk", "input_schema": {...}},
    {"name": "run_tests", "description": "Run the test suite", "input_schema": {...}},
]

conversation = []

def send_turn(user_message: str) -> str:
    conversation.append({"role": "user", "content": user_message})

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=4096,
        system=[{"type": "text", "text": SYSTEM_PROMPT, "cache_control": {"type": "ephemeral"}}],
        tools=TOOL_DEFINITIONS,
        messages=conversation,  # full history resent every call
    )

    conversation.append({"role": "assistant", "content": response.content})

    # Monitor cache health
    usage = response.usage
    cache_hit_rate = usage.cache_read_input_tokens / (
        usage.cache_read_input_tokens + usage.cache_creation_input_tokens + usage.input_tokens
    )
    print(f"Cache hit rate: {cache_hit_rate:.0%}  "
          f"(read={usage.cache_read_input_tokens}, "
          f"write={usage.cache_creation_input_tokens}, "
          f"uncached={usage.input_tokens})")

    return "".join(b.text for b in response.content if b.type == "text")
```

After the first turn, `cache_read_input_tokens` should cover the system prompt and tool definitions. A mid-session spike in `cache_creation_input_tokens` signals a prefix change — check whether tool definitions or system prompt content was modified between calls.

## Related

- [Dynamic System Prompt Composition](dynamic-system-prompt-composition.md)
- [Static Content First: Maximizing Prompt Cache Hits](static-content-first-caching.md)
- [KV Cache Invalidation in Local Inference](kv-cache-invalidation-local-inference.md) — disabling attribution headers to preserve the local KV cache
- [Peek-Orientation Cache](peek-orientation-cache.md) — caching orientation reads so re-priming does not bust the prefix
- [Observation Masking: Filter Tool Outputs from Context](observation-masking.md)
- [Dynamic Tool Fetching Breaks KV Cache](../patterns/anti-patterns/dynamic-tool-fetching-cache-break.md)
- [Cache-Prefix Staggering for Sibling Agent Fan-Out](../patterns/multi-agent/cache-prefix-staggering.md) — timing parallel siblings so one writes the shared prefix and the rest read it
- [Context Compression Strategies](context-compression-strategies.md)
- [Typed Context Buys Addressability, Not Token Savings](typed-context-addressability.md) — a typed store that re-serializes each turn forfeits the prefix discount this page protects
- [Attributed Cache Misses: Reading Why a Prefix Diverged](attributed-cache-miss-diagnostics.md) — reading the provider's own reason code instead of inferring the cause from a creation-token spike
- [Batched Context Eviction for Cache Reuse](batched-context-eviction.md) — the eviction cadence that decides whether the growing history is cacheable
- [Path-Only File Mentions: Deferring @ Expansion](path-only-file-mentions.md) — cache-read pricing is what makes the cost case for deferring a mention weaker than the accuracy case
- [Manual Compaction as Dumb Zone Mitigation](manual-compaction-dumb-zone-mitigation.md)
  - long-form
