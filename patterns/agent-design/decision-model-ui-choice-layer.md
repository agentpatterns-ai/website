---
title: "Decision Models as a Typed Choice Layer for Generative UI"
term: "Typed UI Choice Layer"
description: "A decision model can make a generated screen's layout choices when you describe the screens in advance, set a fallback, and check thresholds on your traffic."
tags:
  - agent-design
  - tool-agnostic
aliases:
  - decision model component selection
  - typed UI choice layer
last_reviewed: 2026-12-23
maturity: emerging
---

# Decision Models as a Typed Choice Layer for Generative UI

> A decision model can make the choices behind a generated screen, if you describe the screens in advance.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/decision-model-ui-choice-layer/ · CC BY 4.0

The layer pays off when your agent draws screens you can describe in advance, such as forms or receipts ([Spencer and Motwani, Google, December 2026](https://developers.googleblog.com/using-decision-models-with-a2ui/)). You also need a fallback and labeled traffic to check thresholds. Express is the format in which the LLM writes the screen. For open-ended requests that need a screen no template covers, the A2UI guide says to keep it, or keep its fallback on ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).

## Which choices move

An LLM writing a screen makes five decisions in one generation. It decides whether to show one, which components to use and how to lay them out. It also picks optional components and slot values ([Google](https://developers.googleblog.com/using-decision-models-with-a2ui/)).

The [A2UI](../../standards/a2ui.md) extension package `a2ui-agent-experimental` turns each into a typed question, and the model returns a probability with each answer. Google's post states: "It can only pick from the options a question lists, so it cannot produce a component that isn't in the catalog" ([Google](https://developers.googleblog.com/using-decision-models-with-a2ui/)). The data, labels and actions stay with the LLM ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).

```mermaid
graph TD
    U[User request] --> R{Router}
    R -->|no screen| T[Text reply]
    R -->|no template| X[LLM writes Express]
    R -->|template fits| B[LLM writes content]
    B --> F{DecisionFormat}
    F -->|confident| S[Render template]
    F -->|unsure, fallback set| E[Fallback]
    F -->|unsure, no fallback| D[Degraded render]
```

The diagram omits the cache, delete and direct-binding paths.

## What low confidence does at each stage

The [guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx) gives these defaults.

| Stage | Runs | Default cutoff | When unsure |
|---|---|---|---|
| `DecisionCascadeRouter` | Before the LLM | 0.70 template match | Next-ranked catalog tier |
| `DecisionFormat` | After the LLM writes content | Several, in `DecisionFormatConfig` | Fallback; without one, a degraded render or an error |
| `ProseSurfaceUpgrader` | After a plain-text reply | 0.5 gate, 0.65 template | Abstains, text only |
| Decision predicate | On a form edit | P(yes) of at least 0.5 passes | Returns `false` below 0.5 |

## Unsure turns can still render

When no template is a confident match, `DecisionFormat` can render anyway. "If you configured no fallback, call 2 still fills the closest template, and the result is marked degraded" ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).

Pass `fallback_fn`, or ask the LLM for a `fallbackDsl` snippet in your prompt, because the default prompt rules do not ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)). Then alert on `SynthesisResult.degraded`.

## What the vendor numbers show

In Google's tests on 16 structured screens, "`DecisionFormat` passed as many runs as A2UI Express (93.8%), with 12x fewer input tokens" ([Google](https://developers.googleblog.com/using-decision-models-with-a2ui/)). That is a tie on pass rate, and the post gives no run count or variance.

The A2UI guide reports Typeahead median batch latencies of 117 ms on Jev (`jev-1.14.0`) and 289 ms on `gemini-decision-2`, over 30 batches per model with a median of six questions. These are per-batch figures, not end-to-end turn times, and they vary by region and network ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).

## Why it works

