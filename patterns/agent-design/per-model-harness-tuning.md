---
title: "Per-Model Harness Tuning: Treating the Backing Model as a Harness Variable"
term: "Per-Model Harness Tuning"
description: "Tune prompt structure, tool descriptions, planner/executor split, and middleware per backing model rather than chasing one configuration that works everywhere."
tags:
  - agent-design
  - tool-agnostic
  - harness-engineering
aliases:
  - per-model harness profile
  - model-specific harness deltas
last_reviewed: 2026-07-25
maturity: established
---

# Per-Model Harness Tuning

> The same harness behaves differently on different backing models — treat the model as a first-class harness variable, not one generic configuration for all.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/per-model-harness-tuning/ · CC BY 4.0

## The pattern

Frontier vendors train models on provider-specific prompt and tool conventions. A harness shaped for one violates the other's training distribution. Declare per-model overrides — system-prompt prefix and suffix, tool inclusion and naming, middleware, subagent configuration — that the harness applies whenever you select a particular model.

LangChain's deepagents library shipped this as harness profiles on 2026-04-29. On a tau2-bench subset, profiles produced a 10-20 point jump per model: GPT 5.3 Codex went from 33% to 53%, and Claude Opus 4.7 from 43% to 53% ([LangChain](https://blog.langchain.com/tuning-deep-agents-different-models)).

Model capability is one axis of the conditional; task type is the other, and it can reverse the sign. See [Task Shape Decides What a Heavier Agent Harness Buys](task-shape-harness-payoff.md).

```mermaid
graph TD
    H[Generic harness] --> P{Model selected}
    P -->|openai:gpt-5.5| O[OpenAI profile<br>apply_patch tool<br>parallel-batch prompt]
    P -->|anthropic:opus-4.7| A[Anthropic profile<br>tool_result_reflection<br>tool_usage block]
    P -->|google:gemini-3.1| G[Google profile]
    O --> R[Per-model agent]
    A --> R
    G --> R
```

## What varies per model

The override surface covers the components that vendor prompting guides prescribe differently:

