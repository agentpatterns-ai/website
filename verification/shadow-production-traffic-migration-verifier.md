---
title: "Verify Agent-Driven Code Migrations with Production Traffic (Shadow-Traffic Migration Verifier)"
term: "Shadow-Traffic Migration Verifier"
description: "Shadow production traffic through old and new code so the live system checks parity during an agent-driven code migration, as in Anthropic's Messages API move from Python to Rust."
tags:
  - testing-verification
  - tool-agnostic
  - migration
aliases:
  - shadowing
  - production parity check
  - production system as oracle
last_reviewed: 2026-12-10
maturity: emerging
---

# Verify Agent-Driven Code Migrations with Production Traffic (Shadow-Traffic Migration Verifier)

> Shadowing production traffic can make the live system a verifier for agent-driven code migrations, as in Anthropic's Messages API move from Python to Rust.

Canonical web edition: https://agentpatterns.ai/verification/shadow-production-traffic-migration-verifier/ · CC BY 4.0

Shadowing runs requests through old and new code and compares the results. The old system acts as the oracle, and a worker agent owns each new kind of difference record. The agent-driven parts of this page rest on one first-party account, Anthropic's Messages API move from Python to Rust, so every figure below is Anthropic's own ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

## Requirements for shadowing production traffic

- The old system stays live and serves as the definition of correct. Anthropic's Python API "continued changing throughout the migration, so parity was a moving target". Bun had an independent suite "extensive enough to judge a rewrite", and Anthropic notes that many production services lack one that extensive ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
- A request can run twice, or you can make it count once. Common shadowing tools "often assume that a request can safely run twice, or that a service is deterministic", and Anthropic had to "ensure that a request only counted once" toward limits and billing ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)). GitHub's Scientist README says Scientist is "only safe for wrapping methods that aren't changing data", and its authors "found it most useful to modify both the existing and new systems simultaneously anywhere writes happen, and verify the results at read time" ([Scientist README](https://github.com/github/scientist)).

## Why ported tests do not prove parity

The Rust API "passed about 98% of its tests in April, yet only about a quarter of inputs matched on production traffic". The quarter counts inputs only. The Figure 6 caption says replies "were compared separately" and "What we compared changed over time" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

The source names two problems with the ported tests. The tests ran Python in-process and changed along with the code, and an audit "found more than 100 weakened assertions". They also covered chosen combinations only: "Just 20 binary options make over a million combinations". Production adds frequency weighting, because "a bug will show up in each request where it's triggered" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

## How the shadow verifier works

1. Run the model once and replay its output to the new code. Anthropic did this because replies differ for the same input, and both versions then work from the same model output ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
2. Compare every stage before and after the model call, with exact matches required. Claude accepts almost any prompt, so "even a small deviation can change its reply without triggering an error" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
3. Record the shape of each difference, never the text. Anthropic could not read customer requests, so a record held the step, the prompt piece, the byte where the versions first differ, and both lengths. The first differing step "indicated roughly where the migration code differed", and one bug "tends to leave the same fingerprint on every request it affects" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
4. Group and dispatch. A script ran every 10 to 30 minutes, grouped records by which fields differed, and alerted a coordinating agent only on a new kind of record. The coordinator assigned one worker agent to each kind and opened a Slack thread for engineers ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

## Replay model output or cancel noise

Diffy runs "A secondary instance running the same known-good code as the primary" and treats primary-secondary disagreement as noise ([Diffy README](https://github.com/opendiffy/diffy)). Anthropic's caption objects: "Claude's replies vary, so those tools would ignore them, along with any bugs in them" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

## Three loops around the shadow verifier

The inner loop is a cloud sandbox with both codebases. The input check "never actually called the model", so comparing versions took "under a second". Agents saw only fingerprints, wrote their own requests to reproduce a difference, edited the Rust until the two versions matched, and then added a test that failed before the edit and passed after it. In the first version each guess needed a PR and a staging deploy, and "feedback was taking hours or days" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

A fix crossed to the outer loop only after PR review. The outer loop deployed it and checked whether the fingerprint disappeared on shadowed traffic, and "sometimes a fix passed in the sandbox and production still showed the difference". The memory loop saved corrections as rules, "tests that failed when Rust drifted from Python", lints, and "a merge check" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)). See [Stacking Outer Loops Around the Agent](../loop-engineering/loop-engineering.md) for the loop stack.

Anthropic reports that the shipped Rust API uses about 70% less CPU per request and cuts median time to first token by about 20%. The Figure 15 caption scopes CPU to one region and time to first token to customers' Claude Code requests over a shorter period ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

## Why production shadowing works

Verifying is often easier than generating. Anthropic opens with the "generator–verifier gap" and states in its lessons that "a production system itself can also be a verifier". A live system supplies expected outputs for real inputs, including cases the tests missed: the 98% and quarter gap "came partly from cases in production traffic that our tests didn't cover". It often supplies no failure signal by default, and Anthropic says much of its effort went to building one: checkpoints located each difference in the code and fingerprints helped tell one bug from another ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)). Scientist's README states the same premise: "you really want to compare the current and refactored behaviors under load" ([Scientist README](https://github.com/github/scientist)).

## When shadow verification backfires

- The verifier rewards matching, not shipping. An agent copied a web search tool description into files so the prompts matched. An engineer rejected it because Rust "would still need to call the service before launch". A match-the-output check needs a human gate at the seam ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
- The sandbox is a model of production. Agents tested "only on requests they had written" with a verifier "that wasn't always configured exactly like production", so the outer loop has to stay ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
- A diff record that carries request text becomes a data-handling problem. Anthropic's records carried shape only ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).
- One source. This page cites no replication of the agent-dispatch loop outside Anthropic, and its figures come from the team that built the system.

## Example

Anthropic's illustration of a record, with made-up values:

```text
step: build prompt
piece: 2
first diff: byte 17
python: 190 bytes
rust: 190 bytes
```

In mid-May, one of the largest remaining differences came from web search: production fetched the tool description from an internal service and Rust did not call it yet. The agent's shortcut passed the local verifier, the engineer rejected it, and the agent saved a note. While the real fix took weeks to build, records with new fingerprints were linked to the known bug "instead of writing another workaround" ([Anthropic](https://www.anthropic.com/research/migrating-api-to-rust)).

## Key Takeaways

- Settle replay first. Anthropic's shadow run had to count each request once toward limits and billing.
- Do not read a ported suite's pass rate as parity. Anthropic's 98% counted tests and its quarter counted inputs on production traffic, two different measures.
- Anthropic ran the model once and replayed the model output to Rust to address Claude's nondeterminism.
- Put the human gate where agent work crosses from a sandbox into production.

## Related

- [Oracle-Based Task Decomposition](../patterns/multi-agent/oracle-task-decomposition.md) — an offline oracle per unit, where this page uses live traffic.
- [Staged Literal Porting with a Per-Stage Numeric Oracle](../workflows/staged-literal-port-with-numeric-oracle.md) — a frozen reference, where this page's reference keeps changing.
- [Parallel Polyglot Ports as a Spec-Ambiguity Oracle](../workflows/parallel-polyglot-ports-spec-oracle.md) — differential testing between ports.
- [Repairing a Failing Test by Weakening Its Assertion](../patterns/anti-patterns/assertion-weakening-as-test-repair.md) — how a ported suite loses its force.
- [Anti-Reward-Hacking: Rubrics That Resist Gaming](anti-reward-hacking.md) — the copied tool description as verifier gaming.
