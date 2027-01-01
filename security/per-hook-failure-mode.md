---
title: "Declaring a Per-Hook Failure Mode for Agent Policy Gates"
term: "Per-Hook Failure Mode"
description: "A hook that breaks is a third outcome beside allow and deny. Declare it per hook: fail closed on a verdict gate, fail open on an advisory check."
tags:
  - security
  - hooks
  - agent-design
  - tool-agnostic
aliases:
  - fail-closed hook callbacks
  - hook failure mode declaration
  - onFailure block for hooks
last_reviewed: 2026-12-15
maturity: emerging
---

# Declaring a Per-Hook Failure Mode for Agent Policy Gates

> A gate that breaks renders no verdict, so decide each hook's failure mode rather than inheriting the harness default.

Canonical web edition: https://agentpatterns.ai/security/per-hook-failure-mode/ · CC BY 4.0

A hook allows, denies, or renders no verdict at all because the script is missing, an import throws, the endpoint is unreachable, or the process runs past its timeout. Command, HTTP, and `mcp_tool` hook failures in Claude Code usually let the action through. Cursor also defaults to fail-open for crashes and timeouts. Copilot CLI's answer depends on how the hook is wired. Claude Code states its default in one line: "On most events, when a hook fails or times out, Claude Code still carries out the action" ([Claude Code hooks](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)). Leaving the default in place is a decision.

## When a hook earns fail-closed

Two questions decide it, both about the one hook in front of you.

