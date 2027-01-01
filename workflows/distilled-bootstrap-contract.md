---
title: "Distilled Bootstrap Contract: Agent-Authored Repo Setup"
term: "Distilled Bootstrap Contract"
description: "Run a multi-agent discovery pipeline once, then version the resolved setup heuristics as a contract that future agents consume instead of rediscovering."
tags:
  - workflows
  - agent-design
  - tool-agnostic
  - arxiv
last_reviewed: 2026-06-03
maturity: emerging
---

# Distilled Bootstrap Contract: Agent-Authored Repo Setup

> Version an agent's Docker-verified repo-setup heuristics as a `.bootstrap` contract, converting per-session discovery cost into amortized lookup cost for every future agent.

Canonical web edition: https://agentpatterns.ai/workflows/distilled-bootstrap-contract/ · CC BY 4.0

A distilled bootstrap contract is an agent-authored, version-controlled artifact that records the dependencies, repair steps, and verification commands a coding agent discovered while bootstrapping a repository from a bare environment. Subsequent agent sessions consume the contract directly, skipping the trial-and-error phase. The pattern was introduced as BootstrapAgent, a multi-agent framework that combines evidence extraction, structured planning, Docker-based verification, and trace-driven repair to produce a `.bootstrap` contract, and reports a 92.9% bootstrap success rate alongside a 25.9% reduction in downstream agent token usage and a 22.3% reduction in build time ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815v1)).

## When this applies

The pattern pays back only under three conditions. Use it when all three hold; otherwise prefer an operator-authored bootstrap file (for example, `copilot-setup-steps.yml`) or a working `make bootstrap` target.

- Multiple agent sessions will bootstrap the same repo. A single throwaway session does not amortize the discovery cost. The amortization logic is the same as for caching: cost shifts from per-session to one-time-plus-lookup, and only pays back at reuse.
- A deterministic build or test target exists. The discovery agent needs a pass/fail signal it can verify against — `pytest`, `npm test`, `cargo build`, or an equivalent that returns a clean exit code on success ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815)). Without it, distillation degenerates into uncritical transcription of trial-and-error steps.
- The build system is stable on the order of weeks, not days. A `pyproject.toml` or `package.json` that churns weekly produces a contract that goes stale faster than it gets reused. Each consumer either re-verifies, which erodes the time saving, or trusts a stale contract, which erodes correctness.

## How the pipeline works

BootstrapAgent decomposes bootstrap discovery into four stages, each producing an artifact the next stage consumes ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815)):

```mermaid
graph TD
    A[Evidence Extraction] -->|README, dep files| B[Structured Planning]
    B -->|ordered setup plan| C[Docker Verification]
    C -->|pass/fail traces| D[Trace-Driven Repair]
    D -->|repaired plan| C
    C -->|verified plan| E[.bootstrap Contract]
```

1. Evidence extraction parses `README`, dependency manifests, CI files, and other in-repo signals to seed an initial setup plan.
2. Structured planning orders the candidate steps into a verifiable sequence rather than a flat list.
3. Docker-based verification runs the plan in a clean container and captures execution traces. The deterministic pass/fail signal is what makes the trace usable as a distillation source ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815)).
4. Trace-driven repair consumes failed traces and proposes fixes. The paper introduces two optimizations:
   - Warm repair with clean replay debugs iteratively against a warm container for speed, then re-validates against a fresh container so the contract remains cold-start reproducible.
   - Delta repair with a sanity check guards against the agent gaming verification by overfitting to a spurious pass.

The resulting contract captures environment setup, diagnostic checks, minimal verification commands, and accumulated repair knowledge ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815)). It is version-controlled in the repo so future agents discover and consume it through ordinary file-system reads.

## Why it works

