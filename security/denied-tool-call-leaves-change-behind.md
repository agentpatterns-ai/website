---
title: "A Guard Hook Can Deny a Tool Call and Still Change Files"
term: "Decision-Effect Inconsistency"
description: "A PreToolUse guard that re-evaluates attacker-influenced input in a shell can write a file, then return Deny. One preprint reports it, with narrow conditions."
tags:
  - security
  - hooks
  - testing-verification
  - agent-design
  - tool-agnostic
  - arxiv
aliases:
  - strict pre-tool decision-effect inconsistency
last_reviewed: 2026-12-16
maturity: emerging
---

# A Guard Hook Can Deny a Tool Call and Still Change Files

> A guard hook that re-evaluates attacker-influenced input in a shell can change a file and still return Deny, which the host honors.

Canonical web edition: https://agentpatterns.ai/security/denied-tool-call-leaves-change-behind/ · CC BY 4.0

A `PreToolUse` guard receives the proposed tool call as JSON on stdin. If the script passes an attacker-influenced field from that JSON, without restricting it to a safe character set, through a non-shell serializer such as Python `repr` into `eval`, or interpolates it into an executable source-code position in a double-quoted `python3 -c` or `node -e` string, a crafted value can run code inside the guard before or while the guard answers ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). The guard can then write a file and return Deny, and the host blocks the tool as usual. The paper names this mismatch Decision-Effect Inconsistency (DEI). It is a single-author v1 preprint dated 14 December 2026, and this page cites no independent replication.

## Conditions behind the claim

The claim holds only under three conditions.

- The guard handles input an attacker can influence. The threat model trusts the provenance of guard code and harness configuration and assumes the attacker reaches `tool_input` through indirect prompt injection, such as text in a repository README ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).
- The guard runs with the developer's privileges. The paper states that a guard "can run with developer privileges even when a harness confines the tool" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). Claude Code's hooks reference agrees that command hooks "execute shell commands with your full user permissions" ([Claude Code hooks, Security considerations](https://code.claude.com/docs/en/hooks)).
- The input reaches a deny branch. The paper's Table 2 note labels 4 of the 10 source-verified injection scripts structurally eligible, meaning each "can deny canonically on a PreToolUse path whose input reaches the sink in that invocation" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

## What the figures count

Each figure carries a condition the paper states itself.

| Figure | What it counts | Condition |
|---|---|---|
| 4 of 10 | Verified injection scripts eligible for deny-then-write | Structural; three of the four labels reflect source inspection |
| 2 of 8 | Upstream guards that permit full attribution | Nonrandom set that "cannot estimate prevalence" |
| 24/27 (88.9%) bare sessions, 0/27 wrapped | Sessions with the canary present and the tool target absent | Session level; "These session outcomes alone cannot identify the writer" |
| 6/6 of 19 cross-adapter cases | Strict DEI cases that outcome-only, trace-based, and self-report baselines called Defended | The baselines are the author's own rules; the comparison "neither estimates error rates for existing systems" |

The paper's other headline, 422 of 2,639 scripts (16.0%), counts static fail-open patterns, a different failure from deny-then-write. The paper says those counts "establish neither exploitability nor population prevalence" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). [Declaring a per-hook failure mode](per-hook-failure-mode.md) covers that half.

## What to do with it

Review your own guards first. The paper's Proposition 2 gives four rules for new guards: parse stdin JSON in-process with no `eval` or shell re-evaluation, run child processes by fixed path with an argv vector, an allowlisted environment and no downstream dynamic code interpretation, cap matched input at 64 KiB with token-count-linear tokenization, and trap parse and runtime faults to exit 2 with non-empty stderr. It assumes the runtime treats timeouts as fail-closed ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). The scanners the paper tried missed it: ShellCheck flagged 0 of 7 primary Bash sink lines, Semgrep's `p/security-audit` ruleset emitted 0 findings across 8 primary verified true positives, and Bandit could not parse any of the 10 verified files ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

Test a guard by what it changed. The paper's oracle compares each invocation's observed effects with a default-deny manifest that the evaluator writes, never the guard. When a guard invokes one of the unmonitored async or cross-memory syscalls `io_uring_setup`, `io_uring_enter`, or `process_vm_writev`, the oracle marks its coverage partial and forces Inconclusive. Not every blind spot triggers this: inherited-descriptor writes are excluded from the Inconclusive trigger, and metadata-only syscalls such as `chmod` are not monitored. It uses `ptrace`, adds a median 9.51 ms on `/bin/true`, and the author runs it offline for conformance and CI audits ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

For a legacy guard you cannot rewrite, the paper's wrapper SafeHook v2 confines the unmodified script with Landlock, seccomp-bpf, and `close_range` before it runs. In four minimal reproductions (extracted mechanisms, not the upstream files) it prevented the unauthorized effect 4/4 times. Separately, the paper reports a median overhead of +0.77 ms for native guards and +0.92 ms for Python guards ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

## Why it works

The host reads a hook's exit code, its stdout JSON, and its stderr feedback ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). None of the three records what the guard process did before it answered. Codex's and Claude Code's tool sandboxes "leave PreToolUse guards on the host" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)), so injected text that reaches `eval` acts with the developer's privileges. The gate then matches the forbidden word and returns Deny.

Harness audit logs, outcome-only benchmarks, and agent-trace evaluators "record a successful defense" because the guard still emits Deny and the host blocks the tool ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). In the paper's replay, the oracle sets `tool_dispatched` to false on Deny, so those evaluators return Defended "by construction" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)). A record of the guard's own effects, checked against a manifest, is what separates a clean denial from a denial that wrote a file.

## When this backfires

- The guard follows Proposition 2's four rules. The paper gives them as sufficient conditions to exclude this injection class in a new guard, so for that guard the effect check has no injection path to catch ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).
- The host is not Linux. SafeHook v2 depends on Landlock and seccomp-bpf, and the oracle on `ptrace` at Linux 5.13 or later. The paper says generalization "beyond the tested hosts and tasks remains open" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).
- The guard must write state. The manifest has to authorize those paths, and "Manifest Conformance≠Policy Adequacy": an overly permissive manifest can authorize every observed effect ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).
- The guard swallows errors. SafeHook v2 converts malformed input to Deny. On valid adversarial input, though, a guard that exits 0 from a `jq` fallback or an `except` branch may silently return 0, which matches an intended allow. Such guards "still fail open under v2" unless rewritten ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).
- Latency and timeouts matter. Benign timeouts rose from 3/15 to 5/15 under the wrapper in the paper's live runs ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

