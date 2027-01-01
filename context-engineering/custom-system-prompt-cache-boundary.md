---
title: "Cache Breakpoint at a Dynamic Boundary in a Custom System Prompt"
description: "Add a marker line to a custom Claude Code system prompt so the static instructions above it keep their own cache breakpoint when per-run context below it changes."
tags:
  - context-engineering
  - cost-performance
  - claude
last_reviewed: 2026-12-10
maturity: emerging
---

# Cache Breakpoint at a Dynamic Boundary in a Custom System Prompt

> A marker line in a custom Claude Code system prompt gives the static text above it its own cache breakpoint.

Canonical web edition: https://agentpatterns.ai/context-engineering/custom-system-prompt-cache-boundary/ · CC BY 4.0

From v2.1.275 (v2.1.334 outside the Claude API and Claude Platform on AWS), Claude Code splits a custom system prompt into two blocks at a line that contains only `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__`. Put the instructions that never change above the line and the values that change per run below it. Without the split, "a change to the per-request part changes the whole system prompt, so the static instructions miss the cache too" ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts#cache-the-static-part-of-a-custom-prompt)).

## Which Claude Code version you need

The marker applies to `--system-prompt` and `--system-prompt-file`:

| Where Claude Code sends requests | Minimum version |
|---|---|
| Claude API or Claude Platform on AWS | v2.1.275 |
| Amazon Bedrock, Agent Platform, Foundry, or an LLM gateway | v2.1.334 |
| Any provider, with pre-release capabilities off (`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`) | v2.1.334 |

The CLI reference says the marker "Requires Claude Code v2.1.275 or later" ([CLI reference](https://code.claude.com/docs/en/cli-reference#system-prompt-flags)). The Agent SDK page adds that outside the Claude API and Claude Platform on AWS, "such as on Amazon Bedrock or an LLM gateway, splitting the prompt requires Claude Code v2.1.334 or later" ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts#cache-the-static-part-of-a-custom-prompt)).

The changelog lists both steps. Version 2.1.275 (September 17, 2026) improved prompt caching for the marker line: the text above it "is now cached globally, as the SDK's array form already is". Version 2.1.334 (December 1, 2026) changed `--system-prompt` with the marker line on Bedrock, Agent Platform, Foundry, gateways, or with experimental betas off: "the text above it gets its own cache breakpoint" ([Claude Code changelog](https://code.claude.com/docs/en/changelog#2-1-334)).

## Place the marker

Claude Code "splits the prompt at the first such line into the same two blocks and removes that line" ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts#cache-the-static-part-of-a-custom-prompt)). A prompt file for `--system-prompt-file` looks like this:

```text
<instructions that are the same on every run>

__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__

Customer plan: Enterprise. Other open tickets from this customer: 3.
```

In the TypeScript SDK, prefer the array form, "which carries the boundary without a marker line". The docs state that "The array form isn't available in the Python SDK" and describe the marker line only for the CLI flags, so test the Python path before you rely on it.

## Why it works

The API builds cache prefixes in the order `tools`, `system`, then `messages`. Because "the hash is cumulative, covering everything up to and including the breakpoint", a change to any earlier block changes the hash ([Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). Anthropic's guidance for a varying suffix is to "place the breakpoint at the end of the static prefix, not on the varying block". The marker puts the breakpoint there, so the next run can read the static block when the second block differs.

## Check that it works

Run the job twice inside the cache lifetime, then compare `cache_creation_input_tokens` and `cache_read_input_tokens` on the result messages ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts#cache-the-static-part-of-a-custom-prompt)). If creation stays high turn after turn, "something is changing in your prefix" ([Prompt caching in Claude Code](https://code.claude.com/docs/en/prompt-caching)). [Prompt Caching: Architectural Discipline for Agents](prompt-caching-architectural-discipline.md#verify-the-request-and-the-usage-meter) covers the wider routine. No cited source states a saving, so measure it.

## When this backfires

- A gateway can strip the cache markers. One documented gateway behavior "Removes the markers while returning success: your entire conversation history bills as uncached input on every turn", and a gateway that converts block-form system content to a plain string "drops the marker the same way" ([Prompt caching in Claude Code](https://code.claude.com/docs/en/prompt-caching)).
- The static part is too short. "Shorter prompts cannot be cached, even if marked with `cache_control`", and on the Claude API the minimum runs from 512 to 4,096 tokens depending on the model ([Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)).
- You resume a conversation. By default, Claude Code records the prompt on the first request and "every later request uses that recorded prompt", so new system prompt flag text on `--resume` or `--continue` takes effect only after compaction or in a new one ([CLI reference](https://code.claude.com/docs/en/cli-reference#system-prompt-flags-in-resumed-conversations)).
- Runs sit further apart than the cache lifetime. In Claude Code the main conversation gets a five-minute TTL on an API key, a cloud provider or usage credits, and a one-hour TTL on a Claude subscription within plan usage, unless you set `promptCacheTtl` ([Prompt caching in Claude Code](https://code.claude.com/docs/en/prompt-caching#which-ttl-each-request-gets)).

An alternative skips the marker: keep the whole system prompt identical and send per-run values in the first user message. The system prompt then stays one string. The cost is weight. The SDK docs say, about auto memory text moved into a user message, that instructions there "carry marginally less weight than the same text in the system prompt" ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts#improve-prompt-caching-across-users-and-machines)). Choose the marker when the per-run text must stay in the system prompt.

## Example

The Agent SDK docs show a support agent that loads its triage instructions from a file and receives one ticket per request in the TypeScript SDK ([Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts#cache-the-static-part-of-a-custom-prompt)):

```typescript
import { readFile } from "node:fs/promises";
import { query, SYSTEM_PROMPT_DYNAMIC_BOUNDARY } from "@anthropic-ai/claude-agent-sdk";

const instructions = await readFile("triage-instructions.md", "utf8");
const ticketContext = "Customer plan: Enterprise. Other open tickets from this customer: 3.";

for await (const message of query({
  prompt: "Triage ticket 4821",
  options: {
    systemPrompt: [instructions, SYSTEM_PROMPT_DYNAMIC_BOUNDARY, ticketContext]
  }
})) {
  // ...
}
```

The SDK sends the strings before the marker as one text block and the strings after it as a second block, "each with its own cache breakpoint". If the array holds more than one marker, the first is the split.

## Key Takeaways

- The marker splits the prompt into a static block and a per-run block, each with its own cache breakpoint.
- The version floor is v2.1.275 on the Claude API and Claude Platform on AWS, and v2.1.334 on Bedrock, Agent Platform, Foundry, gateways, or with experimental betas off.
- Compare `cache_creation_input_tokens` and `cache_read_input_tokens` across two runs to measure the saving.
- By default, a resumed session reuses its recorded prompt, so per-run values belong in fresh conversations or in the user message.

## Related

- [Exclude Dynamic System Prompt Sections for Cross-Machine Cache Sharing](exclude-dynamic-system-prompt-sections.md) — the preset-only counterpart, ignored when you pass a custom prompt
- [Static Content First for Cache Hits](static-content-first-caching.md)
- [Prompt Caching: Architectural Discipline for Agents](prompt-caching-architectural-discipline.md)
- [Attributed Cache-Miss Diagnostics](attributed-cache-miss-diagnostics.md)
- [Mid-Session Config Cache Invalidators](../patterns/anti-patterns/mid-session-config-cache-invalidators.md)