The pattern converts a per-session discovery cost into a one-time amortized cost plus a per-session lookup cost. Each agent session that bootstraps a repo from scratch spends tokens and time on the same evidence-gathering and trial-and-error work. SetupBench measures this waste directly, finding that 38–89% of agent actions during bootstrap are unnecessary compared to optimal human behavior ([arXiv 2507.09063](https://arxiv.org/abs/2507.09063v1)). The contract caches the resolved heuristics in a deterministically verifiable, agent-consumable form so subsequent sessions skip the discovery phase. Docker-based verification is load-bearing: it gives the discovery agent a deterministic pass/fail signal, which is what makes the trial-and-error trace usable as a distillation source ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815v1)). Without it, no objective ground truth exists from which to extract a contract.

This is the same logic that underlies build artifact caching and the operator-authored `copilot-setup-steps.yml` surface that GitHub Copilot consumes ([GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)). The contract is the agent-authored counterpart, automating the production of an artifact a human previously wrote.

## When this backfires

- One-shot or short-lived repositories. The multi-agent discovery pipeline (evidence extraction, Docker verification, and trace-driven repair) is heavier than a single agent rediscovering setup. If no second session will reuse the contract, the cost is not amortized.
- Maintainer-authored bootstrap already exists. When `copilot-setup-steps.yml`, a devcontainer, or a working `make bootstrap` target is in place, an agent-distilled contract duplicates the surface and creates two sources of truth. Prefer the [Repository Bootstrap Checklist](repository-bootstrap-checklist.md) approach.
- No deterministic verification target. Repos without `pytest`, `npm test`, or an equivalent give the discovery agent nothing to verify against. Without a pass/fail signal, the agent cannot distinguish a working setup from one that compiles but does not run ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815)).
- Hallucination-sensitive environments. SetupBench documents that agents "generate constraints not present in original tasks" during bootstrap ([arXiv 2507.09063](https://arxiv.org/abs/2507.09063v1)). A distilled contract durably encodes those phantom steps, and downstream agents will follow them as if they were necessary.
- Rapidly changing build system. If dependency files churn weekly, the contract goes stale faster than agents reuse it. The cheaper non-persistent alternative is Repo2Run-style per-session iterative Docker synthesis, which reports 86.0% success on 420 Python repos without any contract layer ([arXiv 2502.13681](https://arxiv.org/abs/2502.13681v4)).

## Example

The contract is the agent-authored counterpart of Copilot's operator-authored bootstrap file. Both produce a deterministic setup sequence; they differ in authorship and granularity.

Operator-authored — `.github/workflows/copilot-setup-steps.yml` ([GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)):

```yaml
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-4-core
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
```

Agent-authored — a `.bootstrap` contract produced by the BootstrapAgent pipeline records the same kinds of steps, plus the diagnostic checks, the minimal verification commands, and the accumulated repair knowledge the discovery agent gathered from failed-then-fixed trial-and-error iterations ([arXiv 2605.15815](https://arxiv.org/abs/2605.15815)). The BootstrapAgent paper defines the contract format; subsequent agents read it instead of re-running the discovery loop.

## Key Takeaways

- A distilled bootstrap contract caches the resolved repo-setup heuristics that an agent discovered during initial exploration, converting per-session discovery cost into amortized lookup cost.
- The pipeline has four stages — evidence extraction, structured planning, Docker-based verification, and trace-driven repair — and depends on a deterministic build or test target to produce a usable pass/fail signal.
- The pattern is Qualified, not universal: it pays back only when multiple agents will reuse the contract, a verification target exists, and the build system is stable.
- Operator-authored alternatives like `copilot-setup-steps.yml` remain preferable when a maintainer is willing to write one — they are deterministic by construction and avoid encoding agent hallucinations as durable truth.
- The non-persistent baseline (Repo2Run-style per-session iterative Docker synthesis) already hits 86.0% success ([arXiv 2502.13681](https://arxiv.org/abs/2502.13681v4)), so the marginal value of the contract is bounded by reuse frequency.

## Related

- [Agent Environment Bootstrapping](agent-environment-bootstrapping.md) — Operator-authored `copilot-setup-steps.yml` and the deterministic alternative to agent-discovered setup.
- [Agent-Led Dev-Environment Iteration with Validation and Rollback](agent-led-dev-environment.md) — Adjacent agent-authored bootstrap pattern that synthesizes a Dockerfile with rollback per attempt.
- [Repository Bootstrap Checklist](repository-bootstrap-checklist.md) — Dependency-ordered sequence for adding agent support to an existing repo, the operator-authored counterpart to this workflow.
- [Memory Synthesis from Execution Logs](../patterns/agent-design/memory-synthesis-execution-logs.md) — General mechanism for extracting durable lessons from agent execution traces; bootstrap distillation is one applied instance.
- [Agent-Generated Onboarding Guide as a Durable Artifact](agent-generated-onboarding-guide.md) — Companion pattern that produces a human-consumable ramp-up guide; the bootstrap contract is the agent-consumable equivalent.
