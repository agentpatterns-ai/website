---
title: "Issue Artifacts: Keeping Agent Plans and Research on the Issue"
description: "GitHub issue artifacts attach Markdown, HTML, and links to an issue. The feature is generally available, the gh command is still preview, and the changelogs describe no review step."
tags:
  - copilot
  - workflows
  - context-engineering
aliases:
  - GitHub issue artifacts
  - attach agent plans to an issue
applies_to: "copilot@1.x"
last_reviewed: 2026-12-16
status: current
---

# Issue Artifacts: Keeping Agent Plans and Research on the Issue

> Issue artifacts are named, versioned Markdown, HTML, or link objects on a GitHub issue that a later agent session can read.

Canonical web edition: https://agentpatterns.ai/tools/copilot/issue-artifacts/ · CC BY 4.0

Issue artifacts fit teams whose agent work runs through GitHub issues on Free, Team, or Enterprise Cloud on GitHub.com, and who accept a record on the issue rather than in the repository. The feature is generally available. The `gh issue artifact` command still calls itself a preview.

## Where it is available

Artifacts are available on GitHub Free, GitHub Team, and GitHub Enterprise Cloud on GitHub.com. Support for GitHub Enterprise Server is "coming in version 3.25", and support for Enterprise Cloud with data residency is "planned for early 2027" ([GitHub Changelog, 2026-12-10](https://github.blog/changelog/2026-12-10-issue-artifacts-ga)).

## What an artifact holds

The preview announcement lists three kinds: Markdown files "for plans, research, root cause analyses, and other documents", links to external resources, and HTML files "for interactive visualizations, flowcharts, and diagrams, with the ability to toggle between a rendered preview and the source" ([GitHub Changelog, 2026-10-28](https://github.blog/changelog/2026-10-28-issue-artifacts-are-now-in-public-preview)). Edits keep the history: "You can update an artifact as plans and decisions change while retaining its version history" (same post).

Issue artifacts are not GitHub Actions artifacts. The CLI help points to `gh run download` for those.

## Three ways to create one

The GA changelog names three entry points:

- On GitHub.com, open an issue and select **Add artifact**.
- In the GitHub Copilot app, work on an issue and ask the session to create an artifact such as a plan or HTML mockup. "Artifacts created during the session are automatically attached to the issue."
- Other coding agents and developer tools can invoke `gh issue artifact` to "create, edit, list, view, download, and delete issue artifacts."

General availability added full-screen viewing, HTML artifacts in the Copilot app, and Slack. Create an issue from a Slack thread with the GitHub Slack app and the thread is "automatically attached as an issue artifact" ([GitHub Changelog, 2026-12-10](https://github.blog/changelog/2026-12-10-issue-artifacts-ga)). The same post says "Support for the Teams app is coming soon", so Teams threads do not attach this way yet.

## Status split: GA feature, preview CLI

The changelog announces general availability. The help text of `gh issue artifact` in gh 2.107.0 says "Working with issue artifacts in the GitHub CLI is in preview and subject to change without notice." The command details and examples below come from that help text.

## Hand off a plan between sessions

```bash
gh issue artifact create 142 signin-plan.md
gh issue artifact list 142 --json number,name
gh issue artifact download 142 2 --output -
gh issue artifact view 142 2 --version 5
```

The planning session writes the plan with `create`. A later session lists the artifacts and prints one. `view --version` reads an earlier version, and `edit --restore-version` saves one "as a new version", so a restore adds to the history.

`gh issue artifact delete` is different: "A deleted artifact can't be restored." The help also says `--yes` "is required when prompting is unavailable", so a headless agent passes `--yes` and the delete has no confirmation step.

## Artifact or committed file

The [plan-first loop](../../workflows/plan-first-loop.md) keeps a plan file version-controlled alongside the code. A file travels with the repository. An artifact travels with the issue and can hold HTML and, for Markdown documents, image and video attachments. Neither changelog describes an approval step before an artifact changes, so decide whether the plan needs the review a pull request gives.

## Why it works

An artifact gives agent output an address that outlives the session. A fresh session runs `list` on the issue, then `view` or `download` with the artifact number or URL. GitHub says artifacts "give coding agents richer context and teams a durable record as the work evolves" ([GitHub Changelog, 2026-12-10](https://github.blog/changelog/2026-12-10-issue-artifacts-ga)). That is design intent. No source reports a measured gain in agent quality.

## When this backfires

- Your deployment is Enterprise Server below 3.25 or Enterprise Cloud with data residency, where you cannot build on the feature yet.
- Your issues live in Jira or Linear (see [Issue-Tracker as Agent Dispatch Surface](../../workflows/issue-tracker-agent-dispatch-surface.md)).
- A script depends on the CLI. The help text says it can change without notice.
- The plan must outlive the issue or pass pull-request review. The changelogs describe neither for artifacts.
- The next session treats the artifact as trusted instructions. This is an inference, not a finding, and the sources describe no artifact-specific attack. An artifact another agent wrote is third-party content the moment a read tool returns it, as [Document-Borne Prompt Injection](../../security/document-borne-prompt-injection.md) describes for files.
- Someone stores large output in an artifact. The changelogs and help text state no size limit, and a long artifact spends the next session's context.

## Key Takeaways

- Check the deployment first. Enterprise Server and data-residency tenants have no support yet.
- Script the CLI only if you can absorb breaking changes. Its help text still says preview.
- Edits keep history and a delete does not. Tell unattended agents to edit, not delete.
- Read an artifact like any text another session wrote, as input to check.

## Related

- [Issue-Tracker as Agent Dispatch Surface](../../workflows/issue-tracker-agent-dispatch-surface.md) — how a ticket becomes the agent's prompt, and what changes when the tracker is not GitHub.
- [The Plan-First Loop](../../workflows/plan-first-loop.md) — the write-a-plan-first loop whose plan an artifact can hold.
- [Issue-to-PR Delegation Pipeline](../../workflows/issue-to-pr-delegation-pipeline.md) — the explicit artifacts and handoffs between analysis, implementation, and review.
- [GitHub Copilot Dedicated App](copilot-dedicated-app.md) — the app whose sessions attach artifacts to the issue they work on.
- [Agent Handoff Protocols](../../patterns/multi-agent/agent-handoff-protocols.md) — the contract between an upstream stage and the next.
