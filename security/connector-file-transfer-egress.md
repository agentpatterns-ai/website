---
title: "Connector File Transfer as an Egress Boundary"
term: "Connector File Transfer Egress"
description: "Claude Code asks before the first file it sends to each connector. Later files, Google Drive, Gmail and Microsoft 365 uploads can go without that prompt."
aliases:
  - first-use connector upload prompt
  - connector file upload controls
  - per-connector file approval
tags:
  - security
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-23
maturity: emerging
---

# Connector File Transfer as an Egress Boundary

> Claude Code asks before the first file upload from your computer to each connector, and skips Google Drive, Gmail and Microsoft 365.

Canonical web edition: https://agentpatterns.ai/security/connector-file-transfer-egress/ · CC BY 4.0

Treat the prompt as a first-use check on a destination. It appears "before the first file transfer from your computer to each connector other than Google Drive, Gmail, and Microsoft 365, even in auto or `bypassPermissions` mode" ([approve files sent to a connector](https://code.claude.com/docs/en/mcp#approve-files-sent-to-a-connector)). Other files can go without a prompt, as your permission mode and rules allow. The docs say this "includes files sent in later sessions on the same computer, and every upload to Google Drive, Gmail, and Microsoft 365" ([same section](https://code.claude.com/docs/en/mcp#approve-files-sent-to-a-connector)).

## Where the feature runs

The [2.1.354 changelog entry](https://code.claude.com/docs/en/changelog#2-1-354) of December 21, 2026 lists sending and saving files in the terminal, VS Code and the desktop app, and not in `-p` runs. The [upload requirements](https://code.claude.com/docs/en/mcp#file-transfer-requirements) differ in two places. They name only interactive local sessions in the terminal or VS Code, and they give v2.1.333 as the minimum version. Test the desktop app before you rely on it.

Uploads are in beta. They also need a connector added in claude.ai from the Anthropic Directory, feature-flag fetching on, Code Mode off, no custom `ANTHROPIC_BASE_URL`, and a file of 499 MiB or less ([requirements](https://code.claude.com/docs/en/mcp#file-transfer-requirements)). In `dontAsk` mode, the first file transfer from your computer to each connector other than Google Drive, Gmail and Microsoft 365 fails, so approve it in another mode ([approval rules](https://code.claude.com/docs/en/mcp#approve-files-sent-to-a-connector)).

## The owner switch for organizations

On Team and Enterprise plans, an Owner turns on the File uploads to connectors setting ([requirements](https://code.claude.com/docs/en/mcp#file-transfer-requirements)). Some organizations cannot turn it on. The same section states the limit: "An Owner can't block uploads to Google Drive, Gmail, or Microsoft 365 with this setting." The changelog uses the name "File transfers" for the owner control on both sending and saving ([changelog](https://code.claude.com/docs/en/changelog#2-1-354)).

## Where saved files land

Files that connectors offer are saved in a `connector-downloads` folder for each project under `~/.claude/projects` ([changelog](https://code.claude.com/docs/en/changelog#2-1-354)). The retention sweep deletes them once they are older than `cleanupPeriodDays`, which defaults to 30 days with a minimum of 1 ([.claude directory](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically)). The sweep pauses when Claude Code cannot safely determine the retention period.

Since 2.1.347, when you are signed in to Claude, only you can read files saved from connectors and the web on macOS and Linux. macOS and Windows also mark them as downloaded ([changelog](https://code.claude.com/docs/en/changelog#2-1-347)).

## Closing the gaps

These controls act on the connector or its tools:

- Set [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/mcp#disable-claude-ai-connectors) to `true` to turn off the claude.ai connectors that Claude Code fetches itself, or add one connector to `deniedMcpServers`. In the desktop app's local and SSH sessions, both need managed settings: `disableClaudeAiConnectors` from Claude Desktop v6.6395.0, and a denylist entry from v19.9903.0.
- Ask your organization to set a connector tool to `blocked`, which [filters the tool out before Claude sees it](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools).
- Ask for `ask` on a tool where you want a prompt on every call. The desktop app's local and SSH sessions do not receive that setting ([organization controls](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools)).

The MCP page does not say how per-tool settings apply to a file transfer. Test the upload you care about before you count on them.

## Why it works

The prompt appears in auto and `bypassPermissions` modes, so choosing a permissive mode does not remove the first check on a covered connector ([approval rules](https://code.claude.com/docs/en/mcp#approve-files-sent-to-a-connector)). The approval attaches to the connector on that computer rather than to the file. Later files you send to that connector from the same computer therefore get no review from this check. A [per-call egress check](per-call-egress-confirmation.md) instead looks at what each call sends.

## When this backfires

You already authorized the connector in claude.ai, and permission rules still apply. Calling one upload prompt a gate can mislead a team. Govern the connector list first when any of these hold:

- Your files go to Google Drive, Gmail or Microsoft 365. Neither the first-use prompt nor the upload switch covers them.
- A developer approved a connector earlier on a long-lived machine. A later session can send a more sensitive file there without this prompt.
- The person approving does it by habit. Anthropic reports that "Claude Code users approve 93% of permission prompts" and describes [approval fatigue](https://www.anthropic.com/engineering/claude-code-auto-mode). The figure covers permission prompts in general, not this one.
- Your connectors or MCP servers did not come from the Anthropic Directory. Uploads work only with Directory connectors, so this prompt and switch tell you nothing about what other servers receive.

## Example

The docs give this request for [sending a file to a connector](https://code.claude.com/docs/en/mcp#send-files-to-a-connector):

```text
Attach ./reports/q3-summary.pdf to the ticket I opened today
```

Apply the documented rules to a ticket connector from the Anthropic Directory that supports file transfers:

| Transfer | First-use prompt |
|---|---|
| First file from your computer to the ticket connector | Yes |
| A second file to that connector, next day, same computer | No. Your permission mode and rules decide |
| Any upload to Google Drive | No |

To turn off the connectors Claude Code fetches, the [documented setting](https://code.claude.com/docs/en/mcp#disable-claude-ai-connectors) is:

```json
{
  "disableClaudeAiConnectors": true
}
```

## Key Takeaways

- Count the prompt as approval of a destination, and review sensitive files before you ask Claude to send them.
- Decide on Google Drive, Gmail and Microsoft 365 separately, since the upload switch cannot block them.
- Include `connector-downloads` when you audit or purge what a project holds on disk.
- Decide which connectors load before you rely on the prompt.

## Related

- [Per-Call Egress Confirmation for User-Identifying Values](per-call-egress-confirmation.md)
- [Permitted Egress Routes as Agent Sandbox Attack Surface](permitted-egress-attack-surface.md)
- [Connector Scope on a Scheduled Task: Capability Nobody Asked For](scheduled-task-connector-scope.md)
- [Lethal Trifecta Threat Model for AI Agent Development](lethal-trifecta-threat-model.md)
