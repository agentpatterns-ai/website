---
title: "Headless Claude in CI: Using -p and --max-turns for Safe Pipeline Integration"
term: "Headless Claude in CI"
description: "Run Claude non-interactively in CI/CD pipelines using print mode (-p) and cap agentic steps with --max-turns to keep pipelines predictable and cost-bounded."
tags:
  - workflows
  - cost-performance
  - claude
  - github-actions
  - agent-design
  - automation
aliases:
  - "claude print mode"
  - "non-interactive Claude"
  - "claude -p CI"
last_reviewed: 2026-05-27
maturity: adopted
---

# Headless Claude in CI: Using -p and --max-turns for Safe Pipeline Integration

> Run Claude non-interactively in CI/CD pipelines using print mode (`-p`) and cap agentic steps with `--max-turns` to keep pipelines predictable and cost-bounded.

Canonical web edition: https://agentpatterns.ai/workflows/headless-claude-ci/ · CC BY 4.0

Learn it hands-on: [Agents in the Pipeline](https://learn.agentpatterns.ai/workflows/agents-in-the-pipeline/) — guided lesson with quizzes.

## Print mode

`claude -p "<prompt>"` runs Claude non-interactively and exits when done ([CLI reference](https://code.claude.com/docs/en/cli-reference)). Output goes to stdout.

Claude accepts piped stdin as context:

```bash
git diff main --name-only | claude -p "review these changed files for security issues"
```

You do not need extra prompt engineering. The piped content arrives before Claude processes the prompt.

## Capping agentic steps

Without a turn limit, an agentic run can loop indefinitely on ambiguous tasks. `--max-turns <N>` sets a hard ceiling on reasoning steps and exits with an error when reached ([CLI reference](https://code.claude.com/docs/en/cli-reference)):

```bash
claude -p "run the test suite and fix any failures" --max-turns 5
```

`--max-turns` is only available in print mode. There is no default — without it, there is no limit.

## Machine-readable output

`--output-format json` wraps the response for downstream script consumption ([CLI reference](https://code.claude.com/docs/en/cli-reference)):

```bash
result=$(claude -p "summarize open issues" --output-format json)
```

| Format | Use case |
|---|---|
| `text` (default) | Terminal output |
| `json` | Script consumption |
| `stream-json` | Streaming event processing |

## GitHub Actions

The `anthropics/claude-code-action@v1` action runs Claude in GitHub Actions ([docs](https://code.claude.com/docs/en/github-actions)). The `claude_args` parameter passes any CLI flag through:

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: "/review"
    claude_args: "--max-turns 5"
```

Store the API key as a repository secret named `ANTHROPIC_API_KEY`. Install the Claude GitHub App via `/install-github-app` or manually from [github.com/apps/claude](https://github.com/apps/claude) to enable PR comments and commits ([docs](https://code.claude.com/docs/en/github-actions#setup)).

## Permissions in non-interactive mode

In a `-p` run with no permission host, outside `dontAsk` mode, a call that would prompt is denied unless something approves it. A `PermissionRequest` hook can be that approver ([hooks guide](https://code.claude.com/docs/en/hooks-guide#limitations)). For a fixed policy, `PreToolUse` hooks or `--allowedTools` stay simpler:

```bash
claude -p "run lint and fix errors" \
  --allowedTools "Bash(bun run lint *)" "Edit" "Read"
```

Two purpose-built permission modes serve headless runs. Prefer them over `--dangerously-skip-permissions` for most CI work ([permission modes docs](https://code.claude.com/docs/en/permission-modes)):

- `--permission-mode dontAsk` — explicitly labeled "Locked-down CI and scripts". Auto-denies any tool call that would otherwise prompt; only actions matching `permissions.allow` and read-only Bash commands execute. Use when you can enumerate every tool the run needs up front. In Agent SDK apps and Claude Code GitHub Actions on 2.1.347 or later, [read-only Bash commands with shell syntax](../tools/claude/shell-syntax-read-only-bash-approval.md) need the app's permission or a `Bash` allow rule ([changelog](https://code.claude.com/docs/en/changelog#2-1-347)).
- `--permission-mode auto` — requires v2.1.83+. A server-side classifier evaluates each tool call before execution, blocking destructive patterns automatically. Anthropic's official guidance is "For background safety checks without prompts, use auto mode instead" of `bypassPermissions`. See [Claude Code auto mode](../tools/claude/auto-mode.md) for the full classifier rules.

`--dangerously-skip-permissions` disables all prompts and safety checks ([CLI reference](https://code.claude.com/docs/en/cli-reference)). Reserve it for ephemeral, isolated runners where unintended writes have bounded [blast radius](../security/blast-radius-containment.md) — not as a default for CI.

## Cost control

Three flags limit spend in automated contexts ([CLI reference](https://code.claude.com/docs/en/cli-reference)):

| Flag | Effect |
|---|---|
| `--max-turns <N>` | Caps reasoning steps; exits with error at limit |
| `--max-budget-usd <amount>` | Stops at a dollar ceiling (print mode only) |
| `--model <alias>` | `sonnet` is lower cost than `opus` |

Set workflow-level timeouts in GitHub Actions as a second layer against hung jobs.

## When this backfires

Headless Claude in CI is not a free improvement — it shifts work from humans to a pipeline that runs without review. Gated interactive sessions beat print mode under these conditions:

- Ambiguous or exploratory tasks — `--max-turns` cuts off mid-solution when the task underspecifies the goal; the run exits non-zero but the partial work still costs budget. Interactive sessions let a human redirect before the spend accumulates.
- Auto-merged output — when the workflow commits or merges without review, low-quality patches ship silently. Every PR carries noise that downstream reviewers learn to ignore, eroding review discipline across the repo.
- Rate-limit regressions on the underlying plan — token consumption on Claude Code plans has spiked in past updates ([The New Stack, March 2026](https://thenewstack.io/claude-code-usage-limits/)); `--max-budget-usd` caps API-billed spend but does not protect subscription-based runners from session exhaustion.
- Policies with no approver — in a `-p` run outside `dontAsk` mode with neither a `--permission-prompt-tool` nor a `canUseTool` callback, a call that would prompt is denied unless something approves it, such as a `PermissionRequest` hook ([hooks reference](https://code.claude.com/docs/en/hooks#permissionrequest)). No human sees the prompt, so a policy that relied on interactive approval must name an approver or enumerate its tools up front.

For sensitive operations in headless mode, combine the [deferred permission pattern](../patterns/agent-design/deferred-permission-pattern.md) with `PreToolUse` hooks so the pipeline can pause for out-of-band approval instead of denying or auto-allowing.

## Example

A GitHub Actions workflow that runs Claude on every pull request to review changed files, capped at 5 turns and $1.00 spend:

```yaml
name: claude-pr-review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "Review the PR diff for bugs, security issues, and style violations. Summarize findings as PR comments."
          claude_args: "--max-turns 5 --max-budget-usd 1.00 --model sonnet"
```

This workflow combines `--max-turns`, `--max-budget-usd`, and `timeout-minutes` for three layers of cost and runtime protection.

## Key Takeaways

- `claude -p "<prompt>"` runs non-interactively; piped stdin is available as context before the prompt
- `--max-turns <N>` sets a hard ceiling on agentic steps with no default limit in print mode
- `--output-format json` makes responses machine-readable for downstream consumption
- In a `-p` run with no permission host, outside `dontAsk` mode, a call that would prompt is denied unless something approves it, such as a `PermissionRequest` hook; `PreToolUse` hooks or `--allowedTools` suit a fixed policy
- `--dangerously-skip-permissions` is appropriate only in isolated, ephemeral environments
- `anthropics/claude-code-action@v1` wraps this for GitHub Actions with `claude_args` passthrough

## Related

- [Claude Code `--bare` Flag](../tools/claude/bare-mode.md)
- [PostToolUse Hooks: Automatic Formatting and Linting After Every File Edit](../tools/claude/posttooluse-auto-formatting.md)
- [Hook Catalog: Guardrails, Sandboxing, and CLI Enforcement](../tool-engineering/hook-catalog.md)
- [Worktree Isolation for Parallel Agent Sessions](worktree-isolation.md)
- [Parallel Agent Sessions](parallel-agent-sessions.md)
- [Continuous AI: Agentic CI/CD Pipelines](continuous-ai-agentic-cicd.md)
- [Agent Environment Bootstrapping](agent-environment-bootstrapping.md)
- [Bounding a Headless Codex Run Without a Turn Cap](headless-codex-bounding.md)
