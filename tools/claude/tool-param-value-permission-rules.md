---
title: "Restrict Claude Code Tool Calls by Argument (Parameter-Level Permission Rules)"
description: "Claude Code Tool(param:value) deny and ask rules, like Agent(model:opus), match one parameter on built-in tools and, per the v2.1.352 changelog, MCP tools."
tags:
  - claude
  - security
  - agent-design
aliases:
  - Tool(param:value) syntax
  - parameter-level permission rules
  - Agent(model:opus) rule
  - MCP parameter permission rules
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-20
status: current
---

# Restrict Claude Code Tool Calls by Argument (Parameter-Level Permission Rules)

> A Claude Code parameter-level permission rule denies or prompts on one tool argument and leaves the tool available.

Canonical web edition: https://agentpatterns.ai/tools/claude/tool-param-value-permission-rules/ · CC BY 4.0

Claude Code v2.1.178 (June 15, 2026) [added `Tool(param:value)`](https://code.claude.com/docs/en/changelog#2-1-178) with `*` wildcards for input parameters, such as `Agent(model:opus)` to block Opus subagents. The changelog dates settings-file support for [MCP tools](#mcp-tool-parameters) to v2.1.352.

## `Tool(param:value)` syntax and matching

On built-in tools, a rule names a [top-level input parameter and a value](https://code.claude.com/docs/en/permissions#match-by-input-parameter):

| Rule                           | Matches                                      |
|--------------------------------|----------------------------------------------|
| `Agent(model:opus)`            | Agent calls that request the Opus model tier |
| `Agent(isolation:worktree)`    | Agent calls that request a git worktree      |
| `Bash(run_in_background:true)` | Bash calls that run in the background        |

Limits:

- The parameter must be a direct field of the tool's input. Fields nested inside an object or array are not matchable.
- Each rule names one parameter. To gate both `model` and `isolation`, write two rules.
- `*` matches any sequence of characters, so `Agent(isolation:*)` matches any explicit `isolation` value. Without `*` the match is exact.
- A parameter the model omits is never matched. `Agent(model:*)` does not match a call that leaves `model` unset.
- The value is compared with the literal input Claude sends, before normalization. `Agent(model:opus)` matches the alias `opus` but not a full model ID. A `Skill(skill:<name>)` deny rule is different: it matches the skill under any of its names.
- Whitespace around the colon is ignored.

To see what Claude sends, [run `claude -p`](https://code.claude.com/docs/en/permissions#check-the-parameters-claude-sends) with `--output-format stream-json --verbose` and read the `input` of the `tool_use` block.

## Deny and ask only

Parameter matching applies to deny and ask rules. Allow rules keep each tool's own specifier syntax. The [documented reason](https://code.claude.com/docs/en/permissions#match-by-input-parameter): *"An allow rule for one parameter value wouldn't establish that the call is safe overall"*.

The usual [precedence](https://code.claude.com/docs/en/permissions#manage-permissions) applies: deny, then ask, then allow, and the first match wins. So a parameter deny beats an allow rule, and a parameter ask still prompts past a more specific one.

## MCP tool parameters

The form is `mcp__<server>__<tool>(param:value)`. The [2.1.352 changelog](https://code.claude.com/docs/en/changelog#2-1-352) (December 17, 2026) reads: *"Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`"*.

The two official pages disagree. Read on December 20, 2026, the [permissions reference](https://code.claude.com/docs/en/permissions#match-by-input-parameter) still says: *"When Claude Code loads a settings file, it skips any `mcp__` rule that has parentheses."* It tells you to pass the deny rule with `--disallowedTools` instead. Treat the settings form as needing v2.1.352 or later, and run `claude doctor`, where the reference says skipped rules are listed.

Take parameter names from the server you run, not from an example. On [GitHub's MCP server](https://github.com/github/github-mcp-server), `create_pull_request` takes `owner` and `repo` as separate required strings. There, `repo:acme*` tests the repository name. To stop pull requests to the `acme` owner, match `owner`.

Check three more things:

- Write the server name [as it appears in tool names](https://code.claude.com/docs/en/permissions#mcp). A plugin's server takes the form `mcp__plugin_<plugin>_<server>__<tool>`.
- A misspelled tool name draws no startup warning. The [typo check](https://code.claude.com/docs/en/permissions#tool-name-wildcards) skips names containing `_`, and every `mcp__` name has one.
- A rule covers one tool. GitHub's server also has `push_files` and `merge_pull_request`, which need their own rules.

What the same string does depends on where you put it:

| Where you put `mcp__github__create_pull_request(owner:acme)` | Effect |
|---|---|
| `--disallowedTools` | [Denies matching calls](https://code.claude.com/docs/en/permissions#match-by-input-parameter) |
| An allow rule | [Matches no call](https://code.claude.com/docs/en/permissions#mcp) |
| A subagent's `disallowedTools` | [Removes the whole tool](https://code.claude.com/docs/en/sub-agents#restrict-which-tools-a-subagent-can-use) from that subagent |
| A hook's `if` field | [Not a supported pattern](https://code.claude.com/docs/en/hooks-guide#filter-by-tool-name-and-arguments-with-the-if-field): use the bare tool name and check the input in your script |

Neither page says whether the limits above hold for an MCP rule in a settings file. Do not count on one to catch a call that omits the field or nests it.

A rule also cannot say "only this owner". [MCP allow rules take no specifier](https://code.claude.com/docs/en/permissions#mcp), and a deny rule beats any allow rule. For an allowlist, check the input in a PreToolUse hook. Limit the server's credential too: GitHub's server README advises you to [grant only necessary permissions](https://github.com/github/github-mcp-server).

## Fields you cannot match

A tool's primary content field is off limits. Claude Code [ignores such a rule and warns at startup](https://code.claude.com/docs/en/permissions#match-by-input-parameter), because a rule like `Bash(command:rm *)` would be bypassable by a compound command. Use the tool's own specifier, and note that file [path rules work only as `Read` or `Edit`](https://code.claude.com/docs/en/permissions#path-rules-that-never-match):

| Tool             | Excluded parameter | Use this instead        |
|------------------|--------------------|-------------------------|
| Bash, PowerShell | `command`          | A command specifier, such as `Bash(rm *)` |
| Read             | `file_path`        | `Read(./path)`          |
| Edit, Write      | `file_path`        | `Edit(./path)`          |
| Grep, Glob       | `path`             | `Read(./path)`          |
| NotebookEdit     | `notebook_path`    | `Edit(./path)`          |
| WebFetch         | `url`              | `WebFetch(domain:host)` |

## Why it works

[Claude Code enforces permission rules, not the model](https://code.claude.com/docs/en/permissions#manage-permissions), so instructions in a prompt or `CLAUDE.md` do not change them. A PreToolUse hook that returns `"allow"` [does not override them](https://code.claude.com/docs/en/permissions#extend-permissions-with-hooks): a matching deny still blocks, and a matching ask still prompts. Because these rules only deny or prompt, they narrow what a tool may do and never widen it.

## When this backfires

- The model omits the parameter, or the risky setting sits inside an object or array. A PreToolUse hook that reads the input, or a deny on the whole tool, covers both.
- The value comes from somewhere else. `Agent(model:opus)` reads the call's `model` parameter, so a subagent definition or [inheritance can still pick Opus](https://code.claude.com/docs/en/sub-agents#choose-a-model). To hold subagents to one model, set [`CLAUDE_CODE_SUBAGENT_MODEL` and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`](https://code.claude.com/docs/en/sub-agents#run-every-subagent-on-one-model) (v2.1.257 or later; the reference lists exceptions).

## Example

A project's `.claude/settings.json`, with GitHub's MCP server registered as `github`:

```json
{
  "permissions": {
    "deny": [
      "Agent(model:opus)",
      "mcp__github__create_pull_request(owner:acme)"
    ],
    "ask": [
      "Agent(isolation:worktree)"
    ]
  }
}
```

| Call | Outcome |
|---|---|
| Agent with `model: opus` and `isolation: worktree` | Denied, because deny is checked first |
| Agent with `isolation: worktree` only | Prompts |
| Agent with neither parameter | No parameter rule matches |
| `create_pull_request` with `owner: acme` | Denied on v2.1.352 or later, per the changelog |
| `create_pull_request` with `owner: acme-labs` | No match, if the reference's exact-match rule applies to a settings file |
| `push_files` with `owner: acme` | No match: a different tool |

## Key Takeaways

- After you add an MCP parameter rule, run `claude doctor`, then make one call that should be refused.
- Treat the rule as a blocklist on one tool, and put the outer limit in the server's credential.
- Do not count `Agent(model:opus)` as a cost ceiling. Force the subagent model instead.

## Related

- [Hard-Deny Classifier Rule](hard-deny-classifier-rule.md) — Unconditional block layer inside auto mode's classifier, complementary to deterministic parameter-level rules
- [Skill disallowed-tools Frontmatter](skill-disallowed-tools.md) — Removing tools from the model while a skill is active
- [Sub-Agents](sub-agents.md) — The Agent tool's `model` and `isolation` parameters, the ones these rules read
- [Managed Settings Drop-In Directory](managed-settings-drop-in.md) — Splitting organization policy into `managed-settings.d/` fragments
- [Classifier-Gated Auto-Permission](../../patterns/agent-design/classifier-gated-auto-permission.md) — Per-call classification by a model, distinct from the deterministic rule layer
