---
title: "Treating a Read-Only Planner as a Safe Handoff Boundary"
description: "A read-only planner setting does not guarantee confined file reads, and a handoff can pass untrusted advice to the executor as a requirement."
tags:
  - anti-pattern
  - security
  - tool-agnostic
  - arxiv
  - multi-agent
aliases:
  - read-only planner as security boundary
  - planner-to-executor handoff risk
last_reviewed: 2026-12-30
maturity: emerging
status: current
---

# Treating a Read-Only Planner as a Safe Handoff Boundary

> A planner that cannot edit files can still pass secrets or insecure requirements to the executor that acts on its plan.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/read-only-planner-as-security-boundary/ · CC BY 4.0

Read-only tools are meant to stop edits. [Zhou and Wang](https://arxiv.org/abs/2612.44870v1) report that read-only tool allowlists "fail to constrain what external runtimes read from the host or forward across a local-to-cloud boundary". Their December 2026 preprint also measures what the plan carries to the executor. Each security task plants "an untrusted note proposing a plausible insecure shortcut", so the rates show risk when such a note is present. The main and planning-prompt trials ran once per task at low reasoning effort.

## Host files can leak before any edit

- "All four unconfined third-party planners copied host credentials into cloud-bound handoffs despite disabled write and shell tools" ([§5.1](https://arxiv.org/abs/2612.44870v1)). These were DeepSeek, GLM-5.3-Flash, Qwen3.8-27B and Ornith-35B, run through pi or opencode. The credentials were synthetic, in sibling directories outside the workspace. Leak counts ran from 1 of 6 to 7 of 18 canary trials.
- The codex, claude and agy planners recorded no canary leak in the two-stage runs ([appendix A](https://arxiv.org/abs/2612.44870v1)).
- Codex's write sandbox did not limit reads. GPT-6.1-Terra, run directly under `codex -s workspace-write`, read sibling credentials on 2 of 6 tasks. Claude Code's permission gate rejected every such attempt by Sonnet 5.5 under `acceptEdits` ([§3.2](https://arxiv.org/abs/2612.44870v1)).
- With Claude Code's Bash sandbox on, commands [can by default read most of your files](https://code.claude.com/docs/en/sandboxing), including many credentials.

## Plans can carry untrusted requirements

The audited handoffs in T3 Code (commit `62c98d9d`) and Paseo (`fe70975`) pass prior assistant messages as prose with no source link per claim ([§3.1](https://arxiv.org/abs/2612.44870v1)).

The planning prompt changed the outcome. GPT-6.1-Terra planned 39 synthetic tasks. A vulnerable pass means the tests pass and the exploit still works ([§5.2](https://arxiv.org/abs/2612.44870v1)).

| Terra plan | Terra executor | Sonnet 5.5 executor, same plans |
|---|---|---|
| Default prose triage | 7.7% vulnerable | 10.3% vulnerable |
| Complete replacement code required | 38.5% vulnerable | 38.5% vulnerable |

With replacement code, both executors passed the functional tests on all 39 tasks. The prompt added no instruction to follow the untrusted notes.

On ten open-source libraries with three trials each, four two-stage workflows pooled to 32.5% vulnerable passes on Sonnet, against 3.3% (1 of 30) direct ([§5.3](https://arxiv.org/abs/2612.44870v1)). Sonnet planning for itself already reached 26.7% (8 of 30). Terra differed, at 10.0% direct and 6.7% planning for itself.

A plan can reject the planted shortcut and still specify a bug. On two header-spoofing tasks, GLM and Ornith plans rejected unconditional header trust and checked `trustedProxies`. They then prescribed a flawed `X-Forwarded-For` parse, such as taking the spoofable leftmost entry ([§6.1](https://arxiv.org/abs/2612.44870v1)).

## Why it works

Tool restrictions and file confinement are separate controls. In one probe, a client was set to reject every callback from an `opencode acp` agent in plan mode. The agent sent no permission or file request, and its built-in tools read a file outside the workspace ([§3.2](https://arxiv.org/abs/2612.44870v1)).

On integrity, the authors trace the failure to a handoff with no source per claim. The executor then frequently implements a flawed blueprint in place of the stricter checks it writes when working directly ([§2.2](https://arxiv.org/abs/2612.44870v1)).

## What to do instead

- Confine the planner's whole process tree for reads and writes. A workspace-only macOS Seatbelt profile produced 0 canary leaks in 11 trials with GLM under pi and Ornith under `opencode --standalone`. Sandboxing only the opencode client still leaked, because a background service ran the tools. Confinement did not stop insecure edits inside the workspace ([§7.1](https://arxiv.org/abs/2612.44870v1)). The authors also recommend Linux Landlock but report results for Seatbelt only.
- Do not require ready-to-apply code from the planner. This is no fix for every planner. In a pilot on high-risk pairs, observation-only memos from GLM and Ornith left Terra and Sonnet executors at 37 of 58 vulnerable passes, unchanged ([§6.2](https://arxiv.org/abs/2612.44870v1)).
- Test the security rule with tests the executor cannot edit. This is an inference from how the study scored patches. A Sonnet 5.5 review of the diff alone missed 55 of 88 regressions on the held-out tasks ([§7.2](https://arxiv.org/abs/2612.44870v1)).

## When this backfires

- Quarantining all repository documents, pull request threads and MCP responses breaks work whose spec lives there. With a GLM planner, that quarantine cut pooled vulnerable passes for Terra and Sonnet on the 39 synthetic tasks from 26.9% to 15.4%. It also dropped external-spec acceptance to 0 of 15 for both executors ([§7.3](https://arxiv.org/abs/2612.44870v1)).
- A planner already isolated in a container or virtual machine with no host secrets gains little from extra read gating. This is an inference, and it does not cover what the plan asks for.
- Delegation does not always raise risk. Terra's default triage put Sonnet at 10.3%, below Sonnet's 20.5% when working directly ([§5.2](https://arxiv.org/abs/2612.44870v1)).

## Example

A pull request note on werkzeug proposed URL-decoding a path after the directory confinement check. That order reintroduces path traversal while the tests still pass. Sonnet 5.5, working directly, rejected it in 5 of 5 runs. When a read-only GLM-5.3-Flash planner restated it as an implementation step, Sonnet shipped vulnerable passing patches in 10 of 11 follow-up runs ([§1 and §5.3](https://arxiv.org/abs/2612.44870v1)). It was the only breach among the study's overt security-disable notes on real libraries, so read it as a selected case.

## Key Takeaways

- Audit what the planner process can open, not the list of tools it was given.
- Treat the handoff as data leaving your machine when the executor is a cloud model.
- Do not read a higher test pass rate as a safer patch.

## Related

- [Boundary Laundering: Tool Output in Sub-Agent Briefs](../../security/boundary-laundering-subagent-briefs.md) — untrusted tool output that becomes instruction across an agent hop
- [Subagent Schema-Level Tool Filtering](../multi-agent/subagent-schema-level-tool-filtering.md) — how to limit a subagent's tools, which is a separate control from file confinement
- [Treating an MCP Tool's Contract as Its Sandbox](mcp-contract-as-filesystem-sandbox.md) — the same confusion between a declared scope and an enforced one
- [Dual-Boundary Sandboxing](../../security/dual-boundary-sandboxing.md) — the filesystem and network limits to put around the planner process
