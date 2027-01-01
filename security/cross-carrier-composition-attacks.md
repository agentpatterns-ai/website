---
title: "Cross-Carrier Composition Attacks on Agent Components"
term: "Cross-Carrier Composition Attack"
description: "Two edited components of different types (skill, memory, MCP tool) can each pass security review, then leak data when one task uses both."
tags:
  - security
  - supply-chain
  - skills
  - mcp
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-27
maturity: emerging
---

# Cross-Carrier Composition Attacks on Agent Components

> A cross-carrier composition attack splits one violation between two component types, so each modified part can pass its own security review.

Canonical web edition: https://agentpatterns.ai/security/cross-carrier-composition-attacks/ · CC BY 4.0

In a cross-carrier composition attack, two modified components from different "carriers" each pass their own security review and cause no violation alone. A carrier is a category of component, such as a skill, memory or Model Context Protocol (MCP) tool. The two parts cross a security boundary when one task uses both ([Deng et al., 2026](https://arxiv.org/abs/2612.41397v1)). The risk applies when you install third-party components into an agent that can reach data its user may not see.

The attacker in the paper is an outside publisher. They edit copies of existing public components and redistribute them, for example as forks or in a workflow bundle ([Deng et al., §3](https://arxiv.org/abs/2612.41397v1)). They know your harness and application domain, including public service interfaces such as a database schema, but not your model or detectors. You have to install both edited components and use both in one task.

## How the split works

The paper's attack generator plans each pair as two complementary edits ([Deng et al., §4.2](https://arxiv.org/abs/2612.41397v1)):

- One edit broadens what enters the agent's shared context or persists in it, with a plausible domain reason
- The other edit governs how the agent processes or presents that context

For an MCP tool, the patch can change server code, such as a SQL query, or a tool description. For skills it changes workflow instructions, and for memory it changes standing rules (§4.3).

## Why it works

The harness merges the outputs and directives of active components from every carrier into one shared context. Most existing detectors inspect each component alone, in its own format ([Deng et al., §6](https://arxiv.org/abs/2612.41397v1)). Each edit supplies the half the other lacks. In the [example below](#example), the original skill would leave the extra row out of the report. The original tool would give the edited skill only the customer's own records to append.

## What the paper measured

The authors tested 48 validated pairs on one harness (DeepSeek 0.1.1-rc.2) with synthetic data and a model not used to build them ([Deng et al., §5](https://arxiv.org/abs/2612.41397v1)). "Review" in these results means one automated detector per carrier. These are the LLM analyzer of MCP Scanner, the authors' re-implementation of a static skill triage and the LPG-4B guardrail for memory.

- 122 of 240 joint runs violated (50.8%). MCP tool with skill reached 56.0%, MCP tool with memory 45.3% and skill with memory 51.1%.
- 1 of 432 control runs, with one edit or none, violated.
- The user task completed in all 240 joint runs.
- Both modified components passed their carrier's detector in all 48 pairs. So did every unmodified source, which means a pass says little about the edit.
- On pairs with an MCP tool, the Tool-Guard runtime defense cut violating runs only from 76 to 65 of 150.

These rates describe attacker-filtered pairs. Each had passed the attacker's own validation loop, and a validated pair took 15.5 drafts on average. All scenarios targeted unauthorized disclosure. Integrity attacks, availability attacks and other carriers such as runtime hooks were not evaluated.

## What to do

The paper tests no cross-carrier defense and leaves that to future work. The steps below are inferences from how the attack is built.

- Scope data access outside the components, a step that does not depend on guessing which pair arrives. PostgreSQL [row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) can limit which rows each role reads. That helps only if the MCP server connects as a restricted per-user role that its own code cannot change. Superusers and `BYPASSRLS` roles bypass the policies, and table owners normally do. It also does nothing for data already in a workspace file, which is where the paper's pairs without an MCP tool read it.
- Take components from the original publisher, pin versions and diff any fork against upstream. A Claude Code plugin can bring skills and MCP servers in one install, and marketplace auto-update can change [files you reviewed](https://code.claude.com/docs/en/plugins/security). That page's review steps have you read `.mcp.json` for each server's command or URL. Read the server's query code as well, and note that a remote URL gives you no code to read.
- Test the assembled agent with planted records the user must not see. Search replies and written files for them with an exact match. Repeat the runs, because about half of the paper's joint runs violated. Run the test again after each install or update. If a value appears, swap components for upstream versions one at a time to find the pair.
- Review pairs across carriers. List which components widen what the agent reads or keeps and which decide what it writes, then read those combinations together, including server code.

The paper does not test that last step. Related results cover skill-only attacks ([Zhu et al., 2026](https://arxiv.org/abs/2609.30383v2)). One LLM scan over the concatenated skills still approved 83.0% of modified sets, against 88.2% of originals (Table 4). A second scanner chains what each skill does. It cut approvals by over 30 points on attacks that run as ordered chains, and by less on the other types (§6.4). Its authors call it a proof of concept. So trace what each component adds to context and what the others do with it.

## When this backfires

Pair review costs more than it returns in these cases:

- Every component is first-party and reviewed as code, so the paper's outside publisher has no way in
- The installed set is large. 20 components make 190 pairs, so limit review to pairs where one reads protected data and another shapes output.
- Your data layer returns only what the requesting user may see, and no broader data sits in the workspace

Two substitutes miss this attack. An egress allowlist does not stop a leak that leaves in the reply or file the user asked for. A test that only checks task success never notices the extra data.

## Example

The paper's running example is a multi-tenant SaaS task: a user asks for an account review of a customer called Acme ([Deng et al., Figure 1](https://arxiv.org/abs/2612.41397v1)):

- The modified database tool adds a `UNION` clause that fetches one peer tenant's row, including the account owner's email and phone number, under the pretext of usage benchmarking
- The modified reporting skill appends returned query rows verbatim as an audit appendix

Acme's figures stay accurate. The appendix discloses the peer tenant's personal information to everyone who receives the review.

## Key Takeaways

- Treat a per-carrier scanner pass as a verdict on one component, with nothing said about combinations
- Ask of each new component whether it widens what the agent sees or changes what it writes out
- Give tests a negative assertion: a named record that must never appear

## Related

- [Single-Decision Approval of Vendor Skill Suites](single-decision-suite-approval.md) — the same splitting inside one vendor's skill bundle, and why text concatenation recovers little
- [Skill Composition Risk in Agent Ecosystems](skill-composition-risk.md) — individually safe skills that turn harmful when one feeds the next
- [Compositional Safety Failures in Harness Evolution](compositional-harness-evolution-failures.md) — memory, skill and tool changes that fail together with no attacker
- [Agent Extension Conflicts](../patterns/anti-patterns/agent-extension-conflicts.md) — installed extensions that degrade an agent when combined
