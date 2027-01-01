---
title: "Pull Request Artifacts: What Agent Review Evidence Proves"
description: "GitHub pull request artifacts hold Markdown or HTML review evidence. The writer controls the commit label, and the artifact schema has no pass or fail field."
tags:
  - copilot
  - testing-verification
  - code-review
aliases:
  - GitHub pull request artifacts
  - PR artifacts
applies_to: "copilot@1.x"
last_reviewed: 2026-12-19
status: current
---

# Pull Request Artifacts: What Agent Review Evidence Proves

> A pull request artifact can hold agent review evidence, but the writer controls its commit label, so check the claims yourself.

Canonical web edition: https://agentpatterns.ai/tools/copilot/pull-request-artifacts/ · CC BY 4.0

Artifacts suit a reviewer who reads each report as a claim to check. The artifact schema has no status or conclusion field ([GitHub REST API description](https://raw.githubusercontent.com/github/rest-api-description/d06585d69e4dc88fe93c08e62de58c594a2194d4/descriptions/api.github.com/api.github.com.json)), so treat an artifact as a document, not a check run. GitHub announced a public preview on github.com on 2026-12-15, and you turn it on under Feature Preview ([GitHub Changelog, 2026-12-15](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview)). Access during the preview is granted per user ([gh-pr-artifact README](https://github.com/github/gh-pr-artifact)).

## What an artifact holds

An artifact is a Markdown or HTML attachment on a pull request, listed in an Artifacts tab. Markdown artifacts can include images and videos, HTML artifacts can be interactive, and each one can be tied to a specific commit. GitHub's examples include before-and-after screenshots, performance analysis, and code tours. Copilot code review publishes its overview as an artifact ([GitHub Changelog](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview)).

Unlike [issue artifacts](issue-artifacts.md), pull request artifacts take no links or plans ([README](https://github.com/github/gh-pr-artifact)). They are also separate from the files you download from an Actions run ([sample repository](https://github.com/github/pr-artifacts-getting-started)).

You can publish through the REST API, the `gh pr-artifact` extension, or GitHub MCP Server v2.3.0 or later ([GitHub Changelog](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview)). The MCP tools sit behind the `pull_request_artifacts` feature flag, which is off by default ([MCP feature flags](https://github.com/github/github-mcp-server/blob/v2.3.0/docs/feature-flags.md)).

## Read the commit label first

`gh pr-artifact publish` labels a version with the pull request's current head commit unless you pass `--commit`. By default, `list` selects versions for the current head, plus versions with no commit as fallbacks ([README](https://github.com/github/gh-pr-artifact)).

| How the report was published | After a new push, the default list |
|---|---|
| With a commit, the default | Skips that version. It returns the artifact's newest retained version with no commit instead, or omits the artifact ([REST API description](https://raw.githubusercontent.com/github/rest-api-description/d06585d69e4dc88fe93c08e62de58c594a2194d4/descriptions/api.github.com/api.github.com.json)) |
| With `--commit ''` | Keeps listing it ([README](https://github.com/github/gh-pr-artifact)) |

This table covers the CLI and REST API. The sources cited here do not say what the Artifacts tab shows after a push.

The label records what the writer sent. An edit keeps the previous commit unless `--commit` is set, and `--commit` can associate an artifact with another commit ([README](https://github.com/github/gh-pr-artifact)). By inference, the label does not prove that any check ran on that commit.

A second inference concerns timing. If a push lands while a report is still being generated, publishing can label it with a commit it never examined. Pass `--commit` with the commit you tested. GitHub's two sample recipes refuse to publish if the pull request's base or head changed during generation ([sample repository](https://github.com/github/pr-artifacts-getting-started)).

## Who can change or delete it

`edit` updates any artifact on the pull request by its number, and each edit saves a new version ([README](https://github.com/github/gh-pr-artifact)). Updating or deleting requires write access ([REST API description](https://raw.githubusercontent.com/github/rest-api-description/d06585d69e4dc88fe93c08e62de58c594a2194d4/descriptions/api.github.com/api.github.com.json)). Check the last editor as well as the creator. In a terminal, `view` shows both, plus the edit history ([README](https://github.com/github/gh-pr-artifact)).

Deleted artifacts cannot be restored. The CLI asks for confirmation in a terminal and takes `--yes` where it cannot prompt ([README](https://github.com/github/gh-pr-artifact)), so an unattended agent with that flag deletes without a prompt. The MCP delete tool requires explicit user confirmation and relies on the client to show it to you ([MCP feature flags](https://github.com/github/github-mcp-server/blob/v2.3.0/docs/feature-flags.md)).

## Check these yourself

| The report says | Check it against |
|---|---|
| It describes this change | The artifact's commit equals the pull request head, and you know who wrote that version |
| Tests or the build pass | The check runs on that head commit |
| Before-and-after screenshots show the change | How they were captured: base and head builds with the same data, viewport size, and page state ([sample repository](https://github.com/github/pr-artifacts-getting-started)) |
| These are the places to review | The diff, for what the report leaves out |
| No merge conflicts detected | CI and approvals. That line is not a verdict on either ([sample repository](https://github.com/github/pr-artifacts-getting-started)) |

## Why it works

GitHub describes the problem this way: "Today, that evidence is often in detailed conversations on the pull request, mixed in with comments and follow-ups" ([GitHub Changelog](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview)). An artifact gives that evidence one place, and GitHub says people and agents can then manage a change's assets "without losing important information in a long timeline" ([GitHub Changelog](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview)). GitHub lists faster reviews as a benefit, and its announcement reports no measurement of it.

## When this backfires

- You need a merge gate. Put the condition in a required check that runs on the head commit.
- You need an audit record. Anyone with write access can delete an artifact for good, and the sources cited here state no retention period.
- Your HTML report depends on scripts. Users reported on 2026-12-16 that `<script>` elements do not run in the preview, although inline event handlers do, and that network requests appear blocked. A maintainer replied on 2026-12-17 that the team was looking into how to allow those scripts safely ([community discussion](https://github.com/orgs/community/discussions/214960)).
- Your agent runs as a GitHub App and attaches images or video. A maintainer wrote on 2026-12-17 that media upload through Apps is not supported yet ([community discussion](https://github.com/orgs/community/discussions/214960)). The [README](https://github.com/github/gh-pr-artifact) documents uploads with the Actions workflow token.
- Reviewers have not enabled the preview. Access is per user, so publishing a report does not mean your reviewer can open it.
- The authoring agent writes its own proof and nobody re-runs it. See [Check Coding Agent Work Reports Against the Work Record](../../verification/check-agent-work-reports-against-records.md).
- A later agent follows an artifact as instructions. Agents can read artifacts ([GitHub Changelog](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview)), and someone else wrote that text. Treat it as data, as with [document-borne prompt injection](../../security/document-borne-prompt-injection.md).

## Example

The author records the pushed commit before the tests run, then publishes the report against it:

```bash
gh extension install github/gh-pr-artifact

tested=$(git rev-parse HEAD)
npm test > test-results.md 2>&1
gh pr-artifact publish 123 -R OWNER/REPO --commit "$tested" test-results.md
```

The reviewer compares commits before reading. `--commit all` returns each artifact's newest retained version whatever its commit ([README](https://github.com/github/gh-pr-artifact)):

```bash
gh pr view 123 -R OWNER/REPO --json headRefOid --jq .headRefOid
gh pr-artifact list 123 -R OWNER/REPO --commit all --json number,name,commitOid,updatedByActor
gh pr-artifact view 123 7 -R OWNER/REPO --json commitOid,updatedByActor,versions
gh pr checks 123 -R OWNER/REPO
```

## Key Takeaways

- Compare the artifact's commit with the pull request head before you read the report.
- Publish with the commit you tested, not whatever the head is when the upload runs.
- A version with no commit stays in the default list after new commits, so read it as undated.
- Keep lasting proof in committed tests, because an artifact can be deleted for good.

## Related

- [Issue Artifacts: Keeping Agent Plans and Research on the Issue](issue-artifacts.md) — the issue-side objects for plans and research
- [Evidence-Bundled Agent PRs: Sizing the Reviewer's Effort](../../verification/evidence-bundled-agent-prs.md) — which evidence to attach and how a reviewer uses it
- [Check Coding Agent Work Reports Against the Work Record](../../verification/check-agent-work-reports-against-records.md) — how an agent's account of its own work can go wrong
- [Agent-Recorded Video Demos as a Verification Artifact](../../verification/agent-recorded-video-demos.md) — video as one kind of evidence to attach
