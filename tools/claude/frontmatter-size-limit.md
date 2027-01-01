---
title: "Claude Code 64 KB Frontmatter Limit for Skills and Agents"
description: "From Claude Code 2.1.340, project and plugin skills, commands and agents with over 64 KB of frontmatter do not load. How to check size and catch a missing one."
tags:
  - claude
  - skills
  - instructions
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-12
status: current
---

# Claude Code 64 KB Frontmatter Limit for Skills and Agents

> From Claude Code 2.1.340, project and plugin skills, commands and agents with over 64 KB of frontmatter do not load.

Canonical web edition: https://agentpatterns.ai/tools/claude/frontmatter-size-limit/ · CC BY 4.0

This limit matters when a script generates your frontmatter, or when examples and lists pile up in it. The skill listing is no reason to write that much. By default, Claude Code truncates a skill's combined `description` and `when_to_use` text there at 1,536 characters ([skills](https://code.claude.com/docs/en/skills#frontmatter-reference)).

## What changed in 2.1.340

The changelog entry for 2.1.340, dated December 8, 2026, reads: "Changed skills, commands, and agents from a project or plugin to not load if the frontmatter at the top of their file is over 64 KB; `/status` names the file" ([changelog](https://code.claude.com/docs/en/changelog#2-1-340)).

The entry leaves three things open:

- The reason for the limit.
- Whether it covers your user-level files under `~/.claude/`. The entry names project and plugin files.
- Whether 64 KB counts bytes or characters.

As fetched on December 12, 2026, the [skills](https://code.claude.com/docs/en/skills), [sub-agents](https://code.claude.com/docs/en/sub-agents), [headless](https://code.claude.com/docs/en/headless) and [plugin CLI](https://code.claude.com/docs/en/plugins/cli-reference) pages do not mention the limit.

## Oversized and malformed frontmatter fail differently

A skill whose YAML does not parse still loads its body. A project or plugin skill with oversized frontmatter does not load.

| Frontmatter fault | What happens | Source |
|---|---|---|
| Skill YAML does not parse | The body loads with empty metadata. `/skill-name` works, but Claude cannot match your `description` | [Skills](https://code.claude.com/docs/en/skills#skill-not-triggering) |
| Project or user agent YAML does not parse | Claude Code skips the file and writes the parse error to the debug log | [Sub-agents](https://code.claude.com/docs/en/sub-agents#subagent-files-claude-code-skips) |
| Plugin agent YAML does not parse | The agent loads under its file name | [Sub-agents](https://code.claude.com/docs/en/sub-agents#subagent-files-claude-code-skips) |
| Project or plugin skill, command or agent frontmatter is over 64 KB | The file does not load, and `/status` names it | [Changelog](https://code.claude.com/docs/en/changelog#2-1-340) |

## What a skipped file takes with it

A subagent can preload skills through its `skills` field. If a listed skill is missing or disabled, Claude Code skips it and logs a warning to the debug log ([sub-agents](https://code.claude.com/docs/en/sub-agents#preload-skills-into-subagents)). Expect the same for a skill that did not load, so the subagent starts without those instructions (inference).

Frontmatter can also declare hooks, such as the hooks that run only while a subagent is active ([sub-agents](https://code.claude.com/docs/en/sub-agents#hooks-in-subagent-frontmatter)). Do not count on a guard declared in a file that did not load (inference).

## Catch it before a session

Measure the frontmatter in CI. The script under [Example](#example) does that without starting Claude Code.

Run `claude plugin validate` as well. The docs offer it for finding skill and agent files whose frontmatter does not parse ([skills](https://code.claude.com/docs/en/skills#skill-not-triggering), [sub-agents](https://code.claude.com/docs/en/sub-agents#subagent-files-claude-code-skips)), and it returns an exit code a CI job can act on ([plugin CLI](https://code.claude.com/docs/en/plugins/cli-reference#plugin-validate)). Those pages do not say it applies the 64 KB limit. Run it on an oversized test file before you rely on it for that.

Point it at the right target ([plugin CLI](https://code.claude.com/docs/en/plugins/cli-reference#validate-a-directory)):

- It does not follow symlinks inside the directory you name.
- A plugin run does not check a `SKILL.md` at the plugin root.
- A marketplace run does not open the skill, agent or command files of plugins listed in other directories. Validate each plugin directory.

## When a required skill did not load

In an interactive session, open `/status`.

In a headless job, check names. The `system/init` event reports session metadata ([headless](https://code.claude.com/docs/en/headless)), and its type declares `skills`, `slash_commands` and `agents` string arrays ([Agent SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript#sdksystemmessage)). This command exits non-zero when the `deploy` skill is not listed:

```bash
claude -p "Reply with ok" --output-format stream-json --verbose |
  jq -e --arg need deploy \
    'select(.type == "system" and .subtype == "init") | .skills | index($need) != null'
```

Run it as a preflight and stop the job on failure, before the real task starts. Print the array once and copy names from it, because plugin skills are namespaced, as in `/plugin-name:skill-name` ([skills](https://code.claude.com/docs/en/skills)). Before you trust the gate, remove a required skill and confirm that the command fails.

The documented CI gate reads `plugins` and `plugin_errors` ([headless](https://code.claude.com/docs/en/headless)). An error entry can describe a plugin that loaded without one of its parts, such as its hooks file ([Agent SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript#sdksystemmessage)). The reference does not say an oversized skill, command or agent counts, so compare names.

Then shrink the frontmatter. Keep what Claude needs to choose and configure the component. Move examples and reference lists into the body or into [supporting files](https://code.claude.com/docs/en/skills#add-supporting-files).

## Why it works

Frontmatter is what tells Claude when to use a skill, and the `description` helps Claude decide when to load it ([skills](https://code.claude.com/docs/en/skills)). A file that does not load offers Claude neither, so do not expect Claude to tell you what is missing (inference). Both checks sit outside the model. The size script measures the one property the changelog names: how big the block at the top of the file is. The preflight compares what the session reports against a list you wrote down.

## When this backfires

- A small, hand-written library may never come near the limit. A custom size script is then code to maintain for a check that does not fire.
- If your version of `claude plugin validate` reports an oversized test file, the size script duplicates it.
- A required-name list goes stale. Rename a skill and good runs start failing.
- A preflight run costs an extra model request, and it only describes the version and configuration on that runner.
- The limit rests on a changelog line. Re-read the changelog when you upgrade, because the number or the scope can change.

## Example

This script reports each Markdown file whose frontmatter exceeds a byte budget and exits non-zero. The 16,384-byte default is a budget chosen for this page, well under the limit.

```sh
#!/bin/sh
LC_ALL=C find -L "$@" -type f -name '*.md' -exec awk -v max="${FRONTMATTER_BUDGET:-16384}" '
  FNR == 1 { inside = ($0 ~ /^---[ \t\r]*$/); size = 0; next }
  inside && /^---[ \t\r]*$/ {
    if (size > max) { printf "%s: %d bytes of frontmatter\n", FILENAME, size; bad = 1 }
    inside = 0
  }
  inside { size += length($0) + 1 }
  END { exit bad }
' {} +
```

Pass it `.claude` and each plugin directory. On a test tree with one skill padded to a 20,000-character `description`, `sh check-frontmatter-size.sh .claude` printed this and exited 1:

```text
.claude/skills/padded-test/SKILL.md: 20014 bytes of frontmatter
```

## Key Takeaways

- Treat frontmatter size as a build property. Set a budget well under 64 KB and fail CI on it.
- Test `claude plugin validate` against an oversized file before you drop your own size check.
- Headless jobs need a named list of required skills and agents, checked before the task runs.
- After an upgrade to 2.1.340 or later, open `/status` once in each repo that generates frontmatter.

## Related

- [Claude Code /status Diagnostics for Broken and Ignored Config](status-config-diagnostics.md)
- [Claude Code Sub-Agents for Delegating Complex Tasks](sub-agents.md)
- [SKILL.md Frontmatter Reference](../../tool-engineering/skill-frontmatter-reference.md)
- [Skill Authoring Patterns](../../tool-engineering/skill-authoring-patterns.md)
- [Silent Skill Substitution When Same-Job Skills Co-Install](../../patterns/anti-patterns/silent-skill-substitution.md)
