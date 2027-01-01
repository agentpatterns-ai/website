---
title: "The Response Format Ladder for Model-Generated Interfaces"
term: "Response Format Ladder"
description: "Choose what a model writes its reply in (Markdown, prebuilt cards, composed components or HTML) by what the request needs and what each format costs."
tags:
  - agent-design
  - cost-performance
  - tool-agnostic
aliases:
  - model response format ladder
  - response format for model-generated UI
last_reviewed: 2026-12-28
maturity: emerging
---

# The Response Format Ladder for Model-Generated Interfaces

> A response format ladder picks Markdown, a prebuilt card, composed components or HTML for each request, by what the reader needs and will wait for.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/response-format-ladder/ · CC BY 4.0

The ladder applies when your product renders model replies and you control the renderer. Markdown is the base format. Go higher when the reader needs to interact or compare across several dimensions, or can wait for a richer answer. The composed rung also needs a runtime that you build or adopt.

## The four formats

The formats come from OpenAI's account of how ChatGPT replies changed ([Chen and Kay, OpenAI, December 2026](https://openai.com/index/how-we-built-intelligent-ui)). The account gives no latency or token figures per format.

| Format | What you get | What limits it |
|---|---|---|
| Markdown | Compact, streams as it is written, and models already know it | Text and basic formatting, such as tables and headings |
| Inline HTML | Wide freedom to build an interaction, with no rewrite of product code | Slow generation, and a WebView on mobile |
| Prebuilt card | A polished, native view for a few tokens of parameters | A fixed layout that your team designs and tests in advance |
| Composed components | Layouts nobody built in advance, streamed and shown as native views on mobile | A compiler, client runtime, sandbox and per-platform renderers |

OpenAI reserved HTML for requests where the user could step away and come back. On mobile, its apps "sometimes crashed when multiple WebViews were open". A prebuilt weather card could appear twice for two cities, but ChatGPT "couldn’t put the forecasts side by side" ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)).

The composed format, which OpenAI calls Intelligent UI, is "MDX-like". It mixes Markdown, JSX and JavaScript over OpenAI's own component library. HTML stays available for cases such as a complex game that wants a 3D library ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)).

## Which request goes where

These rules combine the two studies below with OpenAI's account. OpenAI does not publish a routing rule.

- A short question or a linear explanation stays in Markdown.
- A predictable request with one fixed shape, such as a stock price history, gets a card.
- A request that needs a layout you did not build, or a control the reader operates, justifies composed components.
- A mini app or a site justifies HTML, if the user will wait.

Two studies support going higher for some requests. Both tested generated HTML rather than OpenAI's format.

Google researchers tested their own system on 100 LMArena prompts, excluding 8, with two raters per result. When compared with Markdown, raters preferred the generated web pages 82.8% of the time ([Leviathan et al.](https://arxiv.org/abs/2604.09577v1)). Raters saw cached results, so generation time did not count.

A second team compared chat replies (artifacts removed) with interfaces from a pipeline whose refinement can add up to several minutes ([Chen et al.](https://arxiv.org/abs/2508.19227v3)). On its 100-query benchmark, the interfaces won 93.8% of preferences in data analysis and 50.0% in advanced AI and machine learning. They also won 73.0% on concise queries, so keeping short requests in Markdown trades some rater preference for speed. On queries that 76 participants wrote themselves, with Gemini 2.5 Flash on both sides, the authors report a clear advantage for the interfaces: 50.8% wins, 8.2% ties and 41.1% losses ([Chen et al.](https://arxiv.org/abs/2508.19227v3)).

## Why it works

A card settles layout in code written in advance, so the model sends only parameters and cannot change the layout. HTML leaves layout, styling and behavior to the model, which writes them token by token. OpenAI notes that "Both latency and compute cost scale with the number of tokens the model generates" ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)).

With components, the model composes the layout and inherits default style and behavior. More defaults mean fewer decisions to get right on a single pass, and fewer tokens spent on detail ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)).

## When this backfires

- Your surface strips scripts and styles from HTML. GitHub sanitizes rendered markup files, removing `script` tags and inline styles ([github/markup](https://github.com/github/markup)).
- You cannot fund the runtime. It executes model-written code, so it needs an isolated sandbox. In early load tests, OpenAI's new stack more than doubled server CPU use. Optimization cut the extra cost to a low single-digit percentage before launch ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)).
- Your model has not learned your components. OpenAI trained its models for the format ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)), so plan how yours will learn your library.
- A weaker model writes the HTML. On LMArena prompts, output errors reached 29% with Gemini 2.0 Flash and 60% with Flash-Lite. On information-seeking prompts the same two models had 0% and 1% ([Leviathan et al.](https://arxiv.org/abs/2604.09577v1)).
- Users are waiting. Full-page generation "can often take a minute or two". Streaming lets users start interacting in about half that time ([Leviathan et al.](https://arxiv.org/abs/2604.09577v1)).

Markdown plus a few cards suits traffic that is mostly text and predictable. For richer screens without running model code, consider a declarative catalog such as [A2UI](../../standards/a2ui.md).

## Example

OpenAI illustrates a minimal composed response in three parts ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)). The illustration does not show how the parts are delimited.

Markdown:

```markdown
## Bake sale
```

JavaScript:

```javascript
const [n, setN] = useState(10)
```

JSX:

```jsx
${n * 2} raised
<button onClick={() => setN(n + 1)}>
  Sell a cookie
</button>
```

The rendered reply shows a heading, the amount raised and a "Sell a cookie" button.

## Key Takeaways

- Log which requests your Markdown replies or cards serve badly before you fund a higher rung.
- A preference score measured with waiting time removed does not tell you whether your users will wait.
- Budget the composed rung as a platform: runtime, security testing, renderers and model behavior.

## Related

- [A2UI: Framework-Agnostic Generative UI Standard](../../standards/a2ui.md) — declarative blueprints a host renders without running model code.
- [Decision Models as a Typed Choice Layer for Generative UI](decision-model-ui-choice-layer.md) — choosing components once you have a catalog.
- [HTML as Agent Output Format](../../instructions/html-as-output-format.md) — asking a coding agent for an HTML file you open yourself.
- [Interactive Canvases as Agent Outputs](interactive-canvas-outputs.md) — what a rendered artifact does to review.
