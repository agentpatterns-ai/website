---
title: "Guard-Executor Parse Differentials: Check the Call That Runs"
term: "Guard-Executor Parse Differential"
description: "A guard that decodes tool-call arguments apart from the tool can judge a different call. Where the readings split, and where to attach the check."
tags:
  - security
  - agent-design
  - tool-agnostic
  - arxiv
  - testing-verification
aliases:
  - tool-call smuggling
  - tool-call argument parse differential
last_reviewed: 2027-01-02
maturity: emerging
status: current
---

# Guard-Executor Parse Differentials: Check the Call That Runs

> A guard that decodes tool-call arguments separately from the tool can judge a different call from the one that runs.

Canonical web edition: https://agentpatterns.ai/security/guard-executor-argument-parse-differential/ · CC BY 4.0

A guard-executor parse differential is a gap between the argument values a policy check reads and the values the tool receives. Tool-call arguments travel as JSON text, and the framework and the guard can each decode them ([Shaw, arXiv:2612.50997v1](https://arxiv.org/abs/2612.50997v1)). The gap can open when the guard sits at a gateway, runs in another language, reads before schema validation, or is a script hook. Checking the validated object the tool receives avoids the second decode.

## Where the readings split

Shaw served 101 constructed argument strings to 14 agent stacks (9 Python, 5 TypeScript) from a mock model. The counts describe that corpus and one reference policy. They are not incidence rates, and one measured guard is the author's own ([Shaw, §1 and §7](https://arxiv.org/abs/2612.50997v1)).

- Frameworks accepted between 36 and 75 of the 101 strings.
- Frameworks disagreed on the executed value for 24 strings, and 6 of those changed the policy decision. For `{"amount": "250", "to_account": 1001}`, 6 frameworks delivered a value the policy allows, 2 delivered the string, which it denies, and 6 refused the call.
- A policy on a JavaScript parse in front of a Python tool allowed 9 calls that should be denied, one in each of 9 frameworks. All came from one string. A Python parse produced no such bypass under strict rules, where a constrained field must be present and well typed.
- In LangChain.js, `{"__proto__": {"path": "/etc/passwd"}}` gave the tool an ordinary `path` field that the `wrapToolCall` hook did not see. A rule that checks `path` only when present would allow the call. LangChain judged the report not an exploitable vulnerability in its own code.
- Bare parsers failed to read between 39 and 86 executed calls, counted as framework-and-string pairs. Most were lenient syntax that a framework repaired.

A second preprint names the attack tool-call smuggling: "the guard approves one call, the executor runs another, and the audit log records the approved one" ([Santos-Grueiro and Romero-Ruiz, arXiv:2611.30624v1](https://arxiv.org/abs/2611.30624v1)). The same class of split appears in shipped code. Before v1.3.1 the MCP Go SDK matched JSON keys without regard to case ([GHSA-wvj2-96wp-fq3f](https://github.com/modelcontextprotocol/go-sdk/security/advisories/GHSA-wvj2-96wp-fq3f)).

## Where to attach the check

Across 14 hook positions in Shaw's runs, 502 of 746 observations equaled the executed value. Only three positions matched every time, and each runs after validation, for example Pydantic AI's `before_tool_execute`. Six positions read before validation. They produced 36 over-blocks under strict rules and no bypasses ([Shaw, §4.3](https://arxiv.org/abs/2612.50997v1)).

- Attach the check after schema validation, to the object the tool receives, and confirm what your hook is handed.
- Treat a command hook as another decode. Claude Code passes a command hook its input as JSON on stdin ([hooks reference](https://code.claude.com/docs/en/hooks)), so your script parses text again. Neither preprint measured Claude Code, Copilot, or Cursor.
- Deny when a tool with parameters yields no arguments, and test the guard with a call it must deny. In Shaw's study, the only guard bypasses (9) came from Agent Governance Toolkit 4.1.0, whose OpenAI Agents hook filtered an empty mapping. The project's repository has since [changed the hook](https://github.com/microsoft/agent-governance-toolkit/commit/3483c7f18b) to read the arguments.
- Decide what an unparseable call means. Failing open leaves it ungoverned, and failing closed causes an outage ([Shaw, §6](https://arxiv.org/abs/2612.50997v1)).

## Why it works

JSON leaves some choices to each parser, such as which copy of a repeated key counts ([Santos-Grueiro and Romero-Ruiz](https://arxiv.org/abs/2611.30624v1)). Frameworks add coercion, repair, and prototype handling on top ([Shaw, §1](https://arxiv.org/abs/2612.50997v1)). A verdict on one decode therefore does not settle what another decode yields. Giving the guard the executor's own object removes the second reading.

Across processes the object has to become bytes again. Santos-Grueiro and Romero-Ruiz recommend that the guard forward what it approved, in a canonical form with only the approved schema's fields and each key once. In their four test scenarios, checking at the guard but forwarding the original bytes failed every time. Parsing each call once, JSON text included, and passing only the approved call on, sealed in transit, stopped every attack they built. Their guard policies and some executors were their own constructions ([§5.5 and §6](https://arxiv.org/abs/2611.30624v1)).

## Example

One of Shaw's constructed fixtures puts 2^54 on the account allow-list and sends 2^54+1 ([§4.4](https://arxiv.org/abs/2612.50997v1)).

**Before** — a JavaScript check in front of a Python tool:

```text
argument text:      18014398509481985
guard, JSON.parse:  18014398509481984   allowed
tool,  json.loads:  18014398509481985   not on the allow-list, runs anyway
```

**After** — the account travels as a string, and the allow-list holds strings:

```text
argument text:      "18014398509481985"
guard, JSON.parse:  "18014398509481985"   denied
tool,  json.loads:  never called
```

Shaw's advice is to parse in the tool's runtime or to carry big integers as strings ([§6](https://arxiv.org/abs/2612.50997v1)).

## When this backfires

- You cannot reach the tool, as with a hosted tool or a third-party MCP server. Santos-Grueiro and Romero-Ruiz advise a gateway guard to forward the call it approved, in canonical form, instead of the bytes it received.
- The guard and the tool already share one in-process object. JSON text inside a string argument is still parsed a second time. Santos-Grueiro and Romero-Ruiz found that a shared parse which skipped it let attack copies through ([§5.5](https://arxiv.org/abs/2611.30624v1)).
- Strict rejection sits in front of a repairing framework. Calls that ran before now fail.
- Your threat is only a model talked into the split. In the ten models Santos-Grueiro and Romero-Ruiz tested, no repeated or disguised key reached the call itself where they could see it. The models did copy such keys into JSON text inside a string argument ([§5.4](https://arxiv.org/abs/2611.30624v1)). The authors call that filtering a property of the models and APIs they tested.
- You expect frequent bypasses. In Shaw's data the decodes mostly agreed, and every strict parser bypass came from one cross-language integer. Shaw says a gateway should treat its decision as advisory or re-check at the tool.

Both sources are preprints, and neither measures how often production agents send these shapes.

## Key Takeaways

- Ask of each guard which object it reads, and in which language. A "pre-tool" name does not tell you.
- Log what the tool received beside what the guard approved, to find splits after the fact.
- Decode any audit encoding before matching rules. The measured version of Shaw's own system matched rules against tagged values and over-blocked. Shaw argues, without measuring it, that a block-list would fail open.

## Related

- [Enforce a Tool's Documented Argument Limits in the Tool](tool-enforced-argument-semantics.md) — the in-tool check, which reads the value that runs
- [Parser-Versus-Shell Evasion in Command Permission Checks](parser-versus-shell-permission-evasion.md) — the same split between checker and executor, for shell command text
- [Closed-World Tool Call Resolution Before the Permission Gate](closed-world-tool-call-resolution.md) — resolve the tool name before the gate judges its arguments
- [Hybrid Deterministic + Semantic Authorization for Agent Tool Calls](hybrid-deterministic-semantic-tool-authorization.md) — boundary checks that still depend on which arguments they read