Does this hook render a verdict? A deny rule, a secret scan, or a merge gate exists to stop something, so its silence is a gap. A formatter or a style notice has nothing to protect. Cursor scopes its own recommendation the same way, naming security-critical MCP-execution hooks rather than hooks in general ([Cursor hooks](https://cursor.com/docs/agent/hooks#beforeshellexecution-beforemcpexecution)).

Can the person who hits the block fix it? The error message is the only thing between a stopped action and someone deleting the hook. Claude Code's block message carries the interpreter's own output, so a missing script surfaces as a module-resolution trace ([Claude Code hooks](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)). That reads as a fix to the hook's author and as noise to everyone else. Write the reason first, then set the field.

## What counts as a failure

For Claude Code command, HTTP, and `mcp_tool` hooks with `onFailure: "block"`, six things count as a failure: a hook that cannot start, an exit code other than 0 or 2, an HTTP error, an MCP failure, a timeout, and output that fails JSON parsing or schema validation ([Claude Code hooks](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)). An MCP failure is an `mcp_tool` hook whose "server isn't connected, or its tool returns an error". Three of them are easy to miss. A timeout counts, which turns a slow dependency into a stopped agent. An unexpected exit code counts "even if it printed JSON that allows the action, such as `permissionDecision: "allow"`". So a hook that exits 1 to warn starts blocking the day the field goes on. Have it exit 0 where it only warns. On an `mcp_tool` hook, with `"block"` set on an event such as `PreToolUse` or `UserPromptSubmit`, "a non-empty answer also counts unless it's `{}` or JSON that sets a hook output field other than `reason`", so a server that answers in plain text blocks every call. The [hook catalog](../tool-engineering/hook-catalog.md) covers the exit-code semantics underneath this.

## Where each harness puts the choice

The three harnesses disagree about who owns the decision.

| Harness | Default | Where the choice lives |
|---|---|---|
| Claude Code | Fail open on most events | `onFailure: "block"` per hook, added for command and HTTP hooks in 2.1.295, extended to Agent SDK hook callbacks in 2.1.317 ([changelog](https://code.claude.com/docs/en/changelog#2-1-317)), and to `mcp_tool` hooks in 2.1.328 ([changelog](https://code.claude.com/docs/en/changelog#2-1-328)). From 2.1.353, `mcp_tool` hooks block in some cases when their server's connection or session is lost, unless set to `"continue"` ([changelog](https://code.claude.com/docs/en/changelog#2-1-353)) |
| Cursor | Fail open | `failClosed: true` per hook, default `false`; unavailable on hooks configured from the dashboard ([Cursor hooks](https://cursor.com/docs/agent/hooks#cloud-distribution-enterprise-only)) |
| Copilot CLI | Mixed, fixed by transport | No per-hook field. A command `preToolUse` hook fails closed on a crash or non-zero exit; its timeouts and every HTTP `preToolUse` failure fail open ([hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference#hook-event-input-payloads)) |

A fault-injection audit of six agent harnesses reports that "four core modes fail open at 100% everywhere expressible" ([arXiv 2612.16477v1](https://arxiv.org/abs/2612.16477v1)). The author induces the failures synthetically and does not measure how often hooks fail in the field. The same paper reports that "Codex CLI and Qwen Code require non-empty stderr alongside status 2", so on those two a silent exit 2 does not block.

The 2.1.317 release adds a declarative failure choice for Agent SDK callbacks ([changelog](https://code.claude.com/docs/en/changelog#2-1-317)). An Agent SDK callback runs inside the host process, and the SDK's advice for an HTTP logging callback is: "Catch errors inside your hook instead of letting them propagate." ([Claude Agent SDK hooks](https://code.claude.com/docs/en/agent-sdk/hooks#make-http-requests-from-hooks)). A `try/catch` that catches a policy-check error and returns no denial leaves that check unenforced. Review callback bodies as well as configuration.

The cited SDK example catches errors in an advisory `PostToolUse` logger; it does not implement a policy gate. SDK callback timeouts already block `PreToolUse` calls ([SDK timeout reference](https://code.claude.com/docs/en/agent-sdk/hooks#hook-timeout)). A second event has that default: a `UserPromptSubmit` callback that times out blocks the prompt, "because a callback there can be acting as a policy gate that must not fail open" ([Claude Code hooks](https://code.claude.com/docs/en/hooks#userpromptsubmit)). The Agent SDK hooks page does not document the new field as of 3 November 2026, so the changelog is its only source.

## Code Mode scripts

Code Mode, the experimental opt-in where Claude writes JavaScript to call its tools ([Claude Code changelog 2.1.323](https://code.claude.com/docs/en/changelog#2-1-323)), sends each call in a script through your `PreToolUse` hooks. The Code Mode page says "Each tool call in the code goes through your deny and ask permission rules and PreToolUse hooks" ([Code Mode](https://code.claude.com/docs/en/code-mode#permission-checks)). So a guard hook sees scripted calls, and its failure mode applies to them.

Release 2.1.329 (19 November 2026) changed what an error does there. The entry reads: a `PreToolUse` hook that errors "no longer refuses" a script's tool call, "as outside Code Mode", and a command, HTTP or MCP tool hook that must refuse takes `"onFailure": "block"` ([changelog](https://code.claude.com/docs/en/changelog#2-1-329)). A guard that leaned on the old refusal now lets scripted calls through when it crashes. Set the field on it, as you would for a direct call.

The Code Mode page agrees for `command` and `http` hooks. As of 20 December 2026, its table for v2.1.329 or later says that with `onFailure` unset, a hook that fails other than by timing out "Goes on to permission checks, with rare exceptions" ([Code Mode](https://code.claude.com/docs/en/code-mode#tool-call-ran-after-a-hook-failed)). The table does not cover `mcp_tool` hooks, so test those on your own version.

Timeouts are a separate case. The same page says a hook that times out refuses the call, on a call from code and on any other tool call once Claude has run code in the session ([Code Mode](https://code.claude.com/docs/en/code-mode#tool-call-refused-by-a-hook)). The 2.1.329 entry names errors, not timeouts. The page's table shows that with `"onFailure": "continue"` on a `command` or `http` hook, the call goes on to permission checks after a timeout or another failure ([Code Mode](https://code.claude.com/docs/en/code-mode#tool-call-ran-after-a-hook-failed)).

To test a guard, point its `command` at a missing script, ask Claude to run a Bash call from a Code Mode script, and check whether the call ran. If Claude reports a refusal, the page says to ask it for the error text.

## Why it works

The two failure directions are not detected on the same timescale. Saltzer and Schroeder named the asymmetry in 1975: "A design or implementation mistake in a mechanism that gives explicit permission tends to fail by refusing permission, a safe situation, since it will be quickly detected. On the other hand, a design or implementation mistake in a mechanism that explicitly excludes access tends to fail by allowing access, a failure which may go unnoticed in normal use" ([Saltzer and Schroeder](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html)).

A broken fail-open gate is the second case. It emits a transcript notice and a successful tool call, and the successful call is the part a developer sees, so the gap lasts as long as nobody reads notices. A broken fail-closed gate stops the action, and the person waiting reports it. The field does not make a gate more accurate. It moves the cost of the gate's own breakage from an unobserved security gap to an observed interruption.

## When this backfires

Fleet-deployed hooks with a network dependency are the clearest case against hardening. Timeouts count as failures, so one slow endpoint stalls every session at once. GitHub declines to make this case fail-closed at all, holding that "a slow or unreachable hook must not silently block tool calls or work, even when the hook was deployed by an administrator as policy" ([hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference#exit-codes-for-command-hooks)). A vendor is arguing against hardening its own hook system.

Some events ignore the field. `onFailure` has no effect on `Stop`, `SubagentStop`, `TaskCompleted` and `TeammateIdle`, nor on background command hooks that set `async` or `asyncRewake`, because "exit code 2 on these events sends Claude back to keep working, and Claude can't repair a hook that won't run" ([Claude Code hooks](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)). Hardening a stop-class gate buys nothing and looks like it bought something.

Sometimes the hook was never the real control. Anthropic's own reference tells readers to use the permission system "rather than a hook to enforce a hard allow or deny" ([Claude Code hooks](https://code.claude.com/docs/en/hooks#bash-if-matching)). Where a sandbox, a permission rule, or branch protection already blocks the outcome, a hardened hook adds interruptions and no coverage.

Neither mode catches a gate that answers wrongly without erroring. A hook handed a silently truncated input starts, finishes in time, and returns a well-formed allow, so no failure mode applies. [A guard hook approves the truncated input it was handed](../patterns/anti-patterns/guard-approves-truncated-input.md) covers that case.

A few failures block whatever you configure. Claude Code 2.1.288 changed `PreToolUse` and `PermissionRequest` matcher and serialization failures from skipped to blocked ([changelog](https://code.claude.com/docs/en/changelog#2-1-288)), and Cursor permission hooks block invalid JSON or invalid responses even with `failClosed: false` ([Cursor hooks](https://cursor.com/docs/agent/hooks#per-script-configuration-options)).

## Example

A Claude Code `PreToolUse` gate that blocks Bash when its own script will not run ([Claude Code hooks](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js"],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

Delete `check-command.js` and an `ls` call is refused rather than run. The documented error reads `failed; blocking because onFailure is "block"`, followed by node's own error output. Without the field, the same missing script is a non-blocking error and `ls` proceeds. In Cursor the equivalent is `"failClosed": true` on the hook definition.

## Key Takeaways

- Set the failure mode on each hook as you write it. Every one of the three harnesses lets some gate failures through unless you intervene, so an untouched default is a decision somebody has to defend.
- Audit for the inverse as well as the gap: in Claude Code a hook that exits 1 to warn becomes a blocker the day you harden it, and so does an `mcp_tool` hook on an event such as `PreToolUse` or `UserPromptSubmit` whose server answers in plain text.
- Pair every fail-closed gate with a reason that names the fix. A stack trace is not one, and a block nobody can clear gets the hook deleted.
- Check whether your event supports the field before trusting it. In Claude Code the stop-class and background hooks ignore it.
- In Code Mode, a `PreToolUse` hook that errors no longer refuses a script's call from 2.1.329. Set `onFailure: "block"` on a guard that must refuse, and test an `mcp_tool` guard on your version because the Code Mode page gives outcomes for `command` and `http` hooks only.
- In the Agent SDK, check what each error handler returns. Returning no denial after a policy-check error bypasses that check.

## Related

- [Enforced Versus Advisory Controls in LLM-Native IDEs](enforced-versus-advisory-controls.md) — where a control is evaluated decides whether the agent can argue with it.
- [Fail-Closed Remote Settings Enforcement](fail-closed-remote-settings-enforcement.md) — the same reasoning at startup scope, as one global setting rather than a per-hook field.
- [Programmatic Tool Calling](../patterns/agent-design/programmatic-tool-calling.md) — where scripted tool calls pay off, and the Claude Code Code Mode release that applies the idea.
- [Defense-in-Depth Agent Safety](defense-in-depth-agent-safety.md) — the layers beneath a hook that decide how much a fail-open window actually costs.
- [Distributing Security Controls Through the Agent Harness](harness-distributed-security-controls.md) — what happens to a control when it ships to a fleet in one install.
- [A Skill's Tool Grant Travels With Its Hooks](skill-tool-grant-travels-with-hooks.md) — what a policy should do to a tool grant when it stops that component's hooks from running at all.
- [Fall Back to the No-Hook Decision When a Permission Check Errors](hook-allow-failed-permission-check.md) — the opposite case, where the hook allows and the permission check breaks.
- [Refuse a Skill's Inline Shell Commands by Source with PreSkillShellCommand](preskillshellcommand-hook.md) — a new hook event whose blocking depends on `onFailure: "block"`.
