---
title: "Claude Code --bare Flag"
description: "--bare speeds up scripted calls by skipping hooks and automatic context discovery. Claude Code still reads settings files and applies permission rules."
aliases:
  - "claude bare mode"
  - "claude --bare flag"
  - "headless CI agent mode"
tags:
  - claude
  - workflows
  - github-actions
  - automation
applies_to: "claude-code@2.x"
last_reviewed: 2027-01-01
status: current
---

# Claude Code `--bare` Flag

> Use `--bare` to skip hooks and automatic context discovery. [Settings and permission rules](https://code.claude.com/docs/en/headless) still apply.

Canonical web edition: https://agentpatterns.ai/tools/claude/bare-mode/ · CC BY 4.0

Anthropic added `--bare` in [v2.1.81 on March 20, 2026](https://code.claude.com/docs/en/changelog). It [recommends the flag](https://code.claude.com/docs/en/headless) for scripts and SDK calls that can run without hooks. Anthropic plans to make bare mode the default for `-p` in a future release.

## What `--bare` skips

By default, [`claude -p` discovers user and project context](https://code.claude.com/docs/en/headless) much like an interactive session. In CI, it can run project hooks and [connect to `.mcp.json` servers without asking for approval](https://code.claude.com/docs/en/permissions).

In bare mode, Claude Code still reads settings files and applies their [permission rules](https://code.claude.com/docs/en/headless). The project's [`env` block and helpers such as `awsAuthRefresh`](https://code.claude.com/docs/en/permissions) still apply.

| Skipped | Why it matters |
|---------|---------------|
| Hooks (`~/.claude`, project) | [User and project hooks](https://code.claude.com/docs/en/headless) stay off |
| Automatic MCP connections | Claude skips [servers in `.mcp.json`](https://code.claude.com/docs/en/headless) |
| [Skill discovery](https://code.claude.com/docs/en/changelog) and [plugin sync](https://code.claude.com/docs/en/plugins/loading) | For each directory you pass with [`--add-dir`](https://code.claude.com/docs/en/cli-reference), Claude loads skills from `.claude/skills/`. It skips that directory's `.claude/commands/` and `.claude/agents/`. |
| [Auto memory](https://code.claude.com/docs/en/memory) | Claude skips auto memory. Its [default directory](https://code.claude.com/docs/en/claude-directory) is `~/.claude/projects/<project>/memory/`. |
| CLAUDE.md discovery | Project instructions don't load automatically |

Claude keeps [Bash, file read, and file edit tools](https://code.claude.com/docs/en/headless). [Settings files](https://code.claude.com/docs/en/cli-reference) can supply values you omit on the command line.

## Authentication

Bare mode [disables OAuth and keychain authentication](https://code.claude.com/docs/en/changelog). Use one of these [authentication methods](https://code.claude.com/docs/en/headless).

- `ANTHROPIC_API_KEY` environment variable
- An `apiKeyHelper` in the JSON passed to `--settings`
- Provider credentials for Bedrock, Vertex, or Foundry (standard provider auth applies)

Bare mode [ignores your saved login and `CLAUDE_CODE_OAUTH_TOKEN`](https://code.claude.com/docs/en/headless).

## Adding context back selectively

Use [these flags](https://code.claude.com/docs/en/headless) to add context alongside your [existing settings](https://code.claude.com/docs/en/cli-reference).

| To add | Flag |
|--------|------|
| System prompt additions | `--append-system-prompt`, `--append-system-prompt-file` |
| Settings file | `--settings <file-or-json>` |
| MCP servers | `--mcp-config <file-or-json>` |
| Custom agents | `--agents <json>` |
| Plugin directory | `--plugin-dir <path>` |

## Performance

The [v2.1.83 changelog](https://code.claude.com/docs/en/changelog) reports that `--bare -p` reached the API request about 14% faster. It gives no comparison with standard `-p`. Measure both commands in your pipeline.

[`--bare` sets `CLAUDE_CODE_SIMPLE`](https://code.claude.com/docs/en/cli-reference). You can also set [`CLAUDE_CODE_SIMPLE=1`](https://code.claude.com/docs/en/env-vars) to enable bare mode.

## When this backfires

You can [add some context with flags](https://code.claude.com/docs/en/headless). Hooks stay off, even if you [pass them with `--settings`](https://code.claude.com/docs/en/best-practices).

- If CI needs project hooks, omit `--bare`. [Plugin hooks and Agent SDK hook callbacks](https://code.claude.com/docs/en/headless) also stay off in bare mode. Claude skips `.mcp.json` and automatic skill discovery. Use [`--mcp-config` for servers and `--plugin-dir` for a plugin](https://code.claude.com/docs/en/headless). For skills, pass [`--add-dir`](https://code.claude.com/docs/en/cli-reference) to load another directory's `.claude/skills/`.
- In bare mode, Claude [skips CLAUDE.md by default](https://code.claude.com/docs/en/glossary). If your task depends on naming rules or test commands in [CLAUDE.md](https://code.claude.com/docs/en/memory), pass the file with [`--append-system-prompt-file`](https://code.claude.com/docs/en/cli-reference).
- If you already use `ANTHROPIC_API_KEY` and a locked-down `settings.json`, measure startup time with and without `--bare` before changing your script.

## Example

This [GitHub Actions](https://code.claude.com/docs/en/github-actions) example assumes the runner has [`claude`](https://code.claude.com/docs/en/setup) and `jq` on its path. The checkout must include `origin/main`.

```yaml
name: security-review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4

      - name: Run security review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          git diff origin/main --name-only | \
            claude --bare -p "Review the listed files for security issues. Output findings as a markdown list." \
              --tools "Read" --allowedTools "Read" \
              --max-turns 5 \
              --output-format json | jq -r '.result'
```

[`--bare` skips project hooks and automatic MCP connections](https://code.claude.com/docs/en/headless). [Project settings](https://code.claude.com/docs/en/permissions) can still affect the review.

[`--tools "Read"`](https://code.claude.com/docs/en/cli-reference) limits the built-in tools to Read. It does not filter MCP tools. [`--allowedTools "Read"`](https://code.claude.com/docs/en/headless) pre-approves eligible reads. [`--max-turns 5`](https://code.claude.com/docs/en/cli-reference) caps the run at five turns.

## Key Takeaways

- [Bare mode](https://code.claude.com/docs/en/glossary) skips hooks, custom commands, subagents, automatic MCP connections, auto memory, and CLAUDE.md discovery. [Settings and permission rules](https://code.claude.com/docs/en/headless) still apply. Skills from [`--add-dir`](https://code.claude.com/docs/en/cli-reference) can still load.
- Authentication requires `ANTHROPIC_API_KEY` or equivalent; OAuth and keychain are disabled
- Compare `--bare -p` with standard `-p` locally. The [v2.1.83 changelog](https://code.claude.com/docs/en/changelog) reports that `--bare -p` reached the API request about 14% faster but gives no comparison with standard `-p`.
- Use [`--settings` for settings and `--mcp-config` for MCP servers](https://code.claude.com/docs/en/headless). Neither [settings](https://code.claude.com/docs/en/best-practices) nor a plugin can turn hooks back on in bare mode.
- [Anthropic recommends `--bare`](https://code.claude.com/docs/en/headless) for scripted calls that need no hooks. It plans to make bare mode the default for `-p` in a future release.

## Related

- [Headless Claude in CI](../../workflows/headless-claude-ci.md)
- [Feature Flags & Environment Variables](feature-flags.md)
- [Hooks & Lifecycle](hooks-lifecycle.md)
- [Extension Points: When to Use What](extension-points.md)
- [Claude Agent SDK](agent-sdk.md)
