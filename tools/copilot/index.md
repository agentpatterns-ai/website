---
title: "GitHub Copilot for AI Agent Development"
description: "Tool-specific reference for GitHub Copilot's agentic features. - Agent Mission Control — Centralized dashboard for assigning, steering, and tracking coding"
tags:
  - copilot
  - agent-design
  - index
applies_to: "copilot@1.x"
last_reviewed: 2026-05-27
status: current
---
# GitHub Copilot

> Tool-specific reference for GitHub Copilot's agentic features.

Canonical web edition: https://agentpatterns.ai/tools/copilot/ · CC BY 4.0

## Pages

- [Agent Mission Control](agent-mission-control.md) — Centralized dashboard for assigning, steering, and tracking coding agent tasks across repositories
- [Copilot CLI BYOK and Local Model Support](copilot-cli-byok-local-models.md) — Connect Copilot CLI to any OpenAI-compatible provider or run fully local models for cost control, data residency, and offline workflows
- [Agent Mode](agent-mode.md) — Local, synchronous agentic execution in VS Code, JetBrains, Eclipse, and Xcode
- [Cloud Agent Organization Controls](cloud-agent-org-controls.md) — Three-tier governance model for runner configuration, firewall policy, and commit traceability
- [Cloud Agent: Research, Plan, and Code Phases](cloud-agent-research-plan-code.md) — Three-phase execution model with explicit developer checkpoints between Research, Plan, and Code
- [Coding Agent](coding-agent.md) — Asynchronous agent that works via GitHub Actions to plan, implement, and open PRs
- [Copilot Dedicated App (Desktop)](copilot-dedicated-app.md) — Standalone Windows/macOS/Linux desktop client where the agent session is the primary tenant of the window; one thin client over backend-held session state, not a unified app spanning web, mobile, and IDE
- [Copilot Projects: Harness-Sized Fan-Out Across Repositories](copilot-projects-harness-sized-fan-out.md) — Public-preview Projects in the Copilot app: Copilot picks the agent count across repositories and returns results such as pull requests for review. The sources publish no cap or sizing rule
- [Copilot Working Set Review Coverage](working-set-review-coverage.md) — Reconcile VS Code Keep and Undo decisions with terminal edits, staged changes, and untracked files
- [Copilot App Diff, Terminal, and Browser Panels](copilot-app-diff-terminal-browser.md) — The three working surfaces beside the chat pane: two diffs with different exits, a terminal you drive against a session worktree, and a browser panel whose governance is published for VS Code and absent here
- [Copilot App Customize Tab vs Repo Configuration Files](copilot-app-customize-tab.md) — What the app's Customize tab installs per user, the two app-side surfaces with no repo copy, and why the committed file is still the only config the cloud agent reads
- [Background Curation of Agent Context (Copilot Dreaming)](copilot-dreaming.md) — The background layer rewrites Copilot's memories without per-change approval. It proposes instruction and skill edits as pull requests and reverts nothing when you switch it off
- [GitHub Copilot Dynamic Workflows: Orchestration in Code](copilot-dynamic-workflows.md) — A program in a Copilot extension fixes a task's steps and calls agents for judgment; where the permission boundary falls, and how the CLI and app surfaces differ
- [Copilot Extensions](copilot-extensions.md) — Build agents and skillsets that integrate into Copilot Chat via GitHub Marketplace (deprecated — see [migration guide](../../tool-engineering/copilot-extensions-to-mcp-migration.md))
- [copilot-instructions.md Convention](copilot-instructions-md-convention.md) — Repository-level instruction file for persistent project context
- [Copilot Spaces](copilot-spaces.md) — Named context collections that ground Copilot in curated reference material across repositories, files, PRs, issues, and uploads
- [GitHub Copilot in Xcode's Built-In Coding Assistant](xcode-built-in-coding-assistant.md)
- [Custom Agents, Skills & Plugins](custom-agents-skills.md) — Define specialized agents, reusable skills, and installable bundles
- [Embedding the Copilot SDK in a Managed Java Runtime](copilot-sdk-managed-runtime.md) — What embedding an agent loop costs a JVM host with its own concurrency model: the executor seam, container context propagation, and the JDK level it assumes
- [Bounding an Embedded Copilot SDK Agent's Tool Set](copilot-sdk-tool-scoping.md) — The tool allowlist and the permission hook are independent controls, and a handoff orchestrator supplies transfer tools at invocation that the session config never named
- [Copilot Server-to-Server Authentication: What the Workload Identity Covers](copilot-server-to-server-authentication.md) — A GitHub App installation access token with the organization `Copilot Requests` permission at Read-only makes Copilot SDK requests billed to the organization, in public preview; the cloud agent's tasks API still rejects the same credential
- [Dependabot Agent Assignment](dependabot-agent-assignment.md) — Route Dependabot alerts to Copilot for autonomous fix generation with human review at merge
- [Managing Agent Skills from the GitHub CLI](gh-skill-cli-management.md) — Install, pin, update, and publish agent skills with `gh skill` for scriptable provisioning
- [MCP Integration](mcp-integration.md) — Connect Copilot to external tools via Model Context Protocol
- [Monorepo Skill and Agent Discovery](monorepo-hierarchical-discovery.md) — Hierarchical configuration discovery from working directory to git root, enabling per-package skills and MCP servers
- [GitHub Copilot App Slash Commands and What They Change](slash-commands-copilot-app.md) — A fixed, GitHub-provided command set mapped by the session state each one changes; your own named operations ship as a custom agent or agent skill, not a prompt file
- [Unified Sessions View and CLI Agent in JetBrains](unified-sessions-view.md) — Chat-window registry aggregating CLI agent, agent mode, custom agent, and sub-agent sessions with worktree or workspace isolation
- [Agent Host Review Comments: Server-Side Feedback Transport](agent-host-review-comments.md) — Server-side review comment storage via three agent tools, enabling async resolution after client disconnect
- [Shared Copilot Automations: Team Ownership Outside Git](shared-copilot-automations.md) — The shared type moves an agent procedure from one developer's account to the repository and leaves it uncommitted, so a change to it is gated by write access and recorded in change history rather than a pull request
- [Anonymized Customization Metrics in the Copilot CLI](anonymized-customization-metrics-copilot-cli.md) — The September 2026 CLI customization fields count use and variety but withhold customer-defined names, so they cannot settle which of your customizations to retire
- [Named Customization Metrics in the Copilot Usage Metrics API](named-customization-metrics-copilot.md) — The October 2026 change prints the names your organization gave its customizations, under four conditions that decide whether a given name appears, three of which are documented to leave the activity under `other` instead
- [Copilot Auto Tiers: Weighting Cost Against Quality](copilot-auto-tier-selection.md) — The efficiency, balance, and intelligence tiers reweight which model auto prefers per prompt; they set no price, no quality floor, and no org policy
- [VS Code Agents App: Agent-Native Parallel Task Execution](vscode-agents-parallel-tasks.md) — Run multiple agent sessions simultaneously across projects — each session inherits workspace custom instructions and MCP servers, enabling practical fan-out task execution
- [Copilot Evals: What a First-Party Eval Harness Measures](copilot-evals-first-party-harness.md) — Public-preview harness that tests a skill, custom agent, or MCP tool by saved run; one trial is one sample, and the documented CI gate is the Vally CLI's `--require-pass`
- [Issue Artifacts: Keeping Agent Plans and Research on the Issue](issue-artifacts.md) — Named, versioned Markdown, HTML, and link objects on a GitHub issue; the feature is generally available, the `gh issue artifact` command is still labelled preview, and Enterprise Server and data-residency tenants have no support yet
- [Pull Request Artifacts: What Agent Review Evidence Proves](pull-request-artifacts.md) — Public-preview Markdown and HTML reports on a pull request; the writer controls the commit label, the schema has no pass or fail field, and deletion is permanent
