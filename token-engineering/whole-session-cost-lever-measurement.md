---
title: "Measure Agent Cost Levers on Whole Sessions"
description: "One agent's 40-61% single-turn savings fell to within noise in whole sessions, and levers that cut tokens per call raised session cost. When a per-call test is enough, and the protocol."
tags:
  - token-engineering
  - cost-performance
  - arxiv
  - tool-agnostic
aliases:
  - whole-session cost measurement
  - single-call versus session cost
  - per-call savings that do not survive a session
last_reviewed: 2026-12-10
maturity: emerging
---

# Measure Agent Cost Levers on Whole Sessions

> In long cached sessions with a strong model, a lever that saves tokens per call can raise session cost, so measure whole sessions.

Canonical web edition: https://agentpatterns.ai/token-engineering/whole-session-cost-lever-measurement/ · CC BY 4.0

The rule has conditions. It holds for a strong model, in a long session, on a provider that caches the conversation prefix. The paper's authors suggest that per-call decisions save the most where the main model is weak or the task is short ([Torun and Yılmaz, arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).

## Where the evidence comes from

One experience report supplies the numbers on this page. Its authors, affiliated with XON, develop puq code, the coding agent under test. The paper's disclosure says "We built the agent, the benchmark and the analysis", and its conclusion says "All numbers here are in-sample" ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).

The benchmark holds 504 test-graded multi-turn sessions, mostly two or three per side in each cell, priced from one list-price table rather than invoices ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). Independent papers, cited below, support the mechanism but not the numbers.

## What fell apart between one call and one session

The puq optimizer is a built-in extension that holds most of the agent's tool, search and output decisions. It cut the cost of eleven single-turn tasks by 40%, 61% and 47% in three measurements on Haiku 4.5, with the same accuracy ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). In sessions on Sonnet 5.5 and Opus 5.5, the authors switched it off. That "left a short Sonnet session, a short Opus session and the first ten turns of a long Sonnet session within noise" ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). With one session per cell, the paper says "this does not resolve its effect" ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). The session result is unresolved, not zero.

Four more changes did not hold up in sessions ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)):

| Lever | Per-call or single-turn result | Whole-session result |
|---|---|---|
| Prefetch the three likeliest files whole | No call reduction | Cost up 32% on short (four-turn) Sonnet sessions, 9% on short Opus, 5% on long (twelve-turn) Sonnet; flat on long Opus |
| Prefetch only the located lines | Single-turn find tasks cut 38-44% | Within noise on the shipped build (+1% in the eight-turn scenario, -4% in the long one) |
| Reshape grep results | Grep output fell from 61.5k to 44.4k characters across 23 greps | Long Sonnet sessions made 57-60 calls instead of 47-52 and cost 17% more |
| Re-pick effort every turn through the top-level request value (Sonnet 5.5) | Not reported | Each change rewrote 50-109k tokens of history |

The paper's summary: "a change that saves tokens per call can add calls or writes, and in a long session those cost more." ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1))

## Why it works

Each call re-sends the conversation, so a session's bill follows the number of calls and what each call adds to the carried context. The paper fits the growth of each prompt over 777 call pairs (R2 = 0.998) ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). In the fit, the previous call's output re-enters the prompt almost whole, and tool output adds 0.39-0.49 tokens per character ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). The paper concludes that in a long session call count and output per call set the bill, more than the system prompt. It calls the fit "an accounting model rather than a law" ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).

Two consequences follow. A lever that adds calls pays the carried context again on each added call. A lever that edits history changes the cached prefix, and the next call writes it again at the cache-write price. An independent study ([Yu et al., arXiv:2610.34763v2](https://arxiv.org/abs/2610.34763v2)) on a local prefix-caching runtime states the second effect directly: "A shorter prompt can therefore cost more if it rewrites cached history." Its policy that kept only the last five observations cut prompt volume 33.3% ([Yu et al., arXiv:2610.34763v2](https://arxiv.org/abs/2610.34763v2)). That policy lost 135.9k reusable tokens per task and raised uncached prefill by 608.5% ([Yu et al., arXiv:2610.34763v2](https://arxiv.org/abs/2610.34763v2)). That study measured prefill work on a DGX Spark, not API dollars.

## The lever that survived: effort

Dropping effort from high to medium cut every cell by 17-40% for puq code and Claude Code alike, with every test still passing ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). The cells held three sessions each, and puq code's two effort levels ran on two pre-release builds with the same settings ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).

How you change effort matters as much as the level. Anthropic documents that changing `output_config.effort` can invalidate message blocks, and on some models the tool and system caches too ([Anthropic, prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). On models with per-message effort, the same page says a change carried in a `role: "system"` message leaves the cached prefix intact. The paper measured the cost of getting this wrong. Resolving effort once per session instead of every turn cut cache writes per eight-turn Opus 5 session from 232k to 44k tokens ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). In dollars, the cache writes fell from $1.45 to $0.28 ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). Its rule for Sonnet 5.5, where effort goes in as a top-level value, is to raise effort and never lower it ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).

