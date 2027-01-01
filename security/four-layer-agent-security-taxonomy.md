---
title: "Four-Layer Taxonomy of Agent Security Risks"
description: "Organize autonomous agent threats into context/instruction, tool/action, state/persistence, and ecosystem/automation layers — a navigation aid that surfaces coverage gaps when threats propagate across boundaries."
term: "Four-Layer Agent Security Taxonomy"
tags:
  - security
  - agent-design
  - tool-agnostic
aliases:
  - layered agent security
  - agent security layers
  - four-layer threat model
last_reviewed: 2026-06-03
maturity: emerging
---

# Four-Layer Taxonomy of Agent Security Risks

> Group agent threats into four layers — context/instruction, tool/action, state/persistence, ecosystem/automation — to map controls against attack surfaces and expose coverage gaps where threats chain across them.

Canonical web edition: https://agentpatterns.ai/security/four-layer-agent-security-taxonomy/ · CC BY 4.0

## The four layers

[Xu and Chen (2026)](https://arxiv.org/abs/2604.27464) survey autonomous agent security risks and organize them into four execution-relevant layers. The taxonomy is a navigation tool. It does not prescribe defenses; it tells you which defenses sit at which boundary.

| Layer | Surface | Representative threats | Site coverage |
|-------|---------|------------------------|---------------|
| L1 Context / Instruction | System prompt, user input, fetched content | Direct and indirect [prompt injection](prompt-injection-threat-model.md), [goal reframing](goal-reframing-exploitation-trigger.md), hidden-instruction smuggling | [CaMeL](camel-control-data-flow-injection.md), [action-selector](action-selector-pattern.md), [indirect injection discovery](indirect-injection-discovery.md) |
| L2 Tool / Action | Tool catalog, argument generation, return processing, MCP servers | [Tool-invocation attacks](tool-invocation-attack-surface.md), [skill supply-chain poisoning](skill-supply-chain-poisoning.md), unauthorized egress | [Behavioral firewall](behavioral-firewall-tool-call-trajectories.md), [MCP control plane](mcp-runtime-control-plane.md), [tool signing](tool-signing-verification.md) |
| L3 State / Persistence | Memory store, scratchpads, workspace files, retrieved history | Memory poisoning, persistent context contamination, secrets in transcripts | [Protect sensitive files](protecting-sensitive-files.md), [PII tokenization](pii-tokenization-in-agent-context.md), [secrets management](secrets-management-for-agents.md) |
| L4 Ecosystem / Automation | Schedulers, hooks, multi-agent links, third-party registries, deployment pipelines | Cross-agent privilege escalation, supply-chain compromise, drift in unattended automation | [Cryptographic audit trail](cryptographic-governance-audit-trail.md), [enterprise hardening](enterprise-agent-hardening.md), [security drift](security-drift-iterative-refinement.md) |

## Cross-layer propagation

The survey's core observation is that threats chain across layers. A successful injection at L1 produces an unauthorized tool call at L2. The tool writes attacker-controlled data into agent memory at L3. The next scheduled run at L4 propagates the contamination to downstream agents.

```mermaid
graph LR
    L1[L1: Context / Instruction] --> L2[L2: Tool / Action]
    L2 --> L3[L3: State / Persistence]
    L3 --> L4[L4: Ecosystem / Automation]
    L4 -. re-enters as input .-> L1

    style L1 fill:#e8f4fd,stroke:#1a73e8
    style L2 fill:#fef3e0,stroke:#e8a100
    style L3 fill:#fce8e6,stroke:#d93025
    style L4 fill:#e6f4ea,stroke:#1e8e3e
```

Per-layer monitoring misses chains because each checkpoint sees only a fragment of the signal — the pattern that motivates [Lin et al.'s (2026)](https://arxiv.org/abs/2604.13630) lifecycle-integrated architecture, which maps a coordinated defense layer onto each phase of the agent execution loop.

## Using the taxonomy

The four-layer model is most useful for two specific tasks:

1. Coverage mapping. List your existing controls and place each in a layer. Layers with no controls are gaps — a coding agent with five L1 prompt-injection defenses, one L2 sandbox, no L3 memory hygiene, and no L4 supply-chain verification has a recognizable shape on the grid.
2. Attack-chain decomposition. Given an incident, walk the chain across layers. Most published agent attacks ([poisoned dependency](https://developer.nvidia.com/blog/from-assistant-to-adversary-exploiting-agentic-ai-developer-tools/), [cross-agent privilege escalation](https://embracethered.com/blog/posts/2025/cross-agent-privilege-escalation-agents-that-free-each-other/), [MCP tool poisoning](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)) involve at least three layers — analyzing the chain reveals which boundary, if hardened, breaks it earliest.

The taxonomy does not say which defense to apply — for that, mechanism-based models do better work. The [lethal trifecta](lethal-trifecta-threat-model.md) names which capability combination produces exploitability. [Defense-in-depth](defense-in-depth-agent-safety.md) prescribes independent mechanisms. The four-layer taxonomy complements both: trifecta tells you what to remove, defense-in-depth tells you how to layer, and the four-layer model tells you where the layers sit in the execution path.

## Competing layerings

There is no single canonical layering for agent security. Two independent 2026 surveys propose different schemas:

- Xu and Chen (2026) — execution-surface layers (context, tool, state, ecosystem) used on this page.
- [Lin et al. (2026)](https://arxiv.org/abs/2604.13630) — lifecycle-phase layers (input processing, decision making, action execution, state update) with cross-layer feedback channels.

The first three Lin layers map roughly onto Xu/Chen L1-L3, but Lin's "state update" is internal to a single agent run while Xu/Chen's L4 covers cross-run and cross-agent ecosystem effects. Use whichever schema fits the question — Xu/Chen is better for coverage mapping, Lin et al. is better for runtime defense composition.

## When this backfires

The taxonomy is a map, not a defense. Three failure modes:

1. False sufficiency. "We have L1 controls" implies L2-L4 are protected; in fact, attackers chain across boundaries. A page-level slot does not reduce risk on its own.
2. Single-layer agents. A one-shot agent with no persistent state and no scheduler has L3 and L4 reduced to near-zero. Applying the four-layer grid to such systems generates empty cells without insight; [trifecta analysis](lethal-trifecta-threat-model.md) is more direct.
3. Niche framework dependence. The Xu and Chen survey uses [OpenClaw](https://arxiv.org/abs/2604.27464) as its case study. OpenClaw is not widely deployed, and most readers run Claude Code, Copilot, Cursor, or ADK agents. Treat the case study as illustrative: the layer definitions transfer, the OpenClaw-specific component names do not.

## Key Takeaways

- Four execution-surface layers — context/instruction, tool/action, state/persistence, ecosystem/automation — give a navigation grid for placing existing controls and threats.
- Threats chain across layers; per-layer monitoring misses cross-boundary propagation.
- Use the taxonomy for coverage mapping and attack-chain decomposition, not as a defense in itself.
- Two competing 2026 layerings exist (Xu/Chen execution-surface vs. Lin et al. lifecycle-phase); pick the one that fits the question.
- Pair the layered map with mechanism-based models — [lethal trifecta](lethal-trifecta-threat-model.md) and [defense-in-depth](defense-in-depth-agent-safety.md) — to choose specific controls.

## Related

- [Lethal Trifecta Threat Model](lethal-trifecta-threat-model.md) — capability-based companion to the layered taxonomy
- [Defense-in-Depth Agent Safety](defense-in-depth-agent-safety.md) — independent mechanisms layered across the four surfaces
- [Lifecycle-Integrated Security Architecture for Agent Harnesses](lifecycle-security-architecture.md) — competing lifecycle-phase layering with cross-layer feedback
- [Enterprise Agent Hardening](enterprise-agent-hardening.md) — production controls across all four layers
- [OWASP LLM Top 10 (2025): Agent Security Crosswalk](owasp-llm-top-10-2025-agent-crosswalk.md) — maps named threats onto controls; pairs with the four-layer grid for coverage mapping
- [Action-Audit Divergence: A Four-Mode Taxonomy for Runtime Hardening](action-audit-divergence-taxonomy.md) — complementary taxonomy focused on the runtime audit boundary
- [Three-Vector Evasion Taxonomy for Agent Security Tests](temporal-spatial-semantic-evasion-taxonomy.md) — orthogonal taxonomy organizing how attacks evade per-layer checkpoints
- [Computer-Systems Lens for Always-On Agent Security](computer-systems-lens-agent-security.md) — an alternate framing that maps the same threats onto OS components rather than execution layers
