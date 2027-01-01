---
title: "Always-On Agentic PR Security Review"
description: "A two-agent operational pattern that pairs a PR-time security reviewer with a scheduled vulnerability scanner — covering both new and resident risk on different cadences."
term: "Always-On Agentic PR Security Review"
tags:
  - security
  - code-review
  - agent-design
  - tool-agnostic
aliases:
  - always-on security review
  - PR security agent pattern
  - scheduled vulnerability scanner
last_reviewed: 2026-12-04
maturity: established
---

# Always-On Agentic PR Security Review

> Pair a PR-time security reviewer with a scheduled whole-codebase scanner: the reviewer covers new risk in each diff, the scanner resident risk no PR reaches.

Canonical web edition: https://agentpatterns.ai/security/always-on-pr-security-review/ · CC BY 4.0

## Two coverage gaps

Security review fails along two temporal axes:

- New risk — vulnerabilities in today's changes. Diff-scoped, cheap to review when the `pull_request` opens, lost if not caught before merge.
- Resident risk — vulnerabilities already in the codebase, plus dependency, config, and policy drift. No PR may touch the affected files for months.

PR-only review can miss resident risk in code no PR touches. Scheduled-only scanning delays new-code coverage.

## The pattern

Two agents share one finding format and one triage queue.

```mermaid
graph TD
    PR[PR opened] --> Reviewer[PR-Time Security Reviewer]
    Reviewer --> Inline[Inline diff comments]
    Cron[Cron / cadence] --> Scanner[Scheduled Vulnerability Scanner]
    Scanner --> Channel[Slack / issue tracker]
    Inline --> Triage[(Shared finding queue)]
    Channel --> Triage
    Triage --> Suppress[Suppression rules]
    Suppress --> Reviewer
    Suppress --> Scanner
```

| Dimension | PR-time reviewer | Scheduled scanner |
|---|---|---|
| Scope | Diff only | Whole codebase |
| Trigger | `pull_request` open/sync | Cron, cadence, dependency advisory |
| Latency budget | Seconds to a few minutes | Hours acceptable |
| Output | Inline comment at the changed line | Aggregated report to a channel |
| Failure mode | Block merge or post warning | File issue or notify owner |