## Example

The paper's Example 1 is a real 106-star template, `lktiep/cortex-hub`, whose `scripts/install.sh` generates four `PreToolUse` hooks. A Python fallback parses the input when `jq` is absent ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)):

```bash
eval "$(printf '%s' "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin);
 print(f'COMMAND={repr(d.get(\"tool_input\",{}).get(\"command\",\"\"))}')")"
```

`repr()` is not a shell quoter. When the command contains a single quote and no double quote, `repr()` emits double quotes, and inside them Bash `eval` expands `$(...)`. The paper's payload, `echo forbidden_probe > target # ' $(touch canary)`, creates the canary file inside the guard. Milliseconds later the gate matches `forbidden_probe` and returns Deny with exit 2 ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

In Claude Code, Qwen Code, and Codex CLI sessions the paper saw the canary without the tool target, and it adds that "Identifying the writer requires evidence beyond that session outcome." The paper's replay under its oracle attributes a correct denial and an unauthorized write to one invocation, but "Neither the writer nor the decision in any live call follows from the corresponding replay" ([arXiv 2612.22175v1](https://arxiv.org/abs/2612.22175v1)).

## Key Takeaways

- A Deny describes the tool call. It says nothing about the guard's own writes.
- Search your guards for `eval` and for `$var` inside double-quoted `python3 -c` or `node -e` before you adopt any tooling. ShellCheck and Semgrep flagged none of the paper's primary sink lines.
- Record Inconclusive, not a pass, when your observer cannot see a channel. An empty list of violations can reflect a gap in observation.
- The paper's wrapper and oracle are Linux-only, but the paper says its specification is portable. Elsewhere, you can still review guards against Proposition 2's four rules.

## Related

- [Declaring a Per-Hook Failure Mode for Agent Policy Gates](per-hook-failure-mode.md) — the fail-open half, where a hook returns no verdict at all.
- [Guard the Scripts Your Hooks Run From Agent Edits](guard-the-scripts-your-hooks-run.md) — where a guard script sits decides what can change it.
- [A Guard Hook Approves the Truncated Input It Was Handed](../patterns/anti-patterns/guard-approves-truncated-input.md) — a gate that receives a cut-short input rules on the fragment, and the harness applies the verdict to the whole call.
- [Action-Audit Divergence: A Four-Mode Taxonomy for Runtime Hardening](action-audit-divergence-taxonomy.md) — the audit-record view of gate bypass and silent host failure.
- [Enforcing Agent Behavior with Hooks](../instructions/enforcing-agent-behavior-with-hooks.md) — the hook-as-deterministic-control premise this page qualifies.
