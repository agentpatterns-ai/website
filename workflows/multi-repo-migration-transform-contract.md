---
title: "Transform Contracts for Multi-Repository Agent Migrations"
description: "A shared transform contract, write-scope scheduling, revision-bound validation evidence and deterministic stopping coordinate per-repository agents, under three conditions."
tags:
  - workflows
  - agent-design
  - tool-agnostic
  - migration
  - multi-agent
  - arxiv
aliases:
  - transform contract for agent migrations
  - multi-repository migration coordination layer
  - centralized agent migration coordination
last_reviewed: 2026-12-07
maturity: emerging
---

# Transform Contracts for Multi-Repository Agent Migrations

> A shared transform contract coordinates per-repository agents, and it depends on expert contract authors, working checks and reviewer capacity.

Canonical web edition: https://agentpatterns.ai/workflows/multi-repo-migration-transform-contract/ · CC BY 4.0

A transform contract coordinates coding agents across repositories, and three conditions bound it. Compose "still relies on users with expertise in the codebase and migration area" to guide the decisions that shared instructions leave open ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). Its evidence layer records the outcomes of the validation commands the contract names. Review speed limited Google's JUnit3-to-JUnit4 migration ([arXiv:2501.06972v1](https://arxiv.org/abs/2501.06972v1)). The last section lists the cases where one condition fails. The design comes from one paper, whose Microsoft authors evaluated their own system and report no run without it ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). Treat the rules below as one team's design rationale, not as a measured effect.

## The coordination problem

When each owning team migrates its own code, "the teams study the same requirements and write similar fixes independently", and "Completion then depends on when each team can schedule the work among its own priorities" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). Assigning the migration to a central team "can reduce this repeated work", and coding agents can adapt edits to each repository ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). The user directing the migration must then answer three questions for each repository: "what changes did the agent make, does the final code pass validation, and are the changes acceptable?" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). The coordination layer exists to answer them from recorded state, not from agent conversations.

## Three implementation layers

### Layer 1: One contract, fixed per iteration

The contract "specifies what should change and how the changes should be assessed; coding agents decide how to migrate each repository" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). It has six sections. The user adds requirements, patterns, validation commands and capabilities "as needed" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).

The scope sets write boundaries: "file globs can, for example, restrict edits to src/** while excluding src/generated/**". The patterns section specifies code to insert, remove or replace, and code to avoid. It gives evidence, not proof: "Pattern matches provide evidence about the specified changes, but do not establish behavioral correctness" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).

Each target gets "a separate persistent agent session that can retain local context across editing passes", seeded from the contract. The system "keeps these inputs fixed during an iteration, so later changes to the contract or target catalog do not redefine work already in progress" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). A contract edit applies only to a later iteration.

### Layer 2: Schedule by write scope and record failure

The coordinator runs up to N targets at once. "When their write scopes overlap (for example, when they address the same code area or one scope contains another), the coordinator runs those tasks sequentially." N "limits concurrent target work, not the total resources consumed by model and tool calls within each task", and the overlap check "applies to the tasks managed within the migration" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)), so it covers only tasks the migration manages.

A dead worker is not retried automatically. "If a worker stops unexpectedly, its unfinished task is recorded as failed rather than automatically repeated, because earlier actions may already have taken effect." Progress is stored per target, so "a failure does not discard the results of other targets" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).

### Layer 3: Bind evidence to the revision and stop deterministically

Validation results attach to the code they checked: "Each result is associated with the code checked: a successful build before further edits does not establish that the modified code builds." After a pass, the system "runs required checks that have not been performed or whose recorded results no longer apply to the current code" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). It snapshots each pass as Git patches and records validation commands through GitHub Copilot SDK hooks.

Deterministic rules then decide whether another pass runs. They read captured changes, validation results and assessment findings. "LLM-generated findings can inform this decision, but do not make the continuation decision", and they "supplement, rather than override, recorded validation outcomes" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). The paper names limits on passes and on "continued work without progress" but gives no values.

Review decisions expire with the content. "Each decision applies to the captured changes at that scope and revision, not to future changes that share its label", and decisions "carry forward only when the reviewed content is unchanged" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).

To size the fan-out batches, see [sizing an agent migration fan-out by diff uniformity](agent-fanout-migration-diff-uniformity.md).

## Triggers and constraints

A person authorizes each run. Review feedback can guide "a later, user-authorized run", and the user can revise the contract where necessary ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). Agent authority is bounded by the contract's scope and by workspace policy: "MCP tools are restricted to read-only operations" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). Compose is driven from an agent-facing CLI or a GitHub Copilot canvas ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). The rules above describe the coordination design, not that host.

## What the paper reports

The authors ran their own system, and the paper has no comparison run. The 6-of-10 and 285-of-350 figures are first-iteration results.

