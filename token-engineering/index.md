---
title: "Token Engineering: Fewer, Cheaper Tokens Without Losing Quality"
description: "The cross-cutting discipline of getting the same result for fewer, cheaper tokens — the right model, the right token, the right cache, at the right time — without degrading output."
tags:
  - token-engineering
  - index
last_reviewed: 2026-06-29
---

# Token Engineering

> Token engineering gets the same result for fewer, cheaper tokens — routing to the right model and trimming each call, without degrading output.

Canonical web edition: https://agentpatterns.ai/token-engineering/ · CC BY 4.0

Cost is now a first-order constraint on agentic coding, but the techniques that control it are scattered — model routing, effort budgets, prompt compression, caching discipline, token-efficient output, small-model offload, batch scheduling. Token engineering is the name for that cluster: the deliberate practice of spending fewer *expensive* tokens at the *wrong time*, while holding output quality fixed.

It cuts across the site. The canonical treatment of each technique still lives in its home discipline — [context engineering](../context-engineering/index.md), [agent design](../patterns/agent-design/index.md), [tool engineering](../tool-engineering/index.md), [observability](../observability/index.md). This section owns the pages whose primary subject *is* token cost, and crosswalks the rest under one frame so you can navigate "how do I cut token spend without losing quality?" as a single topic.

## What token engineering is — and isn't

- It is the optimization goal: same task outcome, fewer/cheaper tokens. Every technique below carries an implicit "without degrading the end result" clause.
- It is not [context engineering](../context-engineering/context-engineering.md). Context engineering decides *what information enters the window* for quality and reliability; token engineering is the cost-and-efficiency lens *over* those decisions. They overlap (lean context is cheaper) but answer different questions.
- It is not generic cost-performance. The `cost-performance` tag spans latency, throughput, and infra; token engineering is specifically about the *token* as the unit of spend.
- The quality constraint is the whole point. Cutting tokens can backfire — see [Token Preservation Backfire](../patterns/anti-patterns/token-preservation-backfire.md), the guardrail every technique here must respect.

## The crosswalk

The frame is four "rights" — the right model, the right token, the right cache, at the right time — plus three supporting levers (effort scaling, small-model offload, measurement).

### Right model — routing

Send each task to the cheapest model and tier that still passes, escalating only on failure.

- [Routing Decision Framework](routing-decision-framework.md) — the selection map over the routing pages below: pick by dominant signal (complexity, blast radius, latency, cost)
- [Cost-Aware Agent Design: Route by Complexity, Not Habit](cost-aware-agent-design.md) — the cornerstone: match model capability to task complexity, escalate on validation failure
- [Gateway Model Routing](../patterns/agent-design/gateway-model-routing.md) — one gateway knob drives both the inference target and the model picker
- [Auto Model Selection](../patterns/agent-design/auto-model-selection.md) — hand per-task model choice to the harness
- [Cross-Vendor Competitive Routing](../patterns/agent-design/cross-vendor-competitive-routing.md) — race competing vendors, gate on the winner
- [Model-Neutral Agent Architecture](../patterns/agent-design/model-neutral-agent-architecture.md) — keep the agent portable so routing stays a config decision
- [Multi-Shape BYOK Provider](../patterns/agent-design/multi-shape-byok-provider.md) — bring-your-own-key routing across provider shapes
- [Parsimonious Agent Routing](../patterns/multi-agent/parsimonious-agent-routing.md) — one delegation plan that jointly optimizes decompose, worker, and budget
- [Self-Healing Tool Routing](../tool-engineering/self-healing-tool-routing.md) — route around failing tools before they burn retries

### Right token — lean context and output

Shrink what each call has to carry, on both the input and output sides.

