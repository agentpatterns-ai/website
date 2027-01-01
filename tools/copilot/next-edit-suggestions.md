---
applies_to: "copilot@1.x"
title: "Next Edit Suggestions Paradigm for AI Agent Development"
description: "A proactive editing paradigm where the AI predicts both where and what to edit next, sitting between reactive autocomplete and autonomous agent mode in the assistance spectrum."
aliases:
  - NES
  - next-edit completions
tags:
  - context-engineering
  - copilot
  - code-generation
last_reviewed: 2026-09-27
---

# Next Edit Suggestions Paradigm

> A proactive editing paradigm where the AI predicts both *where* and *what* to edit next — between reactive autocomplete and autonomous agent mode.

Canonical web edition: https://agentpatterns.ai/tools/copilot/next-edit-suggestions/ · CC BY 4.0

## Three paradigms of AI-assisted editing

Next Edit Suggestions watches edits in progress and predicts the next location and change, rather than waiting for the cursor to arrive. It fills the gap between line-level autocomplete (reactive, cursor-bound) and agent mode (autonomous, multi-file) ([GitHub Docs, features overview](https://docs.github.com/en/copilot/get-started/features)).

| Paradigm | Initiative | Scope | Trigger |
|----------|-----------|-------|---------|
| Autocomplete | Reactive | Token/line at cursor | Keystroke |
| Next Edit Suggestions (NES) | Proactive | Edit at predicted location | Change pattern detection |
| Agent mode | Autonomous | Multi-file changes | Explicit instruction |

Read the rows as user-facing behavior. The first two no longer run on separate models, which [Custom model architecture](#custom-model-architecture) covers.

## How NES works

NES watches your editing patterns and predicts the next related edit. A gutter arrow marks the location. Tab navigates to it, and Tab again accepts it. This is the key difference from autocomplete: NES predicts edits to existing code at predicted locations, not completions at the cursor ([VS Code docs](https://code.visualstudio.com/docs/copilot/ai-powered-suggestions)).

### Core use cases

- Error correction: typos, inverted conditionals, incorrect operators.
- Intent propagation: rename `Point` to `Point3D` once, and NES suggests cascading updates across dependent code.
- Refactoring help: after you paste code, NES suggests style adjustments to match the surrounding conventions ([VS Code docs](https://code.visualstudio.com/docs/copilot/ai-powered-suggestions)).

## Custom model architecture

NES does not use a general-purpose LLM. It runs a purpose-built, low-latency, task-specific model designed for real-time in-editor response — frontier models were "accurate but too slow for an in-editor experience" ([GitHub blog](https://github.blog/ai-and-ml/github-copilot/evolving-github-copilots-next-edit-suggestions-through-custom-model-training/)).

NES no longer runs on a model of its own. The VS Code team replaced the separate completions, NES, and long-distance NES models with one unified "3-in-1" model, built on the data and training lessons of the standalone models ([VS Code blog, Sept 2026](https://code.visualstudio.com/blogs/2026/09/16/building-the-github-copilot-inline-suggestions-model-part-one)).

### Training on editing sessions, not code snapshots

PR diffs were insufficient because they show "only the final state, not the intermediate edits." The team collected real editing session data from internal volunteers, capturing the temporal sequence of changes. A smaller volume of high-quality edit data produced better models than larger volumes of less curated data ([GitHub blog](https://github.blog/ai-and-ml/github-copilot/evolving-github-copilots-next-edit-suggestions-through-custom-model-training/)).

### Reinforcement learning refinement

Supervised fine-tuning teaches good edits but cannot explicitly penalize bad ones. The team applied reinforcement learning using a "large reasoning model with specific grading criteria" to help NES "better avoid generating bad edit suggestions when faced with out-of-distribution cases" ([GitHub blog](https://github.blog/ai-and-ml/github-copilot/evolving-github-copilots-next-edit-suggestions-through-custom-model-training/)).

## Knowing when not to suggest

NES must suppress suggestions that would not help — too many break focus; too few miss opportunities. The November 2025 release reported ([GitHub blog](https://github.blog/ai-and-ml/github-copilot/evolving-github-copilots-next-edit-suggestions-through-custom-model-training/)):

| Metric | Change vs. Baseline |
|--------|-------------------|
| Acceptance rate | +26.5% |
| Shown rate | -24.5% |
| Hide rate | -25.6% |

Fewer suggestions shown, more accepted, fewer dismissed.

The unified 3-in-1 model delivered a 10.1% decrease in dismissals. One client behavior change on its own was responsible for a 26% dismissal-rate swing ([VS Code blog, 23 September 2026](https://code.visualstudio.com/blogs/2026/09/23/building-the-github-copilot-inline-suggestions-model-part-two)). The client moved the metric further than the new model did, so hold the client constant when you benchmark your own suggestion surface.

## Configuration

NES is generally available in VS Code and Visual Studio, and in public preview for JetBrains IDEs ([GitHub changelog, Aug 2025](https://github.blog/changelog/2025-08-29-copilots-next-edit-suggestion-nes-in-public-preview-in-jetbrains/)) and for Xcode and Eclipse ([GitHub changelog, Nov 2025](https://github.blog/changelog/2025-11-18-github-copilot-next-edit-suggestions-nes-now-in-public-preview-for-xcode-and-eclipse/)). Business and Enterprise users require admin opt-in to "Editor Preview Features." In VS Code, toggle `github.copilot.nextEditSuggestions.enabled` ([VS Code docs](https://code.visualstudio.com/docs/copilot/ai-powered-suggestions)).

### Configurable eagerness

Paid Copilot subscribers in VS Code can choose Eagerness in the Copilot settings menu with NES enabled. The [VS Code announcement](https://code.visualstudio.com/blogs/2026/10/27/configurable-eagerness) carries an October 26, 2026 byline despite its October 27 URL.

The blog defines model-training eagerness through suggestion frequency and edit size. Low favors fewer, smaller edits; medium preserves baseline behavior; high favors more proactive, larger edits. These settings guide behavior rather than impose strict limits ([training definition](https://code.visualstudio.com/blogs/2026/10/27/configurable-eagerness#_introducing-configurable-eagerness)).

The extension describes the control differently. Its [setting strings](https://github.com/microsoft/vscode-copilot-chat/blob/5863f5a7088958050792b5dccbe8b46c6e13eccc/package.nls.json) describe frequency and delay: low shows fewer suggestions with longer delays; high shows more with minimal delay. Its [configuration declaration](https://github.com/microsoft/vscode-copilot-chat/blob/5863f5a7088958050792b5dccbe8b46c6e13eccc/package.json) tags `github.copilot.nextEditSuggestions.eagerness` as advanced and experimental. The allowed values are `auto`, `low`, `medium`, and `high`; the declared default is `auto`. Keep that setting default separate from the blog's medium model baseline.

In vendor-reported A/B experiments, low produced a 29% lower dismissal rate and 28% shorter suggestions than medium. High produced 40% more accepted-and-retained characters, 40% more shown suggestions, and 22% longer suggestions than medium. High also increased raw dismissals; its dismissal rate did not change significantly ([online results](https://code.visualstudio.com/blogs/2026/10/27/configurable-eagerness#_online-results)). These interaction metrics do not establish productivity or code safety. Inspect proposed edits at every setting; see [Tab acceptance and critical engagement](../../patterns/anti-patterns/tab-accept-critical-engagement-gap.md).

## Pattern implications

NES surfaces a general principle: match the AI's initiative level to the task.

- Autocomplete works for forward-moving composition, where you know the direction.
- NES works for cascading edits, where one change implies others you would make manually.
- [Agent mode](agent-mode.md) works for well-scoped tasks, where you can specify the goal and verify the result.

The wrong paradigm creates friction. Agent mode for a simple rename is overhead. Autocomplete for a cross-file refactor means you visit each location by hand. NES fills the gap: proactive enough to find related edit locations, constrained enough to suggest only the edit rather than act on its own.

## When this backfires

- Exploratory sessions: when the target shape of the code is unsettled, NES suggestions reflect a pattern that does not yet exist, so they are noise rather than useful propagation.
- Semantic refactors: NES propagates syntactic patterns and does not reason about semantic intent. Renaming a method whose callers need different argument signatures produces plausible-but-wrong suggestions.
- Overloaded symbol semantics: when a renamed symbol has different meanings in different contexts (for example, `id` as both a DOM attribute and a database key), NES conflates the two.
- Tab key conflict: Tab-to-navigate and Tab-to-accept conflict with Tab-for-indentation habits and with snippet extensions, which causes false acceptances during the learning period.
- Admin friction: Business and Enterprise orgs require admin opt-in to "Editor Preview Features" ([VS Code docs](https://code.visualstudio.com/docs/copilot/ai-powered-suggestions)), which delays availability in locked-down environments.

## Example

A developer renames a TypeScript interface property from `userId` to `accountId` in one file. NES detects the rename and places a gutter arrow at the next usage of `userId`. Tab jumps to the location; Tab again accepts the replacement. The developer continues Tab-Tab across function parameters, destructuring assignments, and JSDoc references — and, via the same gutter-arrow flow, through imported modules and test files — without manually searching for occurrences. Escape at any arrow dismisses that suggestion.

## Key Takeaways

- NES sits between autocomplete and agent mode: proactive enough to find related edit locations, constrained enough to suggest only the edit rather than act autonomously.
- It runs a purpose-built low-latency model, now unified with inline completions. The standalone NES model behind it was trained on editing sessions rather than PR diffs and refined with RL to suppress unhelpful suggestions.
- Match the paradigm to the task: autocomplete for forward composition, NES for cascading edits, agent mode for well-scoped goals.
- NES is GA in VS Code and Visual Studio and in public preview for JetBrains, Xcode, and Eclipse — admin opt-in is required for Business/Enterprise orgs.

## Related

- [Agent Mode](agent-mode.md)
- [Agent Backpressure](../../patterns/agent-design/agent-backpressure.md)
- [Codebase Readiness](../../patterns/agent-design/codebase-readiness.md)
- [Convenience Loops and AI-Friendly Code](../../human/convenience-loops-ai-friendly-code.md)