- Ten historical open-source migrations: "Six migrations met all core requirements in this iteration; the other four (deck.gl, Kubernetes, Netty, and Roslyn) met only some", and "Feedback in later iterations led to completion of all four migrations." The authors derived each contract from the historical pull request description. An agentic reviewer plus manual comparison with the historical patch judged the results ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).
- A 350-repository SDK migration with a contract "written by the parser SDK team": "Compose reported that 285 of 350 targets (81%) passed both validation checks." Of the other 65, "64 failed corpus tests, including 4 that also failed build validation; the corpus check timed out for 1 target." The iteration took 4h 45m, and "These times exclude preparation, manual user review, and follow-up work" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).
- Most of the SDK team's feedback "concerned target-specific changes needed to pass corpus tests", and "Two additional transform iterations completed the migration" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). The paper gives no per-iteration pass counts after the first.

## Why it works

The design splits three jobs that an agent-only workflow blurs. The contract holds intent outside any session, so each repository's agent gets the same requirements. Patches and check results sit outside the session and carry a revision, so progress is a recorded state. The paper says the coverage of the user's migration-wide view is defined "by the selected targets and captured evidence, not by which activities an agent chooses to mention in a progress summary" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). Loop control stays deterministic, so a model's findings inform the decision to continue and never make it.

Google reports the same direction in its migration stack: "The LLM role is focused on the edit generation", while locating changes and validating them are "handled mostly using deterministic AST techniques with a few cases supported by the LLM as well" ([arXiv:2501.06972v1](https://arxiv.org/abs/2501.06972v1)). The paper has no ablation, so the link from this separation to the completion rates is the authors' rationale, not a result.

## When this backfires

- The contract cannot be written up front. The paper says "A comprehensive contract must capture the key migration decisions", including "exceptions that may become apparent only after inspecting affected code", and that revision "does not remove the work of discovering missing requirements or deciding how to resolve them". It adds that "Evaluation would need to account for the expert effort spent preparing and refining the contract, not only the time spent executing it" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). When a user begins with a migration goal rather than a prepared set of instructions, "requiring all decisions up front would move substantial investigation into contract preparation" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)).
- The checks are thin or slow. In the SDK run, 64 of 350 targets failed corpus tests and one check timed out ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). The paper cautions that its grouped review "does not establish that every change is correct or that all necessary validation has been performed".
- The migration is mechanical and uniform. A script reviewed once at the generator takes less review than per-repository agents; [the diff uniformity page](agent-fanout-migration-diff-uniformity.md) covers that case.
- Edits cascade across repositories. Compose schedules "independent targets with write checks rather than planning across dependencies", and clustering "does not explicitly establish which edit necessitated another" ([arXiv:2612.06202v1](https://arxiv.org/abs/2612.06202v1)). A return-type change that forces caller changes elsewhere is outside what the coordinator models.
- Reviewers are the limit. In Google's JUnit3-to-JUnit4 migration, "The bottleneck in the process was the speed at which engineers could review the changes", and the team limited how many changes it generated each week ([arXiv:2501.06972v1](https://arxiv.org/abs/2501.06972v1)).
- You plan to adopt the tool. The `microsoft/compose` repository says "This is a research project released to accompany a paper. It is not actively maintained and has no Microsoft support" ([microsoft/compose](https://github.com/microsoft/compose)). Copy the rules, not the dependency.

## Key Takeaways

- Write the validation commands into the contract first. The run records each command, its output and its outcome, and matches them to the contract's checks.
- Budget expert time for contract refinement. The reported 4h 45m excludes it.
- Quote the 285-of-350 figure as a first-iteration result from the authors' own system, with no baseline.
- Mark a crashed agent run as failed and inspect its repository state before any rerun.
- Re-run any check whose recorded result predates the latest edit.

## Related

- [Sizing an Agent Migration Fan-Out by Diff Uniformity](agent-fanout-migration-diff-uniformity.md) — size the batch by the diffs that no pattern approves and no test covers
- [Swarm Migration Pattern](../patterns/multi-agent/swarm-migration-pattern.md) — fan-out of a coordinator's task list to parallel workers, each migrating an independent file slice
- [Whole-Codebase Visibility as a Migration Prerequisite](whole-codebase-visibility-migration-prerequisite.md) — the scoping check that runs before dispatch
- [Path-Scoped Write Contracts for Shared Agent State](../patterns/multi-agent/path-scoped-write-contracts.md) — role-level write ownership of shared state fields
- [Evidence-Gated Lifecycle Control for Coding Agents (Proof-or-Stop)](../verification/evidence-gated-lifecycle-control.md) — lifecycle states treated as unproven until recorded evidence clears a gate