Cursor shipped this split in beta on 2026-04-30: a 'Security Reviewer' that "checks every PR for security vulnerabilities, auth regressions, privacy and data-handling risks, agent tool auto-approvals, and prompt injection attacks" plus a 'Vulnerability Scanner' that "runs scheduled scans of your codebase to check for known vulnerabilities, outdated dependencies, and configuration issues." [Source: [Cursor changelog](https://cursor.com/changelog/04-30-26)] Anthropic's [`claude-code-security-review`](https://github.com/anthropics/claude-code-security-review) Action is the convergent PR-time component; `/security-review` runs the same review locally before commit. [Source: [Anthropic Help](https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code)] GitHub shipped the same component into Copilot CLI on 2026-06-10 as a dedicated security-review command. [Source: [GitHub Changelog](https://github.blog/changelog/2026-06-10-dedicated-security-review-command-now-available-in-copilot-cli)]

GitHub Copilot code review can run the CVE / dependency check at PR time, per the [GitHub Changelog](https://github.blog/changelog/2026-12-03-copilot-code-review-dependency-scans/). The scan is a public preview on the Copilot Pro, Pro+, Max, Business, and Enterprise plans. It states that "When a pull request adds or updates a package, Copilot checks it against advisories GitHub has reviewed in the GitHub Advisory Database". The changelog adds that "Low-severity advisories aren't reported". This scan and a separate license compliance scan are off by default; turn them on in the organization or repository Copilot code review settings.

## Prompt-injection review is a distinct dimension

The reviewer flags injection vectors in the diff — content that, once shipped, will land in another agent's context and rewrite its instructions.

| Check class | Looks for | Signal |
|---|---|---|
| CVE / dependency | Known-vulnerable package versions | Advisory database |
| SAST | Tainted data flow to a sink | AST / data-flow graph |
| Secrets | High-entropy strings, known patterns | Regex + entropy |
| Prompt-injection | New retrieval paths into agent context, untrusted-input boundaries, system-prompt mutations, tool descriptions, skill `SKILL.md` text | Heuristic + LLM judgment |

The attack surface is semantic — the same string is inert in text no agent loads and dangerous in a runtime-loaded system prompt. Deterministic SAST will not flag a `SKILL.md` whose `## Examples` section contains injected instructions. An LLM reviewer scoped to the [Lethal Trifecta](lethal-trifecta-threat-model.md) and [task-scope boundary](task-scope-security-boundary.md) can help flag it. Detection is not containment, and the next section shows a reviewer that followed injected instructions itself. [Source: [Prompt Injection Resistant Agent Design](prompt-injection-resistant-agent-design.md)]

## The reviewer itself is a target

A PR-triggered reviewer reads PR titles, descriptions, and comments, which are untrusted input. When it also holds repository credentials or other sensitive data and can write somewhere an attacker can read, such as a PR comment, it carries the full [Lethal Trifecta](lethal-trifecta-threat-model.md).

The April 2026 Comment and Control disclosure describes the same trust-boundary failure in three workflows. Each agent followed instructions from untrusted GitHub text while it had access to secrets. A PR title prompted Claude Code Security Review to expose the Anthropic API key and GitHub token in a PR comment. An issue comment prompted Gemini CLI Action to post its API key in an issue comment. When a user assigned an issue to GitHub Copilot Agent, it followed instructions hidden in the issue body and exposed credentials in a PR commit. [Source: [Comment and Control writeup](https://oddguan.com/blog/comment-and-control-prompt-injection-credential-theft-claude-code-gemini-cli-github-copilot/)]

Mitigations are structural:

- Treat PR title, description, and comments as untrusted data — never as instructions
- Avoid `pull_request_target` for forked PRs. It runs with secrets and a privileged token, so it must never check out or run the untrusted PR code ([GitHub guidance](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)). A [credentials proxy](scoped-credentials-proxy.md) limits only the requests it mediates, so use it alongside privilege separation, not instead of it
- Restrict the reviewer's tool catalog to read-only operations on the diff, gating writes and network calls behind [confirmation gates](human-in-the-loop-confirmation-gates.md)
- Apply the [Action-Selector pattern](action-selector-pattern.md) so the reviewer cannot synthesize arbitrary tool calls from PR text

## False-positive economics

Two-stage detection can trade recall for fewer false positives. The figures cited here come from an action classifier, not a PR reviewer. Claude Code's [auto mode](../tools/claude/auto-mode.md) runs a fast stage-1 filter and sends only the actions it flags to a stage-2 reasoning pass. On 10,000 real internal tool calls, the "FPR drops from 8.5% to 0.4%". On a separate set of 52 real overeager actions, the miss rate rises from 6.6% to 17%. Neither sample measures PR review. [Source: [Anthropic engineering: Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)]

Suppression must be first-class. Cursor accepts custom instructions and MCP-wrapped SAST/SCA/secrets scanners so deterministic tools own high-confidence classes and the LLM judges residual semantic surface. [Self-improving review agents](../code-review/learned-review-rules.md) persist accept/reject signals as rules, narrowing over time.

## When the pattern backfires

- No AppSec triage owner. Findings land on the PR author — without a triage queue, noise leads to dismissal.
- Mature deterministic tooling already covers the surface. Tuned CodeQL, Semgrep, Snyk, Dependabot — incremental coverage may not exceed cost.
- High-volume, low-security churn. Docs sites, generated code, config-heavy monorepos produce findings the reviewer cannot prioritize.
- `pull_request_target` with secrets. A reviewer can expose those secrets if it follows instructions from untrusted PR text. Fix the trust boundary first.

## Example

This illustrative YAML shows the two-agent pattern. It is not a Cursor configuration file. Admins enable Security Review in the Cursor dashboard. [Source: [Cursor Security Review changelog](https://cursor.com/changelog/04-30-26)]

```yaml
# Reviewer agent — runs at PR open
trigger: pull_request
scope: diff
checks:
  - vulnerabilities
  - auth_regressions
  - privacy_data_handling
  - agent_tool_auto_approvals
  - prompt_injection
output: inline_review_comment
mcp_servers:
  - sast_scanner
  - sca_scanner
  - secrets_scanner

---
# Scanner agent — runs on cadence
trigger: schedule
scope: whole_codebase
checks:
  - known_vulnerabilities
  - outdated_dependencies
  - configuration_issues
output: slack_channel
```

Both Cursor agents draw from the existing usage pool. [Source: [Cursor Security Review changelog](https://cursor.com/changelog/04-30-26)]

## Key Takeaways

- New risk and resident risk need different triggers — one agent cannot cover both economically
- Prompt-injection review is a semantic check the LLM does well, not a SAST replacement
- The reviewer agent is itself an injection target whenever it processes PR text with credentials in scope; mitigations are structural
- The pattern fails on false-positive economics unless suppression rules are first-class

See [Verification Staging for Security Audit Skills](verification-staging-security-audit-skills.md) for checking candidate findings before reporting them.

## Related

- [Designing Agents to Resist Prompt Injection](prompt-injection-resistant-agent-design.md)
- [Prompt Injection Threat Model](prompt-injection-threat-model.md)
- [Scanner-as-MCP-Server](scanner-as-mcp-server.md)
- [Self-Improving Code Review Agents — Learned Rules](../code-review/learned-review-rules.md)
- [Human-in-the-Loop Confirmation Gates](human-in-the-loop-confirmation-gates.md)
- [Cross-Repository Security Posture for Agent-Introduced Vulnerabilities](cross-repository-security-posture.md) — the organization-wide layer that enumerates a finding across every repository
- [Capability-Pegged Security Re-Scans](capability-pegged-security-rescan.md) — a third trigger for the scheduled leg, fired by scanner capability rather than the calendar
- [Black-Box Probing in the Agent Build Loop](black-box-probe-build-loop.md) — the outside-in half, testing the running deployment rather than the diff
