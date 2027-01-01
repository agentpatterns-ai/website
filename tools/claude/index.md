---
title: "Claude Code for AI Agent Development"
description: "Tool-specific reference for Claude Code's agentic features. - Sub-Agents — Ephemeral, isolated agents for focused task execution - Agent Teams — Coordinated"
tags:
  - claude
  - index
applies_to: "claude-code@2.x"
last_reviewed: 2026-06-14
status: current
---
# Claude Code

> Tool-specific reference for Claude Code's agentic features.

Canonical web edition: https://agentpatterns.ai/tools/claude/ · CC BY 4.0

These features run on Anthropic's current model line. As of June 2026 the Claude models reference lists Claude Fable 5 at general availability and Claude Mythos 5 in preview, both fronting adaptive thinking and a 1M-token context window — positioned above the prior Opus 4.8 generation ([Claude models overview](https://platform.claude.com/docs/en/docs/about-claude/models)).

## Pages

- [Sub-Agents](sub-agents.md) — Ephemeral, isolated agents for focused task execution
- [Claude Code Subagent Model Fallback: What Carries Down](subagent-fallback-carry-over.md) — From v2.1.330, agents with no model and forks started by a subagent on a fallback run on it; how to check each agent's model
- [Claude Code Flagged-Message Model Switch: What Changes and How to Control It](flagged-message-model-switch.md) — A flagged message re-runs on a fallback model; routing by model, the controls by run type, and what the docs leave open
- [Claude Code Model Availability Fallback on Cloud Providers](model-availability-fallback.md) — When a cloud account lacks the planned model, Claude Code can use another; how to make it fail and check which model ran
- [Claude Code Auto Memory: Where to Put Strict Rules](auto-memory-index-rule-placement.md) — From 2.1.348, `MEMORY.md` is no longer presented as instructions to follow exactly; where rules go and how to size the index
- [Claude Code /status Diagnostics for Broken and Ignored Config](status-config-diagnostics.md) — From 2.1.327, `/status` lists broken agent, skill, command and output style files, keybinding errors, an unavailable sandbox, ignored permission settings and dead hook matchers
- [Claude Code 64 KB Frontmatter Limit for Skills and Agents](frontmatter-size-limit.md) — From 2.1.340, project and plugin skills, commands and agents with over 64 KB of frontmatter do not load; check size in CI and required names before headless runs
- [Agent Teams](agent-teams.md) — Coordinated multi-agent sessions with shared task lists
- [Agent View](agent-view.md) — Dispatch-attach-monitor surface for parallel background sessions, with blocked-on-input as a first-class state
- [Auto Mode](auto-mode.md) — Classifier-based permission gating for unattended execution
- [Hard-Deny Classifier Rule](hard-deny-classifier-rule.md) — Unconditional block layer inside auto mode's classifier — user intent and allow exceptions do not apply
- [Claude Code Auto Mode Rule Disclosure](auto-mode-rule-disclosure.md) — From 2.1.353, auto mode shows Claude your block rules; what holds once it reads them, and how to word them
- [Flagged MCP Browser Actions Beat Allow Rules in Auto Mode](auto-mode-mcp-browser-allow-rules.md) — From 2.1.340, auto mode blocks MCP browser and simulator actions its safety check flags, even if a rule allows them
- [Parameter-Level Permission Rules](tool-param-value-permission-rules.md) — `Tool(param:value)` syntax matches deny/ask rules against a tool's input-parameter values, e.g. `Agent(model:opus)` to block Opus subagents
- [Read-Only Bash Approval for Shell Syntax in the Agent SDK and GitHub Actions](shell-syntax-read-only-bash-approval.md) — From 2.1.347, Agent SDK apps and GitHub Actions need permission or an allow rule for read-only Bash commands with `$`, brackets and other shell syntax
- [Bare Mode](bare-mode.md) — Deterministic headless CI mode — skip all local config discovery with `--bare`
- [Extension Points](extension-points.md) — Decision framework for choosing between CLAUDE.md, rules, skills, hooks, subagents, MCP, and plugins
- [Claude Code User Instructions When CLAUDE_CONFIG_DIR Is Set](config-dir-user-instructions.md) — Which user files a relocated session reads, how to check the loaded list, and when to leave `~/.claude` out
- [Hooks & Lifecycle](hooks-lifecycle.md) — Deterministic automation at 12+ lifecycle events
- [Claude Code Trust Dialog: Review Hooks Before You Accept](trust-dialog-hook-review.md) — From 2.1.353 the launch trust dialog no longer lists hooks, and `claude -p` skips it, so read a clone's settings files first
- [Managed PostToolUse Hooks Skip Refused Tool Calls](managed-posttooluse-skips-refused-calls.md) — From 2.1.328, a managed PostToolUse log lists completed calls only; log refusals at PreToolUse and PermissionDenied
- [PostToolUse Hooks and Backgrounded Bash Commands](posttooluse-backgrounded-commands.md) — A Bash return in PostToolUse does not prove the command finished; take pass or fail from a status the command writes
- [Agent SDK](agent-sdk.md) — The Claude Code runtime as a library for custom applications
- [/batch & Worktrees](batch-worktrees.md) — Parallel execution with worktree isolation
- [Feature Flags & Environment Variables](feature-flags.md) — Curated reference for the most impactful configuration knobs
- [Session Scheduling](session-scheduling.md) — /loop and cron tools for recurring prompts within a session
- [Self-Paced /loop Ends When a Turn Does Not Reschedule](self-paced-loop-reschedule.md) — From v2.1.319 a self-paced loop stops on any turn that skips `ScheduleWakeup`; end each turn on a decision or set `CLAUDE_CODE_LOOP_KEEPALIVE=1`
- [Cloud-Scheduled Routines vs Local Session Scheduling](cloud-scheduled-routines.md) — When to move schedule out of the local box; cloud Routines trade working-tree fidelity for uptime continuity
- [Claude Code Cloud Sessions](cloud-sessions.md) — What crosses the VM boundary: repo state, config, credentials, network allowlist bypass paths, and pause and reclaim
- [Skill Eval Loop](skill-eval-loop.md) — Test, benchmark, A/B-compare, and optimize agent skills with the skill-creator eval framework
- [Reloading Skills Mid-Session](reload-skills-mid-session.md) — Re-scan skill directories with /reload-skills or a SessionStart hook, picking up edits without losing context
- [Monitor Tool](monitor-tool.md) — Stream stdout from background scripts to Claude line-by-line, eliminating polling loops
- [MCP Tasks in Claude Code: Background Calls and When to Wait](mcp-tasks-background.md) — A server-run MCP task backgrounds at once and a long main-conversation call after two minutes; two environment variables change when Claude waits
- [Plugin Background Monitors](plugin-background-monitors.md) — Declarative supervision auto-armed at session start via the `monitors` manifest key
- [Plugin-Activated Main-Agent Override and Bin/ PATH Injection](plugin-main-agent-override-and-path-injection.md) — Plugin `settings.json` swaps the main thread agent; `bin/` injects executables onto the Bash tool's PATH for the plugin's enabled lifetime
- [Channels Permission Relay](channels-permission-relay.md) — Forward tool-use approval prompts to your phone for unattended agent runs
- [Managed Settings Drop-In Directory](managed-settings-drop-in.md) — Deploy independent policy fragments per team without merge conflicts
- [Claude Code Enterprise Admin Console Settings and Hooks](enterprise-admin-console-settings.md) — From 2.1.336, console hooks and a status line can apply at sign-in, subject to machine policy and gateway configuration
- [Claude Code Company Sign-In to an LLM Gateway (inferenceIdpOidc)](company-sign-in-llm-gateway.md) — From 2.1.347, developers can sign in with company accounts to an `ANTHROPIC_BASE_URL` gateway that accepts their identity provider's tokens; where the key is read, and what the docs leave open about session length
- [PowerShell Tool](powershell-tool.md) — Native Windows shell for Claude Code via PowerShell instead of Git Bash
- [Skill disallowed-tools Frontmatter](skill-disallowed-tools.md) — Skill-layer tool denial: remove tools from the model while a skill is active, the deny-side complement to allowed-tools
- [Local Plugin Scaffolding (`claude plugin init`)](local-plugin-scaffolding.md) — Auto-load plugins from `.claude/skills/<name>/.claude-plugin/plugin.json` and scaffold the layout in one command — when the manifest earns its keep over a loose skill, and when it does not
- [When Marketplace Listing Edits Reach Installed Claude Code Plugins](marketplace-listing-edits-installed-plugins.md) — From 2.1.340, most third-party listing edits reach you only with a new plugin version or a reinstall
- [Mods](mods.md) — Plugin code that runs inside Claude Code's process: it can draw panes, rewrite events, and approve a call a `PreToolUse` hook blocked, which decides when to pick one over a settings hook
- [In-Session Transcript Search](transcript-search.md) — Claude Code's Ctrl+O transcript mode plus `/`, `n`, `N` turns a long session transcript into a navigable index — the in-session counterpart to offline transcript analysis
- [/code-review Default Scope](code-review-local-scope.md) — A no-target review compares against `origin`'s default branch, except on stacks that v2.1.347 or later detects and on Opus 5 at `medium` or `high` effort
- [Claude Code Subagent Progress Summaries: What They Cost](subagent-progress-summary-cost.md) — From v2.1.327 to v2.1.330, terminal-session summaries are written from short notes per route; the changelog gives no saving, and one variable turns them off
- [Critical-Path rm Check](critical-path-rm-check.md) — Claude Code asks before an `rm` or `rmdir` aims at root, home or the working folder, and denies it where no one can answer; it misses some commands
- [Claude Code rm Refusal on Home and System Folders](rm-home-and-system-folder-refusal.md) — From 2.1.347, Claude Code refuses an `rm` of the home folder, the whole disk or a top-level system folder on macOS, Linux and WSL; not on self-hosted runners or with a temporary config folder
- [Claude Code Skill Model Override: What Stays on Session](skill-model-override-scope.md) — From v2.1.330 a skill Claude runs with a `model` setting leaves subagents, forks, compaction and `/recap` on the session model; `context: fork` skills are the exception
- [Moving Users to a Vetted Plugin Copy with Managed Plugin Redirects](managed-plugin-redirects.md) — From 2.1.352 a managed `pluginRedirects` entry can move users to your plugin copy; secrets and the data folder stay under the old ID