- [Request Shaping to Cut Wasted Agent Turns](request-shaping-wasted-turns.md) — phrasing that replaces agent-side retrieval with prompt-side facts, and the point where added specification stops paying
- [Token-Efficient Tool Design](token-efficient-tool-design.md) — each tool call injects the minimum tokens for the next decision
- [Token-Efficient Code Generation](token-efficient-code-generation.md) — idiomatic structure beats "be concise" prompting
- [Line-Anchored Feedback](line-anchored-feedback.md) — deliver change requests as line-anchored inline comments to cut edit tokens on large files
- [Tokenizer Swap Tax](tokenizer-swap-tax.md) — budgeting for migrations that change token counts under flat per-token pricing
- [Language Choice as an Agent Token-Cost Lever](language-choice-token-cost.md) — agents spend up to 1.69x more tokens in OCaml than Python, and the gap is compile loops rather than harder thinking
- [Prompt Compression](../context-engineering/prompt-compression.md) — maximize signal per token in instructions
- [Semantic Density Optimization](../context-engineering/semantic-density-optimization.md) — raise task-relevant tokens per byte in the codebase
- [Context Budget Allocation](../context-engineering/context-budget-allocation.md) — treat context as a finite budget across sources

### Right cache — caching discipline

Structure prompts so the cacheable prefix stays stable and hits.

- [Prompt Caching: Architectural Discipline for Agents](../context-engineering/prompt-caching-architectural-discipline.md) — design for cache hits and cross-provider cache economics
- [Static Content First to Maximize Cache Hits](../context-engineering/static-content-first-caching.md) — order stable content first so the prefix caches
- [Exclude Dynamic System Prompt Sections](../context-engineering/exclude-dynamic-system-prompt-sections.md) — move per-machine context out so fleets share one cache entry
- [KV Cache Invalidation in Local Inference](../context-engineering/kv-cache-invalidation-local-inference.md) — attribution headers that silently break the KV cache

### Right time — temporal routing

