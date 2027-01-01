---
title: "Dynamic System Prompt Composition"
description: "Assemble system prompts at runtime from priority-ordered sections, toggled by mode and provider, with cacheable and dynamic regions kept separate."
term: "Dynamic System Prompt Composition"
tags:
  - context-engineering
  - instructions
  - source:opendev-paper
  - tool-agnostic
aliases:
  - modular prompt assembly
  - composable system prompts
last_reviewed: 2026-06-13
maturity: established
---

# Dynamic System Prompt Composition

> Assemble system prompts at runtime from modular, priority-ordered sections, toggled by mode and provider, with cacheable content kept separate from dynamic content.

Canonical web edition: https://agentpatterns.ai/context-engineering/dynamic-system-prompt-composition/ · CC BY 4.0

Learn it hands-on: [Assembling the Prompt](https://learn.agentpatterns.ai/context-engineering/assembling-the-prompt/), a guided lesson with quizzes.

## Why static prompts break down

A single static system prompt works for simple agents. As capabilities grow, prompts accumulate sections for identity, code quality rules, safety constraints, interaction guidance, and context awareness. Every conversation then pays the token cost for every section, whether or not it applies.

Dynamic composition addresses this by assembling the system prompt at runtime from modular sections, including only what applies to the current mode, provider, and session state ([Bui, 2026 §2.3.1](https://arxiv.org/abs/2603.05344)).

## Priority-ordered sections

Each section carries a numeric priority that sets the assembly order ([Bui, 2026 §2.3.1](https://arxiv.org/abs/2603.05344)). The paper names five functional tiers (Core Identity, Tool Definitions, Safety and Rules, Provider-Specific Guidance, and Dynamic Context) without assigning specific numeric ranges. The table below shows one way to map those tiers to a numeric scheme:

| Priority range | Functional tier (illustrative) | Example content |
|---------------|--------------------------------|-----------------|
| 10 to 30 | Core identity | Agent role, capabilities, boundaries |
| 40 to 50 | Tool definitions | Tool schemas, capability declarations |
| 55 to 65 | Safety and rules | Style rules, safety constraints |
| 70 to 80 | Provider-specific guidance | Provider-optimized instructions |
| 85 to 95 | Dynamic context | Session state, memory injection |

The final prompt includes only the enabled sections. You can toggle sections per conversation mode: planning mode omits code quality rules, and execution mode omits planning heuristics ([Bui, 2026 §2.3.1](https://arxiv.org/abs/2603.05344)).

## Mode-specific variants

Different execution modes require different prompt emphasis. OPENDEV defines planning, thinking, and normal execution modes, each with a distinct prompt variant that includes only the constraints relevant to that mode ([Bui, 2026 §2.3.1](https://arxiv.org/abs/2603.05344)).

This keeps each mode's prompt free of instructions it does not need, rather than loading every constraint into every conversation.

## Provider-specific sections

Conditional blocks inject provider-optimized instructions (Claude-specific, GPT-specific, or open-source model instructions) without bloating the prompt for other providers. The prompt assembly layer picks the right blocks based on the active model ([Bui, 2026 §2.3.1](https://arxiv.org/abs/2603.05344)).

## Caching-aware structure

Prompt structure directly affects API cache efficiency. Separate cacheable sections (core prompt, tool schemas) from dynamic sections (session history, system reminders) so the stable prefix never shifts between requests ([Bui, 2026 §3.1](https://arxiv.org/abs/2603.05344)). Anthropic's prompt caching matches the prefix up to a designated breakpoint. Any change to earlier tokens invalidates the cache for everything that follows ([Anthropic, Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). Modular composition enforces this structurally: identity and tool schemas are always assembled first, so the cacheable prefix remains constant even as dynamic sections vary.

## Two-tier fallback

If custom section loading fails (corrupted config, missing files), prompt assembly falls back to default sections. The agent remains functional with baseline capabilities rather than failing entirely ([Bui, 2026 §2.3.1](https://arxiv.org/abs/2603.05344)).

## Example

The Python snippet below assembles a system prompt at runtime from priority-ordered section objects. It filters sections by the active mode and the current provider, then sorts and joins them.

```python
from dataclasses import dataclass, field

@dataclass
class PromptSection:
    priority: int
    content: str
    modes: list[str] = field(default_factory=lambda: ["planning", "execution", "normal"])
    providers: list[str] = field(default_factory=lambda: ["anthropic", "openai"])

SECTIONS: list[PromptSection] = [
    PromptSection(
        priority=10,
        content="You are an autonomous software engineering agent. You reason step-by-step before acting.",
    ),
    PromptSection(
        priority=45,
        content="Format all responses as structured Markdown. Use headers for sections, fenced code blocks for code.",
    ),
    PromptSection(
        priority=60,
        content="Follow PEP 8. Write type annotations. Every public function must have a docstring.",
        modes=["execution"],
    ),
    PromptSection(
        priority=75,
        content="In planning mode, produce a numbered task list before writing any code.",
        modes=["planning"],
    ),
    PromptSection(
        priority=80,
        content="<claude_specific>Prefer tool use over free-form reasoning when a tool can answer the question directly.</claude_specific>",
        providers=["anthropic"],
    ),
    PromptSection(
        priority=90,
        content="Current session state: {session_state}",  # filled at runtime
    ),
]

def compose_prompt(mode: str, provider: str, session_state: str) -> str:
    active = [
        s for s in SECTIONS
        if mode in s.modes and provider in s.providers
    ]
    active.sort(key=lambda s: s.priority)
    return "\n\n".join(
        s.content.format(session_state=session_state) for s in active
    )

# Planning mode with Anthropic — omits the execution-only code quality section
system_prompt = compose_prompt(
    mode="planning",
    provider="anthropic",
    session_state="task: refactor auth module",
)
```

Sections at priority 10–45 are stable across requests and can be cached at the API level. The mode-specific sections at 60 and 75 are mutually exclusive, so only one is ever included. The provider-specific block at priority 80 is injected only for Anthropic and is absent for OpenAI calls. That keeps cross-provider [prompt bloat](../patterns/anti-patterns/prompt-tinkerer.md) out of the prompt without branching the calling code.

## When this backfires

Runtime composition can defeat the caching goal it was meant to enable. Lumer et al. show that naive composition can increase latency and cost for long-horizon agent tasks when dynamic content is sprinkled through the prompt, or tool results are left inside the cached region. Their guidance is to place dynamic content at the end and to exclude tool results from the cacheable region ([Lumer et al., 2026](https://arxiv.org/abs/2601.06007)). The pattern is also worse than a single static prompt when:

1. Combinations explode in testing. With N sections and M modes, testable combinations grow multiplicatively. A section that works in isolation may degrade behavior when combined with another that contradicts or duplicates its framing.

2. Dynamic sections open a prompt-injection surface. Session-state and user-provided content need sanitizing before inclusion. Static sections have no injection surface.

3. Over-modulation invalidates the cache. A conditionally included section that appears early in priority order invalidates the cache for every token that follows. [Reserve dynamic sections for the end of the priority stack](static-content-first-caching.md).

4. Wording churns across deploys. Re-ordering or re-wording mode- or provider-specific blocks between releases invalidates cached prefixes across all sessions. Composition widens the effect of each wording change across many sessions.

When the task set is narrow and well-defined, a single authored system prompt is simpler to test and audit. Reach for dynamic composition when the agent operates across genuinely distinct modes or providers, not as a default.

## Key Takeaways

- Assign priorities in the 10 to 95 range (identity and tools low, session state high) so the assembly order stays predictable across every mode and provider.
- Toggling sections by mode saves context, but test every mode-provider combination before shipping. Testable combinations grow multiplicatively as sections and modes stack.
- Review each provider-specific block against [prompt bloat](../patterns/anti-patterns/prompt-tinkerer.md) before merging. A section that reads fine alone can still degrade behavior when it duplicates or contradicts another provider's framing.
- Order dynamic sections last in the priority stack. A conditional section placed earlier invalidates the cached prefix for every token after it.
- Freeze the wording of mode- and provider-specific blocks between releases. A single rewrite invalidates cached prefixes across every session using that block.

## Related

- [System Prompt Altitude](../instructions/system-prompt-altitude.md)
- [Agentic Context Description Language (ACDL)](../standards/acdl-context-description-language.md)
- [Prompt Layering: How Instructions Stack and Override](prompt-layering.md)
- [Layered Instruction Scopes](../instructions/layered-instruction-scopes.md)
- [Prompt Caching as Architectural Discipline](prompt-caching-architectural-discipline.md)
- [Structure Prompts with Static Content First to Maximize Cache Hits](static-content-first-caching.md)
- [Phase-Specific Context Assembly for AI Agent Development](phase-specific-context-assembly.md)
- [Layered Context Architecture](layered-context-architecture.md)
