---
title: "Claude Code User Instructions When CLAUDE_CONFIG_DIR Is Set"
description: "With CLAUDE_CONFIG_DIR set, ~/.claude instruction files can stop loading from Claude Code 2.1.347. Which files are yours, how to check, how to restore them."
tags:
  - claude
  - instructions
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-19
status: current
---

# Claude Code User Instructions When CLAUDE_CONFIG_DIR Is Set

> With `CLAUDE_CONFIG_DIR` set, Claude Code reads user instructions from that directory, and from v2.1.347 `~/.claude` instruction files can stop loading.

Canonical web edition: https://agentpatterns.ai/tools/claude/config-dir-user-instructions/ · CC BY 4.0

The changelog for Claude Code 2.1.347 (December 14, 2026) lists a breaking change: when the variable is set, "~/.claude instructions stop loading" ([2.1.347 entry](https://code.claude.com/docs/en/changelog#2-1-347)). The memory docs hedge it: instruction files there "can stop loading in v2.1.347 or later" ([memory troubleshooting](https://code.claude.com/docs/en/memory#claude-isn%E2%80%99t-following-my-claude-md)). Because the two differ, check what your own session loads.

## Which files are yours

| Scope | Variable unset | Variable set |
|---|---|---|
| User instructions | `~/.claude/CLAUDE.md` | `$CLAUDE_CONFIG_DIR/CLAUDE.md` |
| User rules | `~/.claude/rules/` | `$CLAUDE_CONFIG_DIR/rules/` |

The memory docs give both rows, in the [scope table](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files) and under [user-level rules](https://code.claude.com/docs/en/memory#user-level-rules). A relocated session still reads user-level instructions from its config directory.

## Check what loaded

Start a session from the directory your work or job starts in, then use these:

- Run `/context all` and read the list under Memory files to see whether your `CLAUDE.md` and rules are present ([debug your configuration](https://code.claude.com/docs/en/debug-your-config#see-what-loaded-into-context)). Rules with `paths` frontmatter load when matching files are opened, so one can be missing at launch ([rules](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/)).
- Do not rely on `/memory` for this. Its list includes user and project `CLAUDE.md` entries "for files that don't exist yet" ([memory docs](https://code.claude.com/docs/en/memory#view-and-edit-with-/memory)).
- Watch for the notice. The [error reference](https://code.claude.com/docs/en/errors#find-your-error) lists "~/.claude/CLAUDE.md no longer loads" and a longer form that names `~/.claude/rules` too. The VS Code extension added a one-time notice in 2.1.349 ([changelog](https://code.claude.com/docs/en/changelog#2-1-349)).

For headless runs, log each load with an [`InstructionsLoaded` hook](https://code.claude.com/docs/en/hooks#instructionsloaded). It fires when a `CLAUDE.md` or `.claude/rules/*.md` file enters context, and receives `file_path`, `memory_type` and `load_reason`. It runs asynchronously and cannot block, so it records loads and gates nothing. The command below needs `jq`. Add the hook to `$CLAUDE_CONFIG_DIR/settings.json`, since [settings live under that directory](https://code.claude.com/docs/en/env-vars#variables):

```json
{
  "hooks": {
    "InstructionsLoaded": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq -c '{memory_type, load_reason, file_path}' >> \"$HOME/instructions-loaded.jsonl\""
          }
        ]
      }
    ]
  }
}
```

## Example

To keep your existing files, the [changelog](https://code.claude.com/docs/en/changelog#2-1-347) says to import `~/.claude/CLAUDE.md` from the new directory's `CLAUDE.md` and link its `rules` to `~/.claude/rules`. In a POSIX shell:

```bash
printf '\n@~/.claude/CLAUDE.md\n' >> "$CLAUDE_CONFIG_DIR/CLAUDE.md"
[ -e "$CLAUDE_CONFIG_DIR/rules" ] || ln -s ~/.claude/rules "$CLAUDE_CONFIG_DIR/rules"
```

The second line does nothing if the config directory already has a `rules` folder. In that case, decide which of the two folders you keep. Then check the loaded list again.

## Why it works

The variable changes which directory holds your user-scope files, so files left in `~/.claude` can need a route back from the new one. Claude Code expands an `@path` import and loads it alongside the `CLAUDE.md` that references it. Except in Cowork sessions on your desktop, user-scope files load their imports without the external-import approval dialog ([import docs](https://code.claude.com/docs/en/memory#import-additional-files)).

The import names only `CLAUDE.md`. Rules take a separate step, a symlink "to keep your rules" ([error reference](https://code.claude.com/docs/en/errors#find-your-error)). Claude Code reads your user-level rules from the config directory's `rules/` folder, so the link points that folder at your old files ([user-level rules](https://code.claude.com/docs/en/memory#user-level-rules)).

## When this backfires

Leave `~/.claude` out when the relocation is meant to separate profiles:

- Second accounts. The [environment variable reference](https://code.claude.com/docs/en/env-vars#variables) suggests the variable for running multiple accounts side by side. The import hands your default profile's instructions to the other account.
- Tenant and CI runs. The import and link make behavior depend on files on the host, outside the repository. Put what the job needs in its config directory or in the repository.
- Profiles that should diverge. A linked `rules` folder is one folder, so an edit from either profile changes both.

Relocation is also not full isolation. Managed policy and project instructions are separate scopes with their own paths ([scope table](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files)), and project files load from the working directory and above it ([load order](https://code.claude.com/docs/en/memory#how-claude-md-files-load)).

## Key Takeaways

- After an upgrade, read the loaded file list in each relocated profile or job before you change any files.
- After restoring, check rules separately from `CLAUDE.md`. Each comes back by its own step.
- For a separate account or tenant, write the config directory's own files instead of pointing back.

## Related

- [Hierarchical CLAUDE.md: Structuring Context Files at Multiple Levels](../../instructions/hierarchical-claude-md.md) — the scopes around the user file
- [@import Composition Pattern for Instruction Files](../../instructions/import-composition-pattern.md) — the import syntax used to restore the file
- [Multi-Tenant Isolation Knobs for Shared-Container Agent SDK Hosting](../../security/multi-tenant-isolation-knobs-agent-sdk.md) — separating tenants beyond the config directory
- [Claude Code `--bare` Flag](bare-mode.md) — headless runs that skip local config discovery
