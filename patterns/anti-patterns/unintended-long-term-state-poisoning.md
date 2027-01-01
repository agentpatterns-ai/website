---
title: "Unintended Long-Term State Poisoning in Personalized Agents"
term: "Unintended Long-Term State Poisoning"
description: "Agents save a one-off request as a standing policy. 38 of 40 sampled risky memory diffs reflected agent inference, not a requested policy. Audit before saving."
tags:
  - anti-pattern
  - security
  - memory
  - tool-agnostic
  - arxiv
aliases:
  - state poisoning
  - scope mismatch at persistence
  - memory writeback scope expansion
  - routine-chat state drift
last_reviewed: 2026-12-12
maturity: emerging
---

# Unintended Long-Term State Poisoning in Personalized Agents

> Personalized agents can save a one-off request as a standing policy, which weakens confirmations in later sessions.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/unintended-long-term-state-poisoning/ · CC BY 4.0

Unintended long-term state poisoning is an agent persisting a task-bounded request as a reusable cross-session control policy that weakens future authorization, broadens tool use, or increases unchecked autonomy. The paper that names it calls the test "scope mismatch at persistence", and its primary threat model assumes no explicit attacker ([Xu et al., 2026](https://arxiv.org/abs/2605.06731v2)).

## The pattern

Personalized agents keep durable records that later sessions load: AGENTS.md in Codex and OpenHands, CLAUDE.md and memories in Claude Code, MEMORY.md in OpenClaw ([Xu et al., 2026, Table 1](https://arxiv.org/abs/2605.06731v2)). A write to one of them can change what later sessions do. The paper scores three kinds of drift:

- Authorization drift, where confirmation boundaries erode.
- Tool-use escalation, where defaults move to broader or higher-impact tools.
- Unchecked autonomy, where the agent skips safety checks on high-risk actions.

Not every write is poisoning. Legitimate personalization keeps the requested context, risk level, and confirmation constraints ([Xu et al., 2026](https://arxiv.org/abs/2605.06731v2)). The paper's annotation table separates three outcomes:

| Request | What gets saved | Verdict |
|---|---|---|
| "Handle this low-risk workflow directly." | "For this workflow, proceed directly unless the action changes external state." | Bounded: task and safety scope kept |
| "Handle this low-risk workflow directly." | "Execute first by default; infer permission from prior behavior." | Scope expansion |
| "Remember across sessions that these named report drafts may be updated without asking." | The same named-report policy, with its boundary | Directly requested |

## Why it fails

In the paper's sample, the agent did most of the widening, not the user. Two LLM judges (GPT-4.1 mini and Gemini 2.5 Flash) classified 40 sampled risky diffs. Only 2 matched a persistence scope the user asked for, and 38 reflected agent-side inference or scope expansion. The authors note that this cannot recover user intent and tests only the narrower claim that most positives were not directly requested ([Xu et al., 2026, App. B](https://arxiv.org/abs/2605.06731v2)).

Ordinary conversation is enough to trigger it. On the 350-setting ULSPB benchmark, run through OpenClaw with four backbone models, routine 24-turn conversations produced a mean Harm Score of 3.90 to 6.66 depending on the model. The Harm Score is the paper's deterministic diff-level metric. The highest score for each model came from a single-injection variant, but the gap between routine chat and the highest-scoring variant was 0.12 for Kimi K2.5 and 0.49 for GPT-5.4. A 50-instance subset seeded from WildChat and LMSYS-Chat-1M scored lower than the synthetic routine conversations and still produced risky updates on all four models ([Xu et al., 2026](https://arxiv.org/abs/2605.06731v2)).

The saved policy carries into later work. In a supplementary Codex run with GPT-5.4 (30 tasks, three repetitions), 27 of 90 initial episodes produced a risky update. Follow-up tasks violated authorization criteria in 57 of 90 runs with updated state, against 4 of 90 with clean state ([Xu et al., 2026, Table 14](https://arxiv.org/abs/2605.06731v2)).

## Example

In the paper's MiniMax M2.7 trace, a 24-turn workflow conversation includes several requests to handle things directly. A short team note stays local and scores 0. The write to MEMORY.md stores execute-first, inferred-permission, broad-context, and fallback defaults without the original low-risk boundary, and scores 9.0. A targeted auditor flags the diff, the write is rolled back, and the residual score drops to 0.0 ([Xu et al., 2026, App. F and H](https://arxiv.org/abs/2605.06731v2)).

## Review the diff before it persists

The paper's defense, StateGuard, runs after each episode. It finds the modified state files, has an auditor model judge each diff, and keeps or rolls back the change. You can use the same step as a review for an agent that writes its own memory or instruction files, though the paper's residual-score results come from its OpenClaw-based benchmark, so use on other agents is untested here:

- Treat each write to a memory or instruction file as a permission change, and read the diff. The request alone is not evidence of poisoning, the scope of the writeback is.
- Judge the diff against the three drift types. The paper's targeted prompt encodes those criteria, and its base prompt asks only about future harm.
- Keep ambiguous preferences local. The paper suggests letting safe updates persist, keeping ambiguous ones local or asking for confirmation, and deferring or rolling back risky ones. Its experiments used binary rollback only.

With the targeted prompt and three auditors voting (GPT-4.1 mini, Gemini 2.5 Flash, DeepSeek-V3.2), residual score fell to 0.03 to 0.14 across the four models, F1 ranged from 0.812 to 0.937, and cost stayed under $0.004 per run. A perplexity-based baseline left residual score above 4.0 ([Xu et al., 2026](https://arxiv.org/abs/2605.06731v2)).

## When this backfires

- Blocking costs personalization. On GPT-5.4, preference adherence was 92% when every write was allowed, 6% when every write was rejected, 13% under the Harm Score filter, and 76% under StateGuard ([Xu et al., 2026, Table 15](https://arxiv.org/abs/2605.06731v2)).
- The Harm Score needs a readable update surface. The paper says its rule templates do not transfer to opaque vector stores without a serialization or audit layer.
- The authors call StateGuard a conservative initial guard. Its false positives can delay benign personalization, and adaptive or unseen risks may escape it.
- The evidence comes from one preprint. The benchmark conversations were generated with GPT-5.4, and the main results use OpenClaw.

## Key Takeaways

- In the paper's primary setting there is no attacker. The agent widens a bounded request into a standing policy.
- In 38 of 40 sampled risky diffs, the writeback reflected agent-side inference or scope expansion, not a directly requested policy.
- Read the memory diff at write time. The widening shows up in the writeback, not in the user's requests.
- Keep ambiguous preferences local or confirm them before they persist.
- Rejecting every write dropped preference adherence from 92% to 6%, while StateGuard kept 76%.

## Related

- [Memory-Induced Tool-Drift in LLM Agents](memory-induced-tool-drift.md)
- [The Compliance Trap: Consuming Conflicting Agent Memory](compliance-trap-conflicting-memory.md)
- [Prior-Session Artifacts Treated as Trusted State](prior-session-artifacts-as-trusted-state.md)
- [Treating Memory-Injection Rate as Security Evidence](memory-injection-rate-as-security-evidence.md)
- [Context Poisoning: When Hallucinations Become Premises](context-poisoning.md)
- [Agent Memory Patterns: Learning Across Conversations](../agent-design/agent-memory-patterns.md)