Route non-urgent work into cheaper capacity windows. Batch APIs are the concrete cost primitive: Anthropic's Message Batches and OpenAI's Batch API both run jobs asynchronously at a 50% discount, completing within 24 hours, typically under an hour for Anthropic ([Anthropic — Message Batches](https://platform.claude.com/docs/en/build-with-claude/batch-processing); [OpenAI, Batch API](https://developers.openai.com/api/docs/guides/batch)). Work that can wait, such as overnight evals, doc refreshes, bulk refactors, and research passes, belongs in those windows.

- [Temporal Token Routing: Batch and Flex Tiers for Non-Urgent Work](temporal-token-routing.md) — the right-time decision: which workload class belongs in batch, flex, or the synchronous tier
- [Idle-Time Speculative Planning](../patterns/agent-design/idle-time-speculative-planning.md) — use idle compute to pre-plan likely next steps
- [Background TODO Agent](../patterns/agent-design/background-todo-agent.md) — defer non-urgent work to a background agent
- [Programmatic Cloud Agent Dispatch](../workflows/programmatic-cloud-agent-dispatch.md) — schedule deferred agent runs into cheaper capacity

This axis is the freshest and least covered today — see the spin-off issues for deeper pages on eval-gated scheduling.

### Effort and budget scaling

Spend reasoning compute in proportion to task difficulty, not uniformly.

- [Splitting an Agent Token Budget at the Scaling Inflection Point](inflection-point-session-budget-split.md) — find the per-session budget where marginal gains drop below repeated sampling, then run that many sessions in parallel
- [Reasoning Budget Allocation](../patterns/agent-design/reasoning-budget-allocation.md) — the reasoning sandwich: heavy planning and verification, light execution
- [Heuristic-Based Effort Scaling](../patterns/agent-design/heuristic-effort-scaling.md) — encode effort rules in the system prompt
- [Per-Call Budget Hints on Tool Invocations](../patterns/agent-design/per-call-budget-hints-tool-calls.md) — raise the cap on one dense, infrequent call
- [Per-Tool Extended Reasoning Opt-In](../patterns/agent-design/per-tool-extended-reasoning-opt-in.md) — tool-call-scoped reasoning budgets

### Small-model offload

Push verbose intermediate work to a cheaper model and return a compact result.

- [Specialized Small Language Models as Agent Sub-Tools](../patterns/agent-design/specialized-slm-as-agent-tool.md) — an SLM absorbs raw bytes; the orchestrator never sees them
- [Compositional Skill Routing](../context-engineering/compositional-skill-routing.md) — route across a large skill library without loading it all

### Measurement and visibility

You cannot reduce what you do not measure — instrument spend before cutting it.

- [The Four Terms That Decide What an Agent Task Costs](four-term-agent-cost-model.md) — turns, cache-read share and model price multiply on the input side while output tokens add, so you can read a finished session's bill back to its cause
- [Harness-Controlled Token Economics (The Harness Effect)](harness-token-economics.md) — swapping only the orchestration layer cut cost per task 41% at parity quality; the harness sets both token volume and effective price
- [Pricier-Per-Token Models That Cost Less Per Task](pricier-per-token-cheaper-per-task.md) — comparing two models under one harness: a 2x per-token premium inverted into a lower bill once the lead could delegate
- [Token-Cost Profiling and Reduction for Always-On Agentic Workflows](token-cost-profiling-always-on-workflows.md) — the instrument-attribute-fix-verify loop
- [Per-Environment Cost Policy from Agent Traces](per-environment-cost-policy.md) — a fixed cost strategy raised cost in 12 of 30 repository-setting cells; a policy learned from each repository's traces cut it in all 30
- [Cost-Quality Pareto Measurement for Agent Configurations](cost-quality-pareto-measurement.md) — plot each configuration on the (cost, quality) frontier so quality-trading downgrades are visible
- [Pricing a Context Change Across the Cache-Read Range](cache-price-range-context-evaluation.md) — rolling observation masking raised cost 116% at a tenth-price cache and cut it 19% with no discount, on one model and scaffold, so price a context change at both ends
- [Agent Spend Is Set by Velocity, Not by Agent Payoff](spend-payoff-decoupling.md) — a search over 432 scenarios puts the agent bill on velocity and price and the payoff on capability, so the bill cannot report the payoff
- [GitHub's Copilot Cost Levers at Constant Task Quality](copilot-cost-levers-fixed-quality.md) — a primary operator account: four harness levers that cut per-task token cost by low single digits each (5.5% at most) with task quality held flat, and which ones a team can copy
- [Measure Agent Cost Levers on Whole Sessions](whole-session-cost-lever-measurement.md) — one agent's 40-61% single-turn savings fell to within noise in sessions, so test a lever on three or more whole sessions per arm for a strong model in a long cached session
- [Checks Before Calling One Agent Setup Cheaper than Another](agent-cost-comparison-checks.md) — cache regime, meter, run order and noise floor checks for a cost comparison between two setups
- [Probe-Run Calibration for Predicting Agent Token Spend](probe-run-cost-calibration.md) — one $0.11 run cuts median cost-prediction error on an unseen task from 161% to 36%
- [Observed-Pass Token Accounting for Post-Success Agent Spend](observed-pass-token-accounting.md) — measure remaining spend from an agent-observed pass or a retrospective pass, keeping the two starting points separate
- [What an Agent's Own Token Cost Estimate Is Good For](agent-cost-self-prediction.md) — self-predicted spend tops out at 0.39 correlation and runs low for every model tested, so it ranks tasks rather than pricing them
- [Capability Parity Before Cost Parity in Low-Resource Languages](capability-parity-before-cost-parity.md) — COBOL's test pass rate rose from 10.9% to 72.1%; cost is a separate measurement, so read the two columns separately
- [Inference-Option Adoption Rates Are Not Configuration Guidance](inference-option-adoption-rates.md) — 78.9% of documented inference options are set in at most 10% of the repositories using that backend, which ranks visibility rather than consequence
- [Code Cleanliness as an Agent Cost Lever](code-cleanliness-agent-cost-lever.md) — cleaner code cut token use 7-8% with no pass-rate change
- [Measuring Refactoring Payback in Tokens](refactoring-payback-in-tokens.md) — replay one frozen change prompt after every refactoring step, because agents never learn between runs
- [The Token Price Index Fallacy in Agent Cost Planning](../fallacies/token-price-index-fallacy.md) — published price-per-token indices move on routing mix as much as on price; your realized rate is an output of your own routing
- [Per-Plugin Token-Cost Attribution](../observability/plugin-token-cost-attribution.md) — attribute spend down to the plugin
- [BYOK Model Token Visibility](../observability/byok-model-token-visibility.md) — in-IDE token and context telemetry for BYOK routes

## Related

- [Concept Map](../concepts.md) — all site content grouped by theme
- [Context Engineering](../context-engineering/index.md) — the canonical home for lean-context techniques
- [Agent Design](../patterns/agent-design/index.md) — routing, effort, and offload patterns live here
- [Token Preservation Backfire](../patterns/anti-patterns/token-preservation-backfire.md) — the quality guardrail this section must respect
