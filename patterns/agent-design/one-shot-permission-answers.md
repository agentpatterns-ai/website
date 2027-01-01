---
title: "One-Shot Permission Answers for Out-of-Directory Reads"
term: "One-Shot Permission Answer"
description: "Archived history: from Claude Code 2.1.284 up to 2.1.339, auto mode's question about a read outside the working directories could allow that one read."
tags:
  - agent-design
  - claude
  - human-factors
  - security
aliases:
  - allow once permission answer
  - non-persisting permission grant
  - Yes but ask again next time
last_reviewed: 2026-12-09
maturity: emerging
status: archived
---

# One-Shot Permission Answers for Out-of-Directory Reads

> From Claude Code 2.1.284 up to 2.1.339, a one-shot permission answer in auto mode allowed one read outside the working directories.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/one-shot-permission-answers/ · CC BY 4.0

Claude Code 2.1.339 removed the question this answer belonged to. The [changelog](https://code.claude.com/docs/en/changelog#2-1-339) reads: "Removed auto mode's one-time question before its first read outside the working directories; `permissions.blockReadsOutsideWorkingDirectories` still blocks such reads".

## History

| Release | Changelog entry |
|---|---|
| [2.1.257](https://code.claude.com/docs/en/changelog#2-1-257), September 1, 2026 | "Added a one-time prompt in auto mode before the first file read outside the working directories, with the option to block such reads (`permissions.blockReadsOutsideWorkingDirectories`)" |
| [2.1.284](https://code.claude.com/docs/en/changelog#2-1-284), September 28, 2026 | "Added a \"Yes, but ask again next time\" answer to auto mode's prompt before a read outside the working directories, so you can allow that one read and still be asked about later ones" |
| [2.1.339](https://code.claude.com/docs/en/changelog#2-1-339), December 7, 2026 | The question is removed |

## What applies now

"In auto mode, Claude reads files outside your working directories without a prompt by default, apart from files on network paths" ([Permission modes](https://code.claude.com/docs/en/permission-modes#first-read-outside-the-working-directories)). In Claude Code 2.1.292 and later, an allow rule does not pre-approve a file-tool read from a [network path](https://code.claude.com/docs/en/permissions#network-paths), and in auto mode the prompt comes to you.

To make Claude's file tools refuse outside reads, set `permissions.blockReadsOutsideWorkingDirectories` to `true`. The refusal holds in every permission mode, and files Claude Code itself needs stay readable. To let one directory through, add it with `/add-dir` ([settings reference](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)). Shell commands follow different rules, covered in [Read and Write Boundaries Ship as Settings Keys](write-boundary-as-setting.md).

## Key Takeaways

- Remove any runbook step that relies on auto mode's one-time question before an outside read. From 2.1.339, auto mode by default reads outside the working directories without a prompt, apart from network paths.
- If a team used that question as its checkpoint, set the read block key. It covers Claude's file tools, and shell commands follow different rules.
- Under the key those tools refuse rather than ask, so add each outside directory the work needs with `/add-dir`.

## Related

- [Read and Write Boundaries Ship as Settings Keys](write-boundary-as-setting.md) — the read and write keys, and how far each one reaches into shell commands
- [Six-Shape Approval Response Taxonomy](approval-response-taxonomy.md) — the responses a harness can give to a tool-approval prompt in the Claude Agent SDK
- [Approval Gate Granularity in Agent Pipelines](approval-gate-granularity.md) — how many later actions one approval covers
