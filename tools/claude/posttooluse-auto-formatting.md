---
applies_to: "claude-code@2.x"
title: "PostToolUse Hooks: Automatic Formatting and Linting"
description: "Configure a PostToolUse hook to run formatters automatically after every file Claude writes, removing the round-trip cost of prompting Claude to fix style."
tags:
  - claude
  - tool-engineering
  - hooks
last_reviewed: 2026-06-13
---

# PostToolUse Hooks: Automatic Formatting and Linting After Every File Edit

> A `PostToolUse` hook runs formatting and linting automatically after every file Claude edits, removing the round-trip cost of prompting for style fixes.

Canonical web edition: https://agentpatterns.ai/tools/claude/posttooluse-auto-formatting/ · CC BY 4.0

## The problem

Claude does not automatically reformat files to match project style after writing them. The usual responses:

- Prompt Claude to run the formatter after each edit — burns tokens on a predictable, mechanical task
- Run formatters manually — easy to forget, breaks flow
- Accept inconsistent formatting in agent-produced code — creates noise in diffs and review

All three are worse than moving enforcement to the infrastructure layer. A `PostToolUse` hook runs the formatter once after every file write, whether Claude or a human made the edit.

## How PostToolUse hooks work

[`PostToolUse`](https://code.claude.com/docs/en/hooks) fires after a tool call succeeds. For file-editing tools (`Edit`, `Write`, `NotebookEdit`), Claude Code passes a JSON object on stdin that includes `tool_input.file_path` — the path to the file just written.

The hook extracts that path and passes it to the formatter:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

The `"Edit|Write"` matcher is a regex limiting the hook to file-editing tools. Without it, the hook fires on every tool call including `Bash`, `Read`, and `Glob`.

## Composing multiple quality checks

Multiple hooks on the same event [fire in parallel](https://code.claude.com/docs/en/hooks#hook-lifecycle). If you need a specific sequence — formatter first, then linter — chain them in a single command:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(jq -r '.tool_input.file_path') && npx prettier --write \"$FILE\" && npx eslint --fix \"$FILE\""
          }
        ]
      }
    ]
  }
}
```

For language-specific formatting, use file extension matching in the command rather than in the matcher (the matcher filters on tool name, not file path):

```bash
#!/bin/bash
# .claude/hooks/format-by-type.sh
FILE=$(jq -r '.tool_input.file_path')

case "$FILE" in
  *.py)  black "$FILE" ;;
  *.ts|*.tsx|*.js|*.jsx)  npx prettier --write "$FILE" ;;
  *.go)  gofmt -w "$FILE" ;;
  *.rs)  rustfmt "$FILE" ;;
esac
```

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-by-type.sh"
          }
        ]
      }
    ]
  }
}
```

Use `$CLAUDE_PROJECT_DIR` to reference hook scripts by absolute path, regardless of the working directory when the hook fires ([docs](https://code.claude.com/docs/en/hooks#reference-scripts-by-path)).

## Async formatting for long-running formatters

By default, `PostToolUse` hooks [block the agent loop until the command completes](https://code.claude.com/docs/en/hooks#run-hooks-in-the-background) — up to a default timeout of 600 seconds for `command` hooks, [per the hooks reference](https://code.claude.com/docs/en/hooks). For formatters that take more than a few seconds, set `"async": true` to run the formatter in the background without blocking Claude's next step:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-by-type.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

For most formatters (`black`, `prettier`, `gofmt`) the blocking default is appropriate — they run in milliseconds and the agent benefits from seeing the result before continuing.

## Hook configuration location

Add the hook to `.claude/settings.json` in the project root to share it with the team via version control. The hook then applies to every contributor's Claude Code session, not just yours:

| Location | Scope | Shareable |
|---|---|---|
| `~/.claude/settings.json` | All projects | No |
| `.claude/settings.json` | Single project | Yes — commit to repo |
| `.claude/settings.local.json` | Single project | No — gitignored |

Project-level hooks make formatting automatic for all team members without any per-user setup ([docs](https://code.claude.com/docs/en/hooks#hook-locations)).

## PostToolUse vs PreToolUse for formatting

`PostToolUse` is the correct event for formatting — the file must exist before a formatter can run. `PreToolUse` on the same tools fires before the write and cannot access the file content.

`PostToolUse` hooks also cannot block the tool call (the file is already written). They are side-effect hooks, not gates. To block writes to specific files, use [`PreToolUse` with a file path check](https://code.claude.com/docs/en/hooks#pretooluse) instead.

## When this backfires

Auto-formatting on every write is not universally correct. Prefer manual invocation, a pre-commit hook, or CI-side formatting when any of the following holds:

- Formatter and linter disagree. Running a formatter and a fix-on-save linter (for example, `prettier` and an `eslint` config with stylistic rules) in the same hook can produce oscillating edits where each tool reverses the other's output. Community implementations of Claude Code auto-format hooks sequence or fall back between formatters for this reason — for example, [`claude-format-hook`](https://github.com/ryanlewis/claude-format-hook) tries Biome first and falls back to Prettier rather than running both. [Biome's own benchmark](https://biomejs.dev/) reports formatting 171,127 lines across 2,104 files about 35 times faster than Prettier, at 97% output compatibility — close enough that the fallback rarely produces a visibly different result.
- The formatter is slow or network-bound. A multi-second formatter run synchronously on every `Edit` turns small iterative changes into slow operations. Setting `"async": true` avoids blocking but loses in-loop formatter errors.
- Generated or intentionally non-standard files. Vendored code, fixtures, or diff-style snapshots may be checked in unformatted on purpose. A blanket `Edit|Write` matcher rewrites them and adds noise. Scope the matcher narrowly or guard the command with a path allow-list.
- Partial edits where the surrounding file is broken. Formatters that need syntactically valid input (for example, `gofmt`, `rustfmt`) fail loudly after every mid-refactor edit, polluting the transcript and triggering Claude to "fix" errors that are not real.
- Team already enforces format at commit time. If a pre-commit hook or CI job already blocks unformatted code, the `PostToolUse` hook is redundant work that runs on every edit instead of once per commit.

## Key Takeaways

- `PostToolUse` with an `"Edit|Write"` matcher fires after every file write and receives `tool_input.file_path` on stdin
- Extract the path with `jq -r '.tool_input.file_path'` and pass it to the formatter directly — no glob scan needed
- Chain formatter and linter in one command to enforce ordering; parallel handlers fire concurrently
- Use a script with file-extension dispatch for multi-language projects
- Commit the hook to `.claude/settings.json` to share it across the team with no per-user configuration
- Set `"async": true` only for formatters that are slow enough to noticeably block the agent loop

## Related

- [Hook Catalog: Guardrails, Sandboxing, and CLI Enforcement](../../tool-engineering/hook-catalog.md)
- [Hooks for Enforcement vs Prompts for Guidance](../../instructions/hooks-vs-prompts.md)
- [Architecting a Central Repo for Shared Agent Standards](../../workflows/central-repo-shared-agent-standards.md)
- [Hooks and Lifecycle Events](../../tool-engineering/hooks-lifecycle-events.md) — the canonical home for the lifecycle model and `PostToolUse` event this pattern uses
- [PostToolUse Hooks After an Interrupted Turn in Claude Code](../../patterns/agent-design/posttooluse-hooks-after-interrupt.md) — a formatter hook that runs after a `Ctrl+Enter` interrupt is killed if still running at 10 seconds