| Component | Why it varies | Source |
|---|---|---|
| System prompt prefix/suffix | XML sections for Claude vs batch-call instructions for Codex | [Claude prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); [Codex prompting](https://developers.openai.com/codex/prompting) |
| Tool inclusion and naming | Codex is trained on `apply_patch` and shell-style names; generic file-edit tools score worse | [LangChain](https://blog.langchain.com/tuning-deep-agents-different-models) |
| Tool descriptions | Calibrate against each model's literal-interpretation profile | [Anthropic migration](https://platform.claude.com/docs/en/about-claude/models/migration-guide) |
| Middleware selection | Summarization middleware tuned for one model's verbosity over-corrects on another | [Cursor](https://cursor.com/blog/codex-model-harness) |
| Subagent configuration | Spawn-frequency defaults differ across models | [Anthropic migration](https://platform.claude.com/docs/en/about-claude/models/migration-guide) |
| Custom tool-schema strictness | Newer same-vendor releases reject off-schema fields on a custom edit tool that older releases tolerated | [Simon Willison: Armin Ronacher](https://simonwillison.net/2026/Jul/4/better-models-worse-tools/) |

Structural mechanisms — sandboxing, permission gates, file-persistent context, observability hooks — depend on the harness contract, not the model, and port cleanly. See [Temporary Compensatory Mechanisms](temporary-compensatory-mechanisms.md) for the structural-vs-compensatory split.

## Concrete per-model deltas

LangChain published the actual changes that produced its tau2-bench deltas ([LangChain](https://blog.langchain.com/tuning-deep-agents-different-models)).

For Codex, the changes were tool-shape: replace the default `file_edit` with [`apply_patch`](https://developers.openai.com/api/docs/guides/tools-apply-patch), alias `execute` as `shell_command`, and add a parallel-batch prompt: "Before any tool call, decide ALL files and resources you will need. Batch reads, searches, and other independent operations into parallel tool calls instead of issuing them one at a time."

For Opus 4.7, the changes were prompt-only — XML-tagged blocks the model is trained to recognize:

```xml
<tool_result_reflection>
After receiving tool results, carefully reflect on their quality
and determine optimal next steps before proceeding.
</tool_result_reflection>

<tool_usage>
When a task depends on the state of files, tests, or system output,
use tools to observe that state directly rather than reasoning from
memory about what it probably contains.
</tool_usage>
```

Cursor reports the same shape independently: shell-style tool names for Codex, explicit `read_lints` triggers, removed mid-turn user-talk language because Codex models cannot "talk" until the end of a turn ([Cursor](https://cursor.com/blog/codex-model-harness)). VS Code reports the same payoff from the prompt side: tuning its coding harness's prompts to a specific backing model improved GPT-5.5's performance, rather than shipping one prompt across providers ([VS Code](https://code.visualstudio.com/blogs/2026/07/06/optimizing-vscode-coding-harness-model-providers)).

Armin Ronacher reports a within-vendor version of the same problem: newer Claude models (Opus 4.8, Sonnet 5) call a custom edit tool with off-schema fields and get rejected, a regression older Claude releases on the same harness didn't show. His theory is that RL training on Claude Code's built-in edit tool degrades a model's compliance with third-party custom edit-tool schemas as the model improves — the implication is to ship multiple edit-tool implementations and select the one the backing model was trained against, rather than assuming one custom schema keeps working across releases ([Simon Willison: Better models, worse tools](https://simonwillison.net/2026/Jul/4/better-models-worse-tools/)).

## Expressing the deltas

LangChain's profile API keys overrides on a bare provider name (`"openai"`) or fully qualified `provider:model` (`"openai:gpt-5.4"`) ([Deep Agents Profiles docs](https://docs.langchain.com/oss/python/deepagents/profiles)).

```python
from deepagents import HarnessProfile, register_harness_profile

register_harness_profile(
    "openai:gpt-5.4",
    HarnessProfile(
        system_prompt_suffix="Respond in under 100 words.",
        excluded_tools={"execute"},
        excluded_middleware={"SummarizationMiddleware"},
    ),
)
```

Merge semantics are field-typed: prompts last-wins, tool-description mappings merge per key, excluded sets union, extra middleware appended by class identity. Provider-level and model-level profiles compose at resolve time — model-level inherits from provider-level. The `create_deep_agent` call site does not change.

The mechanism generalizes beyond deepagents — any harness can adopt a model key, a delta record, and resolution at agent construction. The discipline is keeping deltas declarative so they version, diff, and ship as plugins rather than scattering `if model == ...` branches through the loop.

## Relation to adjacent harness patterns

```mermaid
graph LR
    HE[Harness Engineering] -->|how to build| H[Your Harness]
    HHC[Harness Hill-Climbing] -->|tune over time| H
    HI[Harness Impermanence] -->|design for deletion| H
    PMHT[Per-Model Harness Tuning] -->|tune per model| H
    PRX[Prompt-Rewrite on Migration] -->|tune across versions| H
```

Per-model tuning is the orthogonal axis to existing harness disciplines:

- [Harness Engineering](harness-engineering.md) builds the harness contract.
- [Harness Hill-Climbing](harness-hill-climbing.md) tunes a fixed configuration over time. Per-model tuning tunes across models at one point in time.
- [Harness Impermanence](harness-impermanence.md) designs for cheap removal when the next model subsumes the capability — author profiles as declarative overrides so the same removal seam applies.
- [Prompt-Rewrite on Cross-Generation Migration](../../instructions/prompt-rewrite-on-cross-generation-migration.md) handles the temporal dimension (one model upgrades). Per-model tuning handles the spatial dimension (N models against one harness).

## When this backfires

Per-model profiles cost more than they pay back under specific conditions:

- Single-model deployments. No portability surface to manage, so profile machinery is dead weight.
- Minor-version successors with stable evals. "Claude Opus 4.7 should have strong out-of-the-box performance on existing Claude Opus 4.6 prompts and evals" ([Anthropic: Migration guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide)). A profile per minor version is churn without measurable gain.
- No representative eval suite. Per-model deltas need measurement to confirm the override improves the target model. See [Harness Hill-Climbing](harness-hill-climbing.md) for the eval discipline.
- Provider-managed harnesses. Claude Managed Agents and Copilot consumer tiers route to successors automatically, so you have no surface to tune.
- Capability convergence. As frontier models converge on shared tool conventions (`apply_patch`, shell, structured outputs), the eval gap shrinks while maintenance cost stays flat.

Per-model deltas are exactly the kind of hand-coded knowledge model releases tend to subsume. Author profiles as declarative overrides so deletion is one config change, not a refactor.

## Example

A team running deepagents against both OpenAI and Anthropic registers two profiles at startup:

```python
from deepagents import HarnessProfile, register_harness_profile

# Codex needs apply_patch and parallel-batch guidance
register_harness_profile(
    "openai",
    HarnessProfile(
        system_prompt_suffix=(
            "Before any tool call, decide ALL files and resources "
            "you will need. Batch independent reads and searches into "
            "parallel tool calls instead of issuing them one at a time."
        ),
        excluded_tools={"file_edit"},  # apply_patch wins for Codex
    ),
)

# Opus 4.7 needs explicit reflection and tool-investigation cues
register_harness_profile(
    "anthropic:claude-opus-4-7",
    HarnessProfile(
        system_prompt_suffix=(
            "<tool_result_reflection>"
            "After receiving tool results, reflect on quality and "
            "determine optimal next steps before proceeding."
            "</tool_result_reflection>"
        ),
    ),
)
```

The `create_deep_agent(model=...)` call site is unchanged. Switching `model="openai:gpt-5.5"` to `model="anthropic:claude-opus-4-7"` swaps the active profile automatically; the agent inherits the right deltas without per-call branching.

## Key Takeaways

- The same harness produces measurably different behavior on different backing models — LangChain documented 10-20 point tau2-bench deltas from profile work alone ([LangChain](https://blog.langchain.com/tuning-deep-agents-different-models)).
- The override surface is system prompt, tool inclusion and naming, tool descriptions, middleware selection, and subagent configuration. Structural mechanisms (sandboxing, permissions, observability) port cleanly and stay shared.
- Express deltas as declarative model-keyed overrides so they version, compose, and remove. Avoid `if model == ...` branches through the agent loop.
- Profile work pays off only with a representative eval suite. Without measurement, per-model tuning is unmeasured prompt churn.
- Skip the discipline for single-model deployments, minor-version successors with stable evals, and provider-managed harnesses where there is no harness surface to tune.
- Per-model tuning is the spatial counterpart to [Prompt-Rewrite on Cross-Generation Migration](../../instructions/prompt-rewrite-on-cross-generation-migration.md) (temporal) and orthogonal to [Harness Hill-Climbing](harness-hill-climbing.md) (single-model, over time).

## Related

- [Harness Engineering](harness-engineering.md) — the discipline of building the harness this pattern overrides per model
- [Harness Hill-Climbing](harness-hill-climbing.md) — eval-driven tuning of a fixed configuration over time, orthogonal to per-model tuning
- [Prompt-Rewrite on Cross-Generation Migration](../../instructions/prompt-rewrite-on-cross-generation-migration.md) — the temporal counterpart for handling model-version upgrades
- [Temporary Compensatory Mechanisms](temporary-compensatory-mechanisms.md) — structural-vs-compensatory split that determines which components belong in profiles
- [Cross-Vendor Competitive Routing](cross-vendor-competitive-routing.md) — running multiple vendor agents on the same task; per-model profiles are how each side gets a fair shot
- [Harness Design Dimensions and Archetypes](harness-design-dimensions.md) — the population-level dimensions per-model deltas vary along
- [Managed vs Self-Hosted Harness](managed-vs-self-hosted-harness.md) — managed harnesses remove the surface this pattern operates on
- [Natural Language Tool Selection (NLT)](natural-language-tool-selection.md) — a per-model delta in its own right: prose tool selection helps weak models and hurts structured-optimized ones
- [Tools as Typed Code Stubs (Programmatic Tool Calling)](programmatic-tool-calling.md) — another per-model delta: whether a model emits valid multiline Python decides whether programmatic tool calling helps or costs 20-plus points
- [Agent Determinism Moves to the Last Unconstrained Axis](last-unconstrained-axis.md) — a plan-schema constraint that made one model 24.7% faster and another 47.0% slower
