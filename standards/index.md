---
title: "Open Standards and Protocols for AI Agent Development"
description: "Open standards and conventions shaping the AI agent ecosystem. - Agent-to-Agent (A2A) Protocol — An open standard for inter-agent communication — agents"
tags:
  - standards
  - tool-agnostic
  - index
last_reviewed: 2026-05-27
---
# Standards

> Open standards and conventions shaping the AI agent ecosystem.

Canonical web edition: https://agentpatterns.ai/standards/ · CC BY 4.0

## Pages

- [A2UI: Framework-Agnostic Generative UI Standard](a2ui.md) — An open standard for agents to emit declarative UI blueprints that a host application renders with its own native components
- [ACDL: A Language for Describing Agentic LLM Contexts](acdl-context-description-language.md) — A formal notation for specifying how an LLM agent's context is assembled and evolves across interaction steps
- [Agent-to-Agent (A2A) Protocol](a2a-protocol.md) — An open standard for inter-agent communication — agents discover capabilities, delegate tasks, and exchange results over HTTP
- [Agent Plugins: Portable Packaging With Client-Defined Trust](agent-plugins-standard.md) — A vendor-neutral directory format for shipping Agent Skills, MCP servers, and hooks across clients, which leaves installation, provenance, and permissions to each client
- [Agent Cards: Capability Discovery Standard](agent-cards.md) — Machine-readable JSON descriptors that advertise agent capabilities, skills, and authentication at a well-known URL
- [Agent Definition Formats: How Tools Define Agent Behavior](agent-definition-formats.md) — Agent definitions control system prompt, tool access, model selection, and permissions — the format varies by tool but the concerns are the same across all implementations
- [Agent Skills: Cross-Tool Task Knowledge Standard](agent-skills-standard.md) — The Agent Skills open standard packages task-specific knowledge into portable SKILL.md folders that AI coding tools can discover and load on demand
- [Agentic Resource Discovery: Federated Pre-Invocation Search](agentic-resource-discovery.md) — ARD v1.0 describes searchable entries and federated registries so agents find MCP servers, A2A agents, and skills before invocation
- [AGENTS.md: A README for AI Coding Agents](agents-md.md) — AGENTS.md is an open standard for a project-level instruction file that gives AI coding agents the context they need to work effectively in a codebase
- [Governance Layer for Agent Interoperability Protocols](protocol-governance-layer.md) — Interoperability protocols coordinate agent tasks but cannot express governance, so teams add membership, voting, dissent, escalation, and audit as a separate layer
- [Directory-Aware Plugin Suggestions via `pluginSuggestionMarketplaces`](directory-aware-plugin-suggestions.md) — A three-lever managed-settings pattern that pins only directory-relevant plugins from admin-allowlisted marketplaces in the Claude Code `/plugin` Discover tab
- [llms.txt: Making Your Project Discoverable to AI Agents](llms-txt.md) — Publish a standardized /llms.txt so agents can navigate your site without crawling every page
- [MCP: The Plumbing Behind Agent Tool Access](mcp-protocol.md) — The Model Context Protocol is an open standard for connecting AI agents to external tools and data sources
- [OAuth Client ID Metadata Documents (CIMD) for MCP Servers](oauth-client-id-metadata-documents.md) — CIMD makes an OAuth client_id a URL that dereferences to a JSON metadata document — the registration mechanism MCP recommends for cloud-hosted servers
- [OpenAPI as Agent Tool Specification](openapi-agent-tool-spec.md) — Use existing OpenAPI specs as the source of truth for agent tool definitions instead of writing schemas by hand
- [OpenTelemetry for Agent Observability](opentelemetry-agent-observability.md) — Vendor-neutral tracing standard for LLM calls, tool invocations, and agent spans using GenAI semantic conventions
- [Plugin and Extension Packaging: Distributing Agent Capabilities](plugin-packaging.md) — Package agents, skills, MCP servers, and hooks into installable bundles that solve the distribution problem for agent capabilities
- [Portable Agent Definitions: Full-Stack Identity as Code](portable-agent-definitions.md) — Package an entire agent as a version-controlled, framework-agnostic git artifact using the gitagent open standard
- [Stateless MCP: One Request per Tool Call](stateless-mcp.md) — The 2026-07-28 MCP revision drops the initialize handshake and Mcp-Session-Id, so a tool call is one self-describing HTTP request any server instance can answer
- [SUDP: Secret-Use Delegation Protocol for Agentic Systems](sudp-secret-use-delegation-protocol.md) — A proposed three-role protocol — requester proposes, user authorizes, custodian redeems once — so an agent never holds reusable authority for a user's secrets
- [Swarm Skills: Multi-Agent Extension of the Agent Skills Standard](swarm-skills-spec.md) — A May 2026 proposal that extends Anthropic's Agent Skills with multi-agent metadata, a per-role file layout, and a self-evolution lifecycle so coordination protocols travel as portable artifacts
- [Symphony: Open Spec for Issue-Tracker-Driven Coding Agent Orchestration](symphony-orchestration-spec.md) — Symphony is OpenAI's open spec for orchestrating coding agents from an issue tracker — each open ticket becomes an isolated workspace running its own agent session
- [Tool Calling Schema Standards](tool-calling-schema-standards.md) — Tool definitions converge on JSON Schema across providers but differ in field names, strict modes, and wrapping structures
- [WebMCP: Browser-Hosted Tool Contracts for In-Page AI Agents](webmcp.md) — A W3C Community Group draft that lets a web page register JavaScript tools through `navigator.modelContext` so an in-tab browser agent calls them by name instead of actuating the DOM