An LLM writing in Express spells out each choice token by token. Often the options are only components and templates you already defined. Before its first token it also has to read the full component catalog, and the screen cannot fill in faster than it generates tokens ([Google](https://developers.googleblog.com/using-decision-models-with-a2ui/)). The `DecisionFormat` prompt rules contain no catalog schema ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)). A decision model answers a batch of closed questions in parallel. Each decision has its own probability, so you can log, test and tune it on its own ([Google](https://developers.googleblog.com/using-decision-models-with-a2ui/)).

## When this backfires

- Most turns miss your templates. A `DecisionFormat` turn that falls back "costs the same as an Express turn" ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).
- A request has no right option. TypedBench withheld the true option on ticket-routing items. The hosted model Jev 1.13.0 then abstained "only about half the time", even with a "none of the above" option ([Sharma et al., TypedBench](https://arxiv.org/abs/2610.11392v2)). This was not a UI task, but the SDK's choice questions also offer `none` ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).
- Wording or model changes. In the same benchmark, restating one priority rule moved Jev's accuracy by 24 points. The authors conclude that calibration has to be "measured per model, primitive, and question" ([TypedBench](https://arxiv.org/abs/2610.11392v2)). The guide warns that thresholds tuned for one model do not carry over to another ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).
- Your stack does not fit. The package is Python only, "can change or be removed in any release", and ships no network client, so you write the model call. `DecisionFormat` and `ProseSurfaceUpgrader` accept only v1.0 catalogs, while the router also accepts v0.9 and v0.9.1 ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)).

Keeping the choice with the main LLM has a case. Express streams the screen as the LLM writes it ([Google](https://developers.googleblog.com/using-decision-models-with-a2ui/)). It needs no registered templates and no decision thresholds.

## Example

The guide runs `DecisionFormat` on a mock model with scripted answers, so it shows wiring and not model quality ([guide](https://github.com/a2ui-project/a2ui/blob/e5b34f59902b75d491eb3a9221aefa97351d8ab4/docs/site/src/content/docs/guides/decision-models.mdx)). The LLM writes content and no components:

```json
{
  "surfaceId": "order",
  "intent": "Show the status of one order and let the user track it.",
  "title": "Order A-1042",
  "payload": {"order": {"id": "A-1042", "status": "Delayed", "eta": "Dec 14"}},
  "actions": {"track": "Track package"}
}
```

This excerpt scripts a confident answer for the `detail` template:

```python
model = MockDecisionModel(
    scripted_answers={
        "route:tier": ("template", 0.9),
        "route:template": ("detail", 0.9),
        "fit:preset_sufficient": 0.9,
    }
)
fmt = DecisionFormat(
    [BasicCatalog("v1.0")],
    model,
    presets=[BASIC_CATALOG_PRESET],
)
```

In the guide's run, the block takes two decision calls and emits `createSurface`, `updateComponents` and `updateDataModel`.

## Key Takeaways

- Label a sample of real turns first. It shows your fallback share and whether the default cutoffs hold.
- Treat a degraded render as an incident signal, not a success.
- For an act, confirm or do-not-act band in place of one cutoff, use the [calibrated decider](calibrated-deciders-in-loop-decisions.md) shape.

## Related

- [A2UI: Framework-Agnostic Generative UI Standard](../../standards/a2ui.md) — the spec and the catalog trust boundary this layer picks inside.
- [The Response Format Ladder for Model-Generated Interfaces](response-format-ladder.md) — the earlier choice of what format the model writes its reply in.
- [Calibrated Deciders for In-Loop Agent Decisions](calibrated-deciders-in-loop-decisions.md) — when a confidence value can carry a threshold, and how to derive one.
- [Decision Unbundling: What Moves Into the Orchestrator](decision-unbundling-orchestrator-load.md) — what your code owns once a decision leaves the LLM.
- [Treating a Gate Model's Option Labels as Trusted Configuration](../anti-patterns/option-labels-as-trusted-config.md) — the risk when a caller controls the option names a decision model reads.
