---
title: "Delegated Run State in MCP Tool Responses"
description: "A delegating MCP tool takes a request key, returns a state version, ranked failures, and stop status so a polling model picks its next call. One vendor, local replays."
tags:
  - tool-engineering
  - mcp
  - agent-design
  - tool-agnostic
aliases:
  - delegated run state tool responses
  - long-running MCP tool response design
last_reviewed: 2026-12-07
maturity: emerging
---

# Delegated Run State in MCP Tool Responses

> A tool that delegates long-running work returns the state its caller needs for the next call, when the model itself polls.

Canonical web edition: https://agentpatterns.ai/tool-engineering/delegated-run-state-tool-responses/ · CC BY 4.0

The design applies when the calling model picks each next call, the client does not run MCP Tasks polling for it, and the server keeps run state between calls ("ABC keeps the run on the server."). The run must also outlive one call and have side effects, such as opened pull requests, that someone may need to undo. Its source is one vendor's account of one product, Sourcegraph's Agentic Batch Changes (ABC). The post's stale-status failure comes from a local replay, and the post prints no success rates, latency, or cost ([Sourcegraph](https://sourcegraph.com/blog/your-mcp-server-has-a-user-experience)).

## The response contract

Each row is a behavior Sourcegraph reports for ABC. The post describes them in prose and prints no response schema.

| Need | What the server does |
|---|---|
| Start retry | Keeps the run on the server, which makes the start [idempotent](../patterns/agent-design/idempotent-agent-operations.md). After a lost `start_batch_change` response, "retrying with the same `request_key` and identical input returns the existing run instead of starting another." |
| Wait | Puts a version in each state response. The caller sends it back to wait for a change, up to 50 seconds. Tool instructions say "An unchanged version or an expired wait is not completion." |
| Failure ranking | Prioritizes publication failures when fitting the response to a size budget, and tells the client to verify PR links before reporting success. Workspaces, diffs, and logs get separate reads. |
| Questions | With compatible clients using MCP 2026-07-28 or later, requests form elicitation through an `input_required` response. A `decline` or `cancel` records no answer and leaves the question pending. ABC offers a chat fallback and tells the client not to reopen the same form repeatedly. |
| Stop | Makes closing PRs an explicit option. A successful stop call acknowledges queued cleanup. Later reads report whether cleanup is running, stalled, or has left PRs open. |
| Blocked stop | Guidance tells the caller to explain that the stop did not run, to respect a user's decline, and not to bypass the block through another tool. |

## Why it works

The post describes "a caller that chooses its next action from the information we return", so the response has to carry what that action depends on. The post names the gap: "the user's task, the calling agent's turn, and ABC's background work end at different times." A version separates waiting from finishing: "An unchanged version means no new state was returned; the caller still needs to inspect whether work remains."

Ranking matters because a size budget forces cuts. The post warns: "Cutting text without regard to its meaning could remove the failure while leaving the older answer intact." The per-retry timer follows the same logic: "The age of the original stop cannot tell the caller whether a new attempt is still making progress."

The causal claim, that this text changes what the model does, rests on the vendor's account and on replays. The post reports no controlled measurement.

## Where it meets the MCP Tasks extension

The Sourcegraph post does not mention the Tasks extension. SEP-2663 (Status: Final) covers overlapping ground at the protocol level, and the two differ in who drives the wait.

| Concern | Sourcegraph design | Tasks extension ([SEP-2663](https://modelcontextprotocol.io/seps/2663-tasks-extension)) |
|---|---|---|
| Waiting | Versioned read, up to 50 seconds, tool text tells the model to keep reading | "Clients poll for task completion by sending `tasks/get` requests", and clients "SHOULD respect the `pollIntervalMs`" |
| Stopping | Acknowledges queued cleanup after a successful stop call, reports state on later reads | "Cancellation is cooperative", and "Eventual transition to `cancelled` is not guaranteed" |
| Repeated question | Tells the client not to reopen the same form repeatedly | Clients "SHOULD deduplicate `inputRequests` keys across consecutive polls" |

Three differences matter when you choose.

- With Tasks, a client can "transparently drive the polling flow internally and surface only the final, completed result." The model then sees only the result, so tool text aimed at the model has nothing to act on.
- The elicitation spec says servers "MUST handle cases where the user declines or cancels the elicitation" and gives "prompt again later" as an example for cancel. Sourcegraph's rule against reopening the same form repeatedly is a server policy choice, not a spec requirement ([elicitation spec, draft](https://modelcontextprotocol.io/specification/draft/client/elicitation)).
- The input mechanisms differ. In Sourcegraph's flow the client "retries the tool call with the answers". For Tasks, the SEP says `inputRequests` are "surfaced via `tasks/get` and fulfilled via `tasks/update`, not via retries of the original method." Do not read one as the other.

## When this backfires

- The client negotiates Tasks and drives `tasks/get` itself. A custom versioned wait is then a second path beside the standard one, and the instruction to continue reading has no model to act on it.
- The run finishes inside one call. A request key, a version, and stop semantics add response fields and instruction tokens for no gain.
- The server cannot keep run state, as with a stateless handler or a stdio process that dies with the session. The request key and the version both point at server-side state, so a retry cannot return the existing run.
- The tool has no side effects beyond read-only progress. The post ties the several meanings of "stop" to the point where an agent has opened pull requests.
- Your responses stay within the size budget. The separate reads exist because "a large run cannot return every detail at once". Ranking current failures over older answers still applies, because the post uses it against stale status.
- The model ignores tool instructions. The "not completion" line is prose, and the post reports no measurement that models follow it.
- The client does not show the form. In Sourcegraph's tests with Conductor 0.92.1, "the client returned `decline` without displaying the form", and ABC left the question pending and offered a chat fallback.

## Example

Sourcegraph's local replay of a publication failure shows why ranking matters. The post reports two reads of one run.

| Read | What ABC returned |
|---|---|
| First | Latest message: "Publishing now. No errors so far." |
| Next | A report of missing publication permissions |

"Claude used the newer status to explain that no draft PRs had been created." The fix was to rank current failures first and to tell the client to verify PR links before it reports success. The post calls this a local replay.

A stop with open PRs shows the timer rule. Cleanup can fail on its own, so a fresh cleanup attempt "could be reported as stalled because the timeout still referred to the original stop." Sourcegraph now measures each retry against its own five-minute cleanup window.

## Key Takeaways

- Decide who polls before you adopt this. If the client drives `tasks/get`, use the extension. If the model polls, this contract fills the gap.
- Put the "not completion" rule in the tool instructions, then test it on the clients you target. The source offers no measurement.
- Rank failures above older status before any truncation, and give the supporting detail separate reads.
- Define "stop" per side effect, and time every cleanup retry from its own start.
- Pick a decline and cancel policy and say it in the tool text. The spec leaves it open.

## Related

- [MCP Tasks in Claude Code: Background Calls and When to Wait](../tools/claude/mcp-tasks-background.md) — how one client handles the Tasks side of this choice
- [MCP Elicitation: Servers Requesting Structured Input Mid-Task](mcp-elicitation.md) — the form request that this design wraps in a pending state
- [Tool Operability: Interfaces That Survive a Lost Response](../patterns/agent-design/tool-operability-lost-responses.md) — the lost-response problem behind the request key
- [Graceful Tool-Output Truncation: The PARTIAL Signal](graceful-tool-output-truncation.md) — the size-budget side, with a continuation handle
- [MCP Server Design: Building Agent-Friendly Servers](mcp-server-design.md) — naming, schema, and error checklist for the same server