Effort has limits as a lever: disabling reasoning does not reliably cut cost, because agents compensate with longer trajectories ([Sun et al., arXiv:2610.34491v1](https://arxiv.org/abs/2610.34491v1)).

## A protocol that follows the paper

1. Fix the model, effort, task prompts and tests on both sides, and run both arms in the same build window.
2. Run at least three sessions per arm. The paper uses three because single sessions of one cell varied by up to 40% around the mean ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
3. Grade each session by automated tests, so cost compares at equal outcomes.
4. Call a difference resolved only when its 95% interval excludes zero. The paper uses Welch intervals on the ratio of geometric means ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
5. Expect to resolve only large gaps. In the paper's clean-profile comparison cells the median session-cost coefficient of variation is 9% ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). With three sessions per side, a difference must exceed roughly 15-25% before its interval excludes zero ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
6. Read the cache. On the first call of each turn, compare cache read with the previous turn's final prompt. A shortfall means a rewrite, unless the context was compacted. The paper flagged shortfalls above 5k tokens and 10% of the previous prompt ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).

## When this backfires

- Short tasks or a weak main model. The paper's own limit: "Our results suggest that per-call decisions save the most where the main model is weak or the task is short." ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)) The paper measured those per-call gains on single-turn tasks ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). The short sessions in the table above are four turns long, and prefetching whole files raised their cost ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
- Low volume. Three sessions per arm, at $6.70 for a twelve-turn Opus 5.5 session in the paper's baseline state ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)), can cost more than a lever saves. In the paper's clean-profile cells, three sessions per side resolved only gaps above roughly 15-25% ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
- Other providers. The effort-cache finding follows Anthropic's documented rules and, in the authors' words, "need not carry over to other providers" ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). The step 6 cache check is defined for Anthropic's explicit cache breakpoints ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)). The paper says the check does not apply to providers whose caching is automatic ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
- Preloading is not always bad. Preloading ten retrieved blocks passed a five-point non-inferiority quality gate on 450 localization cases ([Yu et al., arXiv:2610.34763v2](https://arxiv.org/abs/2610.34763v2)). In a separate 900-cell study it cut model calls by 35.7% against on-demand search ([Yu et al., arXiv:2610.34763v2](https://arxiv.org/abs/2610.34763v2)). The puq result concerns whole files, a cached API and one harness.

## Key Takeaways

- Single-turn gains did not transfer to sessions in the paper: the puq optimizer's 40-61% in single-turn tasks fell to within noise in multi-turn sessions ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
- A lever's cost effect is the sum of its calls and its cache rewrites, so check both counts before trusting a token number.
- Change effort once, or carry it in a per-message form that keeps the cached prefix, instead of editing the top-level value each turn.
- Budget for noise: in the paper's clean-profile cells, three sessions per side resolved only differences above roughly 15-25% ([arXiv:2612.11850v1](https://arxiv.org/abs/2612.11850v1)).
- The numbers here come from the authors' own agent and benchmark, in-sample. The mechanism has independent support.

## Related

- [Token Reduction Mistaken for Cost Reduction](../patterns/anti-patterns/token-reduction-not-cost-reduction.md) — billed-cost evidence that tokens removed and dollars saved diverge on a cached agent
- [Checks Before Calling One Agent Setup Cheaper than Another](agent-cost-comparison-checks.md) — what to verify before a cost gap between two setups counts
- [Validating Token-Optimized Formats Inside Agentic Loops](../context-engineering/validate-token-optimized-formats-in-agentic-loops.md) — the same single-turn-to-loop shrinkage for tool-schema formats
- [The Four Terms That Decide What an Agent Task Costs](four-term-agent-cost-model.md) — turns, cache-read share and price, the terms this page's levers move
- [Pricing a Context Change Across the Cache-Read Range](cache-price-range-context-evaluation.md) — price a context change at both ends of the cache discount
- [Audit the Noise Floor Before Trusting a Benchmark Gap](../verification/benchmark-noise-floor-audit.md) — why a small gap needs repeated runs to mean anything
