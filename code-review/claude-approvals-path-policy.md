---
title: "Gate Merges with a Path-Scoped Claude Approvals Policy"
description: "Require a non-author on chosen paths with a Claude Approvals rule that reads no classifier, then enforce the policy and require the check in GitHub."
tags:
  - code-review
  - claude
  - security
  - human-factors
aliases:
  - approvals.yml path rules
  - Claude Approvals merge gate
last_reviewed: 2026-12-24
maturity: emerging
---

# Gate Merges with a Path-Scoped Claude Approvals Policy

> A path-scoped Claude Approvals rule can require a person who is not an author, and its check blocks a merge only where GitHub requires it.

Canonical web edition: https://agentpatterns.ai/code-review/claude-approvals-path-policy/ · CC BY 4.0

Claude Approvals is a GitHub pull request check that [reports who still has to approve](https://code.claude.com/docs/en/approvals). It follows rules in `.claude/approvals.yml`, which it [reads from the default branch](https://code.claude.com/docs/en/approvals-policy#where-to-put-a-policy-file). Each rule names paths and what a change to them needs. It is in [public beta for Team and Enterprise plans](https://code.claude.com/docs/en/approvals#availability), on github.com including GitHub Enterprise Cloud. Zero Data Retention, the HIPAA configuration and customer-managed encryption keys rule it out, and FERPA or Access Transparency settings stop you starting it.

## Make the check block

A policy file alone blocks nothing. Three settings turn its verdict into a gate:

1. Enforce the policy. A file with `mode: observe` only [shows what it would decide](https://code.claude.com/docs/en/approvals-setup#switch-from-observe-mode-to-enforcement), and the check normally counts as passing. After you delete the line, rerun open pull requests, or they can keep a check that GitHub counts as passing.
2. Require the Claude Approvals check on each branch you gate. The check [blocks a merge only where GitHub requires it](https://code.claude.com/docs/en/approvals-github-rules).
3. Set the required check's source to the Claude app. With [any source](https://code.claude.com/docs/en/approvals-setup#set-the-source-that-github-accepts-for-claude-approvals), GitHub accepts a check of that name from elsewhere.

A push directly to the default branch gets no check, so [require pull requests](https://code.claude.com/docs/en/approvals-github-rules#merges-without-human-review) there too.

## What can still merge without human review

A required, enforced check can still pass with [nobody but the author involved, or nobody at all](https://code.claude.com/docs/en/approvals-github-rules#merges-without-human-review). The documented causes include:

- `seats: 0`, or `seats: 1`, which the author can fill alone.
- A `from` list that admits bots. If it admits Claude and every applicable verdict says `approves`, [Claude can be counted toward the seats](https://code.claude.com/docs/en/approvals-policy#people-lists).
- A machine user (an account a script or agent drives), which can count as a person.
- A `reuse` condition that keeps approvals after a push.
- Files that no rule covers, where GitHub counts the neutral result as passing.
- A pull request still holding its neutral observe-mode check.
- A classifier answer read by an `if`, an override or a `reuse` condition.

Claude's approving review can also [satisfy a GitHub rule that asks for one approval](https://code.claude.com/docs/en/approvals-github-rules#merges-without-human-review). With auto-merge or a merge queue, a policy that asks no person to approve lets a change [merge without anyone acting](https://code.claude.com/docs/en/approvals-github-rules#auto-merge-and-merge-queues). Approvals does not evaluate the commits a queue creates, and a pull request can enter the queue while its check is still running. If the check doesn't pass after that, you have to remove it from the queue.

## The rule that limits a steered classifier

A classifier is a model's answer to a question about the change. A custom one reads the [title, description, labels, commit messages and diff](https://code.claude.com/docs/en/approvals-classifiers#what-a-classifier-run-can-read-and-change), among other things. That includes text the author wrote, which can try to steer the answer. Where a rule reads the answer, [a steered answer can lower what the pull request needs](https://code.claude.com/docs/en/approvals-github-rules#classifier-answers-that-a-pull-request-can-steer).

The limit is a second rule on the sensitive paths with no `if`, no `override` and `!pr/authors` in its seat. No classifier answer [changes that rule](https://code.claude.com/docs/en/approvals-github-rules#ask-for-a-person-who-isn%E2%80%99t-an-author). Approvals takes [the strictest of the applying verdicts](https://code.claude.com/docs/en/approvals-policy#how-rules-combine-into-one-verdict), and every rule's seats have to be filled. An override on the general rule therefore cannot remove the seat this rule asks for.

## Example

This file keeps the first rule of the documented [starter policy](https://code.claude.com/docs/en/approvals-setup#let-claude-approve-when-code-review-passes) and swaps its second rule, two people for a `.claude/` change, for the [non-author rule](https://code.claude.com/docs/en/approvals-github-rules#ask-for-a-person-who-isn%E2%80%99t-an-author) on chosen paths. A `.claude/` change can then pass with one non-author when the review passes. The combination and the path list are this page's, not Anthropic's, and it has not been run here. Start in observe mode.

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "Two people, or the author alone when Claude's review passes."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    override:
      - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
  - purpose: "Control files and billing take one person who is not an author."
    paths:
      - "**/.claude/**"
      - ".github/**"
      - "**/CLAUDE.md"
      - "**/AGENTS.md"
      - "**/.mcp.json"
      - "REVIEW.md"
      - "**/CODEOWNERS"
      - "services/billing/**"
    nested: inherit
    verdict:
      claude: comments
      seats: [{ count: 1, from: [humans, "!pr/authors"] }]
```

Once enforced, a pull request that touches only other paths usually needs only its author when the review passes, and Claude can approve. That holds for an author with write access, not for a fork or outside contributor. Claude does not approve a change to a `.gitattributes` file, a symlink or a submodule pointer, whatever the rules say. If it changes a listed path, `claude: comments` withholds Claude's approval, and a person other than the authors has to approve.

The list names files that Approvals does not all protect by itself. Its built-in [protected files](https://code.claude.com/docs/en/approvals-policy#protected-files) are policy and classifier files, root `REVIEW.md`, Git files and `CODEOWNERS`. A protected-file change normally asks for a person, who can be the author. To keep a machine user out of the seat, add its login, as in `[humans, "!pr/authors", "!acme-ci"]`.

## Why it works

The second rule's seat depends on file paths and on which GitHub accounts wrote or pushed the change. Neither one is a model's judgment. A steered classifier can move only the verdicts of rules that read it. Every applying rule's seats have to be filled, so the fixed rule sets a floor on the paths it matches.

## When this backfires

- The floor covers only matched paths. A sensitive file you did not list falls to the general rule.
- "Not an author" has edges. `!pr/authors` [goes by GitHub's record](https://code.claude.com/docs/en/approvals-policy#whether-a-pull-request%E2%80%99s-author-counts) of who wrote, pushed or opened. It ignores `Co-authored-by` lines, an agent's commits under another account do not make a person an author, and on fork pull requests Approvals can miss who pushed.
- A subdirectory policy file can ask for less than the root. `nested: inherit` keeps the fixed rule in force, but a parent [`nested: bypass`](https://code.claude.com/docs/en/approvals-policy#organization-rules-and-repository-rules) rule can replace it.
- Small teams can stall. The non-author seat needs a second person with write access.
- GitHub's own count can disagree. Require no more than [one approval in GitHub](https://code.claude.com/docs/en/approvals-github-rules#required-reviews-and-codeowners) alongside the check, or a pull request can stay blocked after the check passes.
- The policy can be changed. Anyone who can merge into the default branch [can edit it](https://code.claude.com/docs/en/approvals-github-rules#who-can-change-or-loosen-a-policy), and a repository admin can stop requiring the check.
- A classifier run can fail on demand. An author can [force a result to `error` or `incomplete`](https://code.claude.com/docs/en/approvals-policy#override), so keep the strict verdict on the rule and lighten it only in an override.
- Reviews are billed, observe mode included. Naming `claude/code_review` can bill one [at open and at each push](https://code.claude.com/docs/en/approvals-setup#what-approvals-costs).

This page rests on Anthropic's documentation and reports no independent test of the gate.

## Key Takeaways

- Before you rely on the gate, open a test pull request under `.claude/` and confirm GitHub [lists the check as required](https://code.claude.com/docs/en/approvals-setup#enforce-your-policy-and-require-claude-approvals).
- Cover every path with a root rule that has no `if`. A pull request that no rule covers can pass as neutral.
- Give each sensitive path a seat that reads no classifier.
- Do not let a classifier [add a label that gates a merge or a workflow](https://code.claude.com/docs/en/approvals-classifiers#labels).

## Related

- [Outcome-Grounded Approval Policy for High-Volume Pull Requests](outcome-grounded-approval-policy.md) — how to choose which changes need a human
- [Claude Code Review](../tools/claude/code-review.md) — the reviewer behind `claude/code_review`
- [Agent Approval Authority in Code Review](agent-approval-authority.md) — the same decision for Copilot's approving review
- [Agent-Assisted Code Review](agent-assisted-code-review.md) — what agents and humans each check
- [Tuning REVIEW.md with an Eval Builder](../verification/eval-builder-review-md-tuning.md) — trying a `REVIEW.md` change against past pull requests with the local `/code-review`
