---
title: "When Claude Code -p Returns Exit 1 for Skill Prompt Failures"
term: "Prompt-Build Exit Status"
description: "Claude Code 2.1.346 exits 1 from headless claude -p with text or JSON output when a user-invoked skill cannot build its prompt. Check the result too."
tags:
  - testing-verification
  - claude
  - automation
  - skills
aliases:
  - skill prompt build failure exit code
  - claude -p exit 1 skill failure
  - Shell command failed for pattern
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-15
maturity: emerging
status: current
---

# When Claude Code -p Returns Exit 1 for Skill Prompt Failures

> Claude Code 2.1.346 and later exit 1 from `claude -p` with text or JSON output when a skill cannot build its prompt.

Canonical web edition: https://agentpatterns.ai/verification/headless-exit-status-prompt-build-failure/ · CC BY 4.0

The documented exit 1 for prompt-build failure applies under four conditions: Claude Code 2.1.346 (December 11, 2026) or later, `claude -p`, text or JSON output, and a user-invoked skill or custom command whose prompt failed to build. The changelog reads: "Changed `claude -p` with text or JSON output to exit with status 1, not 0, when a skill or custom command can't build its prompt, such as when its shell command fails" ([changelog 2.1.346](https://code.claude.com/docs/en/changelog#2-1-346)). The words "not 0" imply earlier versions exited 0 for the same fault. The entry gives no rationale.

## What "cannot build its prompt" covers

A skill can run shell commands before Claude sees any of its content. The skills page says "A failed command aborts the entire skill invocation, not just its own placeholder. Claude never sees the skill content for that invocation" ([Skills](https://code.claude.com/docs/en/skills#when-an-injected-command-fails)). The same page documents these causes, among others:

- A failed injected command, which shows `Shell command failed for pattern "..."`. With the default `bash` shell, any non-zero exit fails, except exit 1 from search and comparison commands.
- A command that a deny rule matches, which aborts with `Shell command permission check failed for pattern "..."`.
- `shell: bash` on Windows without Git Bash, where "the invocation fails before any command runs".

The changelog names only "such as when its shell command fails". My inference is that the deny-rule and missing-bash causes also produce the new exit 1. No page says so, so test the cause you care about before a fleet relies on it.

The headless page says user-invoked skills and custom commands work, and "To run one, start the prompt with `/skill-name`" ([Run Claude Code programmatically](https://code.claude.com/docs/en/headless)).

## What exit 1 signals

When an injected command fails, the skill invocation aborts and Claude never sees the skill content for that invocation. Anthropic states no rationale for the exit status, so any link between the abort and the exit status is my reading.

The headless page already promises the general case: "Claude Code exits with code 0 on success and a non-zero code when the run fails, so your scripts can branch on the exit status." It documents no per-cause exit-code table and does not mention the prompt-build case. It gives one other code, 143 after SIGTERM. So exit 1 alone does not name its cause, and the 2.1.337 change also uses exit 1 ([Run-Level Failure When Auto Mode Cannot Check an Action](../patterns/agent-design/unchecked-action-fails-the-run.md)).

## What exit 1 does not cover

- A run that starts and does the wrong work. Exit 0 is still possible. [Run-Status vs Task-Status Confusion](../patterns/anti-patterns/run-status-vs-task-status-confusion.md) covers the general two-axis fix.
- `--output-format stream-json`. The entry names "text or JSON output" only, and the headless page is silent on this case. Assume neither answer.
- A skill that Claude invokes mid-run. The entry does not address that path.
- A forked skill that starts and reports success wrongly. The same release fixed "skills with `context: fork` reporting only success when their agent hit `maxTurns`", a separate fix.
- Runners older than 2.1.346. The same failure can still exit 0 there, so a mixed fleet behaves two ways.

## Artifact and output checks beyond exit codes

Test an observable result after the run ends:

- The expected artifact exists and is not empty, such as a report file or a commit.
- The `result` field of `--output-format json` output holds the content you asked for. The headless page reads it with `jq -r '.result'`.
- The diff is not empty after a task that should change code.

[Tool-Chain Silent Failure Audit](tool-chain-silent-failure-audit.md) covers the same rule at the tool level: a success status alone does not show the result is complete.

## Example

This sketch gates a CI step on the exit status and on an artifact. `/review-changes` is a placeholder skill that writes `review.md`.

```bash
claude -p "/review-changes" --output-format json > result.json
status=$?
if [ "$status" -ne 0 ]; then
  echo "run failed with status $status" >&2
  exit "$status"
fi
test -s review.md || { echo "no review.md produced" >&2; exit 1; }
```

On an older runner the first check passes and the artifact check is the only guard.

A skill whose injected command exits non-zero on purpose, such as a check that returns 1 when it finds problems, now fails the run. The skills page says to "append `|| true` to any other command you expect to exit non-zero" with the default `bash` shell. Without it, an upgrade can turn a green job red.

## When exit 1 backfires

- Retry wrappers that treat every exit 1 as a transient model failure.
- Fleets on mixed versions. Runners below 2.1.346 report the same fault as success, so a gate that relies on exit 1 passes with no work done.
- Upgrades that surface old problems. A skill with an unguarded failing check passed before and fails now. The change is intended, but it reads as a regression.

## Key Takeaways

- Read exit 1 as a prompt-build signal only on Claude Code 2.1.346 or later, with `claude -p`, text or JSON output, and a skill started by name.
- Guard commands that exit non-zero on purpose with `|| true`.
- Check an artifact, a result field or a diff in every headless job, because exit 0 can still follow a run that did no useful work.

## Related

- [Run-Level Failure When Auto Mode Cannot Check an Action](../patterns/agent-design/unchecked-action-fails-the-run.md) — the 2.1.337 change, another exit 1 with a different cause
- [Run-Status vs Task-Status Confusion in Autonomous Agent Runs](../patterns/anti-patterns/run-status-vs-task-status-confusion.md) — why a run that ends cleanly can still fail its task
- [Unsignalled Tool Failure: Returning Success With an Unusable Payload](../patterns/anti-patterns/unsignalled-tool-failure-envelope.md) — tool failures that carry no signal
- [The Return Assumption: Status 0 Without the Action](../patterns/anti-patterns/return-assumption-status-zero-without-action.md) — status 0 where the action never ran
- [Headless Claude in CI: Using -p and --max-turns for Safe Pipeline Integration](../workflows/headless-claude-ci.md) — print mode and turn caps in a pipeline
- [Refuse a Skill's Inline Shell Commands by Source with PreSkillShellCommand](../security/preskillshellcommand-hook.md) — a hook that blocks a skill's injected shell commands one by one; the skill still loads
