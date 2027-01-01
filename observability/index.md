---
title: "Observability for AI Agents: Tracing and Debugging"
description: "Tracing, debugging, loop detection, circuit breakers, and logging patterns for understanding what agents are doing and diagnosing failures."
tags:
  - observability
  - index
last_reviewed: 2026-05-27
---

# Observability

> Tracing, debugging, loop detection, and logging patterns for understanding agent behavior.

Canonical web edition: https://agentpatterns.ai/observability/ · CC BY 4.0

## Pages

- [Agent Debug Log Panel: Chronological Event Inspection for Session Debugging](agent-debug-log-panel.md) — A persistent, chronological event-log surface separate from the user-facing transcript — lets operators replay and debug past agent sessions from the same events the agent saw
- [Agent Debugging](agent-debugging.md) — A systematic process for tracing why an agent produced wrong, incomplete, or unexpected output
- [Agent Observability: OTel, Cost Tracking, and Trajectory Logging](agent-observability-otel.md) — OpenTelemetry metrics, trajectory tracing, and structured audit trails for cost attribution, compliance, and debugging that survives context resets
- [Agent-Reactive Bugs at the Model-Harness Boundary](agent-reactive-bugs.md) — A failure class that surfaces only when a specific model output meets harness code that mishandles it — diagnosed from paired model-output and harness-reaction traces, not from either side alone
- [Centralized LLM Gateway for Per-Dimension Agent Budgets](llm-gateway-per-dimension-budgets.md) — Route every coding-agent model call through one proxy that enforces spend caps by organization, workspace, user, and API key across hourly-to-monthly windows, wired to traces
- [Context-Usage Attribution: Per-Source Breakdown of Agent Context](context-usage-attribution.md) — An always-on observability surface that breaks the context window into rules, skills, MCP returns, subagent transcripts, and conversation history — so operators prune the right source instead of guessing
- [Cost-Aware Tracing for Skill Distillation](cost-aware-tracing-skill-distillation.md) — Per-step USD cost paired with redundancy flags lets a distillation pipeline distinguish necessary steps from incidental ones — prune patches transfer; preserve patches do not
- [Circuit Breakers for Agent Loops](circuit-breakers.md) — Stop agents automatically when progress stalls — repeated errors, escalating costs, context exhaustion, or circular behavior signal a halt
- [Debugging the Tool-Call Loop Before Reaching for a Framework](tool-call-loop-instrumentation.md) — Give each hop of the tool-call loop its own structured error class before swapping in a heavier agent framework
- [Event-Loop Contention in Async Agent Fan-Out](event-loop-contention-async-fan-out.md) — Adding concurrent agents raises end-to-end latency when per-response CPU work serializes on one event loop — how to tell it apart from provider throttling and connection-pool exhaustion
- [Event Sourcing for Agents](event-sourcing-for-agents.md) — Agents emit structured intentions in validated JSON; a deterministic orchestrator validates, persists, and applies effects for replay-verifiable execution
- [Failure-Aware Observability for Multi-Agent LLM Systems](failure-aware-observability-multi-agent.md) — A six-signal trace taxonomy — tool reliability, execution recovery, orchestration loops, evidence availability, information change, budget pressure — that maps recurring multi-agent failure modes to online observability so wasted runs are caught mid-trajectory
- [Harness Bug Detection Patterns](harness-bug-postmortem-patterns.md) — Three detection gaps — idle-state evals, internal-vs-public build parity, per-model ablation — drawn from Anthropic's April 2026 Claude Code postmortem
- [Harness Preflight Doctor Command for Agent Diagnostics](harness-preflight-doctor-command.md) — A dedicated doctor command validates a harness's auth, MCP reachability, config, tools, and version drift in one deterministic preflight pass before the agent starts work
- [Measure Agent Work per Turn by Prompt Type in Your Traces](per-turn-effort-by-prompt-type.md) — Count model calls and minutes per turn, group by prompt type, and compare with your reaction; one 43-turn case shows the limits
- [MCP Response-Size Observability: Find Context-Heavy Tools](mcp-response-size-observability.md) — Record the size of each MCP response, rank tools by P95 and total, and know where a byte count misstates context cost
- [Loop Detection](loop-detection.md) — Track repeated file edits within a session and signal the agent to try a different approach when it enters an unproductive cycle
- [Making Observability Legible to Agents](observability-legible-to-agents.md) — Wire browser automation, application metrics, and structured logs into agent context so agents can reason about system behavior from real signals
- [Measuring Issue-to-Merge Agent Pipelines from Forge Records](forge-derived-pipeline-measurement.md) — Measure cost, autonomy, and escalation from forge and billing records, declaring each billing key's request population and capturing commit lists before squash merges erase them
- [Observability Feedback Loop: A 7-Step Debug Runbook](observability-feedback-loop.md) — A named runbook — query, correlate, reason, implement, restart, rerun, verify — that closes the loop on agent debugging by tying the verification predicate to the originating signal
- [Outcome-Attributed Coding Agent Spend Tracking](outcome-attributed-coding-agent-spend.md) — Map coding-agent trace spend many-to-many to pull requests as a diagnostic lens, paired with task stratification, quality checks, and billing reconciliation
- [Prebuilt Agent Monitoring Dashboard](prebuilt-agent-monitoring-dashboard.md) — Ship a templated Grafana view with the agent stack to close the OTel-emitter-to-consumer gap — under the conditions of a shared backend, stable model class, and verified emitter
- [Preventive and Detective Agent Governance Built on Traces](trace-backed-agent-governance.md) — Guardrails and spend limits need traces to show they held; online evals, alerts, drift checks and human review run on the same traces. LangChain's account, with its limits
- [Reader-Scoped Trace Views: When to Build Your Own UI](reader-scoped-trace-views.md) — Decide between the shipped dashboard, the backend's own widget builder, and an interface you write over the trace API — and what you own once you build one
- [Record the Request Side to Make a Transcript Replayable](request-side-transcript-recording.md) — Recording each API request's system prompt, tools, and parameters is what lets a shared transcript reproduce the request instead of describing it
- [Sizing Vendor-Emitted Agent Telemetry by Signal Tier](vendor-emitted-telemetry-signal-tiers.md) — Classify each Copilot surface by the strongest signal it emits (joined trace, detached trace, or counters alone) before building an alert or dashboard on it
- [Strained Coherence as a Pre-Failure Signal in Agent Trajectories](strained-coherence-pre-failure-signal.md) — A trajectory judge flags spans where the agent acknowledges a conflict then proceeds anyway; a late-stage triage signal that works only on verbose backbones and erodes under direct optimization pressure against the judge
- [Subagent OTel Trace Correlation via agent_id Attribute](subagent-otel-trace-correlation.md) — Propagate a stable agent identifier as both an HTTP header on outgoing API requests and an OTEL span attribute so multi-agent traces become queryable by agent identity, independent of span lineage
- [Decide Whether System Prompts Belong on Trace Spans](system-prompts-on-trace-spans.md) — Claude Code 2.1.346 can put custom and appended system prompts on trace spans; enable it for one debug session to a restricted collector, and know which details the docs leave out
- [Trace Packing: Raw Span Storage for Replayable Agent Traces](trace-packing-raw-span-storage.md) — Keep each agent span intact and let the storage layer compress what spans share, so forked and compacted runs stay replayable; the evidence is one vendor's own benchmarks and production data
- [Trajectory Logging via Progress Files and Git History](trajectory-logging-progress-files.md) — Capture a full, replayable audit trail of agent decisions across sessions using only a progress file, git commits, and a bootstrap script
- [Layered Misalignment Monitoring with Unflagged Sampling](layered-misalignment-monitoring.md)
- [Trajectory as the Monitoring Unit for Production Agents](trajectory-as-monitoring-unit.md) — Which inherited MLOps signals stay valid when agents reach production, which go blind, and why the monitored unit moves from the prediction to the run
- [Trajectory Projection: A Flattened View of Agent Traces](trajectory-projection.md) — Flattens a multi-agent trace into one ordered message list for SME review and behavioral scoring, and why root-cause attribution still needs the trace
- [Trajectory Pre-Filter for Failure Diagnosis (TrajAudit)](trajectory-prefilter-failure-diagnosis.md) — Wrap the failure-investigator LLM with a pattern-matching noise filter and a test-report-seeded preliminary diagnosis so long-context attention concentrates on failure-relevant trajectory spans
- [Corpus-Level Trace Diagnostics for LLM Agents](corpus-level-trace-diagnostics.md) — Survey hundreds of agent traces with a scout-investigator multi-agent pipeline to surface recurring failure modes single-trace inspection misses.
- [Traces Need Feedback to Power Learning](traces-need-feedback-to-power-learning.md) — A trace records what the agent did; only a verdict attached to it labels whether it was right — couple them at write time so the trace store doubles as an eval corpus
- [Visible Thinking in AI-Assisted Development](../human/visible-thinking-ai-development.md) — When AI handles production speed, meaningful commits, signal-rich PRs, and clear branch naming become the primary quality differentiators
