---
title: "Probe Tools Once and Bank Raw Responses (Lightweight Tool Probing)"
description: "Probe a toolset once in a sandbox and show agents the raw responses. One paper reports +8.0 points at 1.092x tokens on one model, +1.63 on another."
term: "Lightweight Tool Probing"
aliases:
  - sandbox tool probing
  - tool response evidence bank
tags:
  - tool-engineering
  - context-engineering
  - agent-design
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-10
maturity: emerging
---

# Probe Tools Once and Bank Raw Responses (Lightweight Tool Probing)

> A one-time sandbox probe that keeps raw tool responses lifted one model's multi-turn accuracy 8.0 points; the gain depends on what the model already knows.

Canonical web edition: https://agentpatterns.ai/tool-engineering/lightweight-tool-probing/ · CC BY 4.0

The benefit of Lightweight Tool Probing (LTP) depends on what the model already knows about the tools. Every headline result is author-reported on BFCL, ACEBench Agent, AppWorld, and WorkBench ([Mao et al., 2026](https://arxiv.org/abs/2611.36974v1)); the page cites no independent replication.

## When to try it

- A resettable sandbox exists. The method assumes "public tool descriptions and schemas, observable tool responses, and an isolated, resettable sandbox" ([Mao et al., section 4](https://arxiv.org/html/2611.36974v1)).
- You cannot change the tool. If you own it, compare against fixing its output first: Anthropic reports that resolving arbitrary UUIDs to meaningful identifiers "significantly improves Claude's precision in retrieval tasks by reducing hallucinations" ([Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents), [Semantic Tool Output](semantic-tool-output.md)).
- The model is unfamiliar with the tools. The paper states that "the benefit of inference-time LTP depends on what the model already knows about the tools" ([section 5.7](https://arxiv.org/html/2611.36974v1)).

## How it works

1. Probe once. The model proposes exploration goals from the public documentation, "covering prerequisites, state changes, errors, and recovery", and runs a fixed number of probe episodes (80 on BFCL). Each episode starts from a fresh sandbox state, and probing never sees gold solutions or test files ([section 4](https://arxiv.org/html/2611.36974v1)).
2. Bank the raw observations. Each record holds a tool, the call, the raw response, and a short retrieval-index description.
3. Retrieve a few excerpts per step. Records are ranked by lexical overlap with the conversation, one per visible tool, up to three records and 1,800 characters. Error records stay in the bank but are never delivered, "so that no excerpt demonstrates a failed call".
4. Act with live state. Identifiers come from the agent's own calls in the task, not from the bank.

## What the evidence shows

On BFCL multi-turn (800 tasks), DeepSeek-V4-Flash rises from 41.75% to 49.75% at 1.092 times Plain's tokens, preparation included ([section 5.3](https://arxiv.org/html/2611.36974v1)). Other settings, from Table 3:

| Setting | Plain | LTP | Change (points) |
|---|---|---|---|
| BFCL, Qwen3.5-397B | 55.13 | 56.75 | +1.63 |
| BFCL, GLM-5.3 | 54.13 | 58.63 | +4.50 |
| ACEBench Agent (49 tasks) | 24.49 | 30.61 | +6.12 |
| AppWorld Test (585 tasks) | 13.33 | 20.85 | +7.52 |
| WorkBench (210 tasks) | 74.29 | 79.52 | +5.24 |

The last three rows use DeepSeek-V4-Flash. A second batch with a fresh bank and three paired seeds moved mean accuracy from 37.04% to 43.33%, a 6.29-point gain with a 95% task-family bootstrap interval of [4.17, 8.42] ([section 5.4](https://arxiv.org/html/2611.36974v1)).

The accuracy edge over EasyTool and Gecko/GATS is not established. EasyTool and Gecko/GATS, which the authors adapted to BFCL, reach 48.38% against LTP's 49.75%. The differences are not statistically significant (exact McNemar p = .47 and .54), while their token ratios to Plain are 2.02 and 5.21 against LTP's 1.09 ([section 5.6](https://arxiv.org/html/2611.36974v1)). The clear difference is token cost.

Three controls shape the recipe ([section 5.5](https://arxiv.org/html/2611.36974v1)):

- Keep the response. Raw records score 3.58 points above the same calls without responses on DeepSeek-V4-Flash (interval [1.38, 6.00]). Calls alone differ from Plain by -0.62 points ([-2.87, 1.58]).
- Skip terse notes. Short notes written during probing score 7.3 points below raw records on Qwen3-8B. Faithful summaries score about the same as raw records but need a second model pass.
- Cover every domain and cap the excerpts. With 40 probe episodes, spreading them over all eight domains scores 41.00% against 38.00% for four. Cutting delivery to one record or 600 characters costs 3.00 or 5.06 points.

Preparation took 8.18 million tokens for the first bank and 5.14 million for the second, "equivalent to approximately 47–61 Plain task executions" ([appendix D.5](https://arxiv.org/html/2611.36974v1)).

## Why it works

Documentation specifies how to call a tool but rarely shows what it returns. A response shows field names, value formats, identifier shapes, and which call must come first. In the paper's example the documentation lists `open(path)` and `read(handle)` but not what a handle looks like ([introduction](https://arxiv.org/html/2611.36974v1)).

The ablation isolates the response as the active part: calls without responses did no better than Plain. The bank transfers response structure, and state-bound values come from the live task. Renaming every identifier in it changed Qwen3-8B accuracy by -0.50 points ([-2.25, 1.00]) on 200 file-system tasks, which the authors call "consistent with transferring response structure while obtaining state-dependent values from the live task" ([section 5.6](https://arxiv.org/html/2611.36974v1)). Anthropic's tool-author guidance says that response format, such as XML, JSON, or Markdown, "can have an impact on evaluation performance" ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)).

## Example

The paper's Figure 1 uses an illustrative file API. Without a probe, the agent calls `read` on a file name, fails, and repeats the mistake in every new task. With a probe, the bank holds the observation that `read` consumes the handle returned by `open`, and the agent succeeds on the first attempt after obtaining its own fresh handle. The authors label the call sequence "explanatory, not measured" ([Figure 1](https://arxiv.org/html/2611.36974v1)).

## When this backfires

- No safe sandbox. Tools that charge money, message people, or write to production cannot be probed freely. The paper assumes a resettable sandbox; the production-tool case is an inference, not a tested result.
- The tool changes. The bank is frozen. The paper says "changes to tool behavior require updating the affected domain's bank", and calls re-probing "a maintenance procedure rather than a measured behavior-change result" ([sections 5.6 and D.5](https://arxiv.org/html/2611.36974v1)).
- The model already knows the tools. The paper states that "the benefit of inference-time LTP depends on what the model already knows about the tools". After fine-tuning on LTP trajectories, adding each student's own bank lowered accuracy by 3.00-5.00 points for three of four students ([sections 5.3 and 5.7](https://arxiv.org/html/2611.36974v1)).
- Some tasks break. On DeepSeek-V4-Flash, LTP rescued 121 of 797 tasks with valid diagnostics and broke 58 ([section 5.3](https://arxiv.org/html/2611.36974v1)).
- The sandbox lacks real inputs. For tools that need run-time values such as valid user IDs, purely LLM-generated test cases can lead to "empty responses, trivial outputs, or 'no results found' errors" ([Bandlamudi et al., v3](https://arxiv.org/abs/2504.15546v3)). LTP delivers only records whose response is a "nonempty, non-error JSON object or array", so empty responses and error records are never delivered.
- Sensitive payloads. Banked raw responses enter the context. The paper does not test whether they carry data you do not want replayed.
- Coding agents. The four benchmarks are BFCL, ACEBench Agent, AppWorld, and WorkBench ([section 5.1](https://arxiv.org/html/2611.36974v1)). Transfer to coding agents is inference.

## Test it on your tasks

Run your tasks with and without the bank at the same token budget. Count the tasks the bank rescues and the tasks it breaks, as the paper does, instead of reading only the net change.

## Key Takeaways

- Probe only where state resets, and store the observed response, not a note about it.
- Deliver a few ranked excerpts per step; one record or 600 characters measurably loses accuracy.
- Against EasyTool and Gecko/GATS, the paper shows a token-cost advantage and no significant accuracy advantage.
- Compare against fixing the tool's output first when you own the tool.

## Related

- [Semantic Tool Output](semantic-tool-output.md) — fixing what the tool returns at the source
- [Write Tool Descriptions Like Onboarding Docs](tool-descriptions-as-onboarding.md) — improving what the agent reads before the call
- [Pooled Tool Usage Can Hide Tools Without Past Examples](pooled-tool-usage-retrieval.md) — another way to attach usage evidence to tools, with its own failure case
- [Error Preservation in Context](../context-engineering/error-preservation-in-context.md) — keeps failures from the live task, where LTP filters errors from its bank
- [Tool Necessity Probing](tool-necessity-probing.md) — hidden-state probing to decide whether to call a tool, unrelated beyond the word probing
