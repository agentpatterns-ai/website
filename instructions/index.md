---
title: "Instructions: System Prompts, Rules, and Agent Configuration"
description: "Patterns for writing, structuring, and governing instruction files and system prompts that shape agent behavior across environments."
tags:
  - instructions
  - index
last_reviewed: 2026-05-27
---

# Instructions

> Patterns for writing, structuring, and governing the instruction files and system prompts that shape agent behavior.

Canonical web edition: https://agentpatterns.ai/instructions/ · CC BY 4.0

## Instruction Files

Every major AI coding tool ships a project-level instruction file. These pages cover the conventions, ecosystems, and design patterns for authoring them.

- [CLAUDE.md Convention](claude-md-convention.md) — CLAUDE.md is Claude Code's project-level instruction file, read at session start to understand project conventions, tooling, and behavioral rules
- [Project Instruction File Ecosystem](instruction-file-ecosystem.md) — Every major AI coding tool invented a project-level instruction file independently; understanding how they relate helps teams avoid content drift and duplication
- [Divergent Rules Across Coexisting Agent Instruction Files](cross-format-instruction-divergence.md) — In 386 sampled same-topic section pairs, 16.1% gave divergent guidance; consolidate first, then compare same-scope sections by topic, not heading
- [Triaging Cross-Tool Instruction Conflicts for Human Review](cross-tool-instruction-conflict-triage.md) — About one in five sampled multi-tool repositories held a cross-tool conflict; tested lightweight screeners found at most 1 of 23, so flag changes for review
- [AGENTS.md Design Patterns: Commands, Boundaries, and Personas](agents-md-design-patterns.md) — Four concrete patterns drawn from analysis of 2,500+ real repositories for writing effective AGENTS.md files
- [AGENTS.md as Table of Contents, Not Encyclopedia](agents-md-as-table-of-contents.md) — Keep AGENTS.md to ~100 lines as a pointer map; put structured knowledge in a versioned docs/ directory
- [Encode Project Conventions in Distributed AGENTS.md Files](agents-md-distributed-conventions.md) — Capture team-specific patterns, style rules, and tooling requirements in AGENTS.md files throughout the codebase
- [Evaluating AGENTS.md: When Context Files Hurt More Than Help](evaluating-agents-md-context-files.md) — Auto-generated context files reduce task success rates; human-written files improve success only when they contain minimal, specific instructions
- [Agent-File Instruction Coverage Does Not Determine Cost or Necessarily Improve Correctness](instruction-category-coverage.md) — Across 310 generated variants, category count did not determine generation cost and did not necessarily improve correctness; cut what the agent can discover, keep what it cannot infer
- [Probe-and-Refine Tuning of Repository Guidance for Coding Agents](probe-and-refine-guidance-tuning.md) — Tune a repo-guidance file by probing the agent with synthetic bug-fix tasks and refining on the diagnosed failures; the artifact is model-specific, not transferable
- [Verified Norm Packages for Repository Contribution Rules](verified-norm-packages.md) — Extract repository contribution rules once, verify each against repository evidence, and index them at the paths they govern; grade them on compliance
- [Knowledge Gap or Skill Gap: Triage Before Writing Context](knowledge-gap-vs-skill-gap-triage.md) — Classify agent near-misses before enlarging a context file; a two-agent ablation found near-misses trace to implementation skill, which context cannot supply
- [Encoding Values in AGENTS.md: Why Prose Without Verification Fails](encoding-values-in-agents-md.md) — Corpus studies show ethics, fairness, and accessibility are largely absent from AGENTS.md; pair every value with a verification command or move it to a lower layer
- [Public Rules-File Corpora as Evidence](rules-file-corpus-evidence.md) — Corpus studies of `.cursorrules` files measure who wrote them and when, so read the 4.2% security share as an authorship artifact rather than as advice
- [Audit Your Agent File Against Counted Census Figures, Not Coded Ones](counted-census-figures-as-baseline.md) — A census of 22,854 repositories counted adoption and file history from the API but assigned its content shares with a model, so only the first kind of figure makes a target
- [RAMP: Committed AI Configuration and the Quality Cost](committed-ai-configuration-quality-cost.md) — A four-level maturity scale across 441 commercial repositories, where agent-first repos with no committed configuration take twice the cognitive-complexity hit
- [Documentation Read Counts Measure Retrievability, Not Value](documentation-read-counts.md) — Behavioral traces put instruction files and agent working notes at 60.5% of documentation interactions, but the same corpus leaves the consult-to-edit link at 0.002
- [Natural-Language Customization Bootstrap](natural-language-customization-bootstrap.md) — Describe the customization in plain language; the agent drafts the instruction file, skill, subagent, or hook for you to review and commit

## Instruction Design

How you phrase, frame, and structure individual rules determines whether agents follow them or quietly ignore them.

- [Written Priority Rules for Coding-Agent Migrations](written-priority-rules-for-migrations.md) — state when the target convention overrides existing handlers
- [Instruction Polarity: Positive Rules Over Negative](instruction-polarity.md) — Positive directives outperform negative instructions in agent compliance, especially as instruction count grows
- [Guardrails Beat Guidance: Rule Design for Coding Agents](guardrails-beat-guidance-coding-agents.md) — On SWE-bench, negative constraints are the only individually beneficial rule type; positive directives actively hurt — and rules work through context priming, not instruction specificity
- [Code Precedence Over Stale Instruction Files](code-precedence-over-instruction-files.md) — One sentence in the user-level instruction file, giving existing code precedence over documentation, moved convention choices from 4.2% code-matching to 91.4% across 320 runs
- [Restraint Rules Need External Enforcement](restraint-rules-need-external-enforcement.md) — Agents comply with rules that add work and never with rules that stop it; additive rules belong in the auto-loaded instruction file, restraint rules in CI or required review
- [Name What an Agent May Edit Before It Starts Editing](boundary-contracts-artifact-roles.md) — Four per-task file lists (editable, inspect-only, required, protected) given before the first edit; strictly acceptable patches rose from 9 to 18 of 40 in a pilot, and a wrong list steers the agent wrong
- [Enforce the Rules Your Code Cannot Show](per-rule-enforcement-budget.md) — In one evaluation, anchoring plus demanded proof lifted process-rule following from 0.35 to 0.87 and code-visible rules only from 0.59 to 0.75, so budget enforcement per rule
- [Stop-and-Report Instructions Need a Resuming Loop](stop-and-report-instruction.md) — One prompt line telling a Codex-based agent to stop when unsure raised mean scores on two game benchmarks at 2-52% more token cost, and left a terminal-coding benchmark mixed
- [Ordering Is the Weakest Process Constraint You Write](ordering-constraint-weakness.md) — Agents satisfy the steps of a workflow and drop their required order; ordering held 46.7% on ANCHOR, the weakest of three relation types
- [Do Not Price the Rules in Your Agent Instruction File](enforcement-information-paradox.md) — Naming a penalty beside a rule can lower compliance with it, because a stated price turns a prohibition into an affordable option
- [Write Agent Rules You Can Grade From the Transcript](transcript-gradable-agent-rules.md) — A deployed agent followed every prompt rule that could be scored from its output and none of the rules about manner; countability buys an observable failure, not compliance
- [Security Knowledge Priming for Code Generation (SPARK)](security-knowledge-priming.md) — A brief task-relevant CWE cue in the prompt activates the model's latent security knowledge — supplementary to mechanical scanners, not a replacement
- [Negative Space Instructions: What NOT to Do](negative-space-instructions.md) — Exclusions and constraints eliminate entire classes of mistakes more efficiently than equivalent positive guidance
- [Example-Driven vs Rule-Driven Instructions](example-driven-vs-rule-driven-instructions.md) — Rules generalize; examples anchor — knowing when to use each determines whether agents interpret your intent or invent their own
- [Personalized vs Generic Agent Skills: Where Effort Pays](personalized-vs-generic-agent-skills.md) — Per-developer skill files distilled from interaction history matched a random colleague's file; the gain arrives only above roughly six task-relevant prior sessions
- [Encoding Product-Design Taste into Agent Context](encoding-product-design-taste.md) — Encode product-design decisions as observable rules and mode-routed skill files; pair with design tokens and lint, never instead of them
- [Publishing Agent Instructions Outside the Repo (design.md)](publishing-agent-instructions-outside-the-repo.md) — A file read beside the code it governs leans on that code for meaning; published at a URL it needs named primitives and observable decisions in place of the missing examples
- [Iterative Binary Feedback for Pattern Adherence](iterative-binary-feedback-pattern-adherence.md) — Looping yes/no pattern judgments through capable models beats verbose critique for design-pattern adherence when the predicate space is small and the judge is deterministic
- [Hints Over Code Samples in Agent Prompts](hints-over-code-samples.md) — Reference existing code by path instead of embedding samples in prompts — hints stay current, cost fewer tokens, and eliminate maintenance drift
- [Critical Instruction Repetition: Exploiting Primacy and Recency Bias](critical-instruction-repetition.md) — Repeating a critical instruction at both the start and end of a prompt exploits primacy and recency bias for higher compliance
- [The Instruction Compliance Ceiling](instruction-compliance-ceiling.md) — Instruction compliance degrades as rule count grows; adding more rules past a threshold produces omission errors, not better behavior
- [Per-Instruction Compliance in Agent Context Files Is Bimodal](per-instruction-compliance-is-bimodal.md) — In a mined-commit study of three agents, 54.4% of checked rules were always followed and 37.3% never; verify each rule per agent instead of sampling
- [Harness Canaries as a Partial Instruction Compliance Signal](harness-canaries-compliance-signal.md) — A planted, script-checkable instruction checks no other rule; in one preliminary study its failure went with omitted commits and barely with judgment rules
- [A Rule in the Prompt Is Not a Rule Followed: Process-Rule Adherence Needs a Deletion Baseline](process-rule-adherence-deletion-baseline.md) — Four models still followed a deleted process rule 28.2%–42.4% of the time; grade the trajectory, delete the rule, and score untriggered rules apart
- [Corroborated Compliance Checks for Agent Context Files](corroborated-compliance-checks-from-context-files.md) — One generated check per rule, accepted when a second script agrees on fixtures (62.9% of observable rules in one study), run only on commits it can inspect
- [Constraint Degradation in AI Code Generation](constraint-degradation-code-generation.md) — LLM code generation accuracy drops sharply as simultaneous constraint count increases; reduce constraint load through decomposition, schemas, and mechanical enforcement
- [Constraint Encoding Does Not Fix Constraint Compliance](constraint-encoding-compliance-gap.md) — Restructuring how constraints are formatted in prompts does not improve model compliance; the compliance lever is constraint design, not encoding form
- [Policy Wording Tests for Coding-Agent Instruction Files](policy-wording-compliance-tests.md)
- [Configuration File Structure Does Not Drive Compliance](configuration-file-structure-compliance-gap.md) — A factorial study of file size, instruction position, file architecture, and contradictions found none of the four variables produced detectable compliance contrasts within realistic file sizes
- [System Prompt Altitude: Specific Without Being Brittle](system-prompt-altitude.md) — Effective prompts sit at the altitude that produces consistent behavior across variation, neither too brittle nor too vague
- [Match Tool Instructions to the Agent Workflow](match-tool-instructions-to-workflow.md) — Better tools do not improve an agent unless the prompt encodes how the task's workflow gathers information; GitHub's Copilot code review regressed on a tool upgrade until the instructions were rewritten to match the review workflow
- [Three Knowledge Tiers: Sourced, Unverified, Hallucinated](three-knowledge-tiers.md) — Classify agent knowledge into three tiers to preserve useful training knowledge while maintaining accuracy standards
- [Cost-Aware Skill Rewriting: Preserve Operational Anchors, Not Skill Tokens](cost-aware-skill-rewriting.md) — Rewriting a skill is an economic trade-off, not pure compression — stripping sparse operational anchors makes the agent explore and retry, raising total cost despite a shorter document
- [Typed Pseudocode for Skill Libraries (Skill-as-Pseudocode)](typed-pseudocode-skill-libraries.md) — Converting prose skill files to typed pseudocode pays only when the invocation template ships with the contract; the schema alone tested below the prose it replaced
- [Codified Effort and Escalation Policy in the Instruction File](codified-effort-escalation-policy.md) — Write the default-cheap, escalate-on-evidence effort and model-routing rule into the instruction file so the cheap path is the default and survives context switches
- [Advisory Prompts Distilled from Reasoning Traces](advisory-prompts-from-reasoning-traces.md) — Distill the cases where thinking mode fixed an answer into standing procedural advice and run with reasoning off; the technique buys output tokens at a per-model accuracy price, not reasoning parity

## Architecture & Composition

Structuring instructions across scopes, layers, and files so the right context reaches the right agent at the right time.

- [OpenAI Model Spec Boundaries and Overridable Defaults](vendor-policy-boundaries-and-defaults.md) — distinguish vendor policy boundaries from defaults your instructions can change
- [Layered Instruction Scopes](layered-instruction-scopes.md) — Structure agent instructions in concentric layers — global defaults, project-level files, and directory overrides — so the most specific rule always wins
- [Hierarchical CLAUDE.md](hierarchical-claude-md.md) — Layer CLAUDE.md files at multiple scopes so each agent session receives only the context relevant to its working location
- [Size Limits on Instruction Files That Load on Demand](on-demand-instruction-file-size-limit.md) — Claude Code injects only the start of a subdirectory CLAUDE.md or rules file that is over its per-file character limit, so the rest waits on a Read
- [claudeMdExcludes: Selective Ancestor Instruction-File Exclusion](claude-md-excludes.md) — Skip irrelevant ancestor CLAUDE.md files in a monorepo with a glob list, so the agent's context is not burned on conventions for packages you never touch
- [Per-Subagent Instruction Inheritance (omitClaudeMd)](per-subagent-instruction-inheritance.md) — Drop the user, project, and local CLAUDE.md layer for one subagent; managed policy files still load, unless the subagent itself is deployed through managed settings
- [@import Composition Pattern for Instruction Files](import-composition-pattern.md) — Claude Code supports `@path/to/file` imports in CLAUDE.md, enabling modular instruction authoring; other tools rely on hierarchical discovery instead
- [Prompt File Libraries](prompt-file-libraries.md) — Store reusable, parameterized prompt templates as version-controlled files that team members invoke on demand
- [Production System Prompt Architecture](production-system-prompt-architecture.md) — Structural patterns from a 102K-char production system prompt: XML-sectioned concern isolation, skills registries, and deferred tool loading
- [Prompt Transpilation: Instructions as Build Artifacts](prompt-transpilation.md) — Compile modular skill files into one validated prompt at build time, with static dependency checks and a golden-file CI gate, so a broken instruction set fails the build not a run
- [Capture the Assembled Request, Not the System Prompt](captured-instruction-stack.md) — In the study's latest captured Claude Code request, tool definitions were 77.4% and the system prompt 13%, so record what the agent sent rather than inferring it
- [HUMANS.md: A Personal Collaboration Profile for Agents](humans-md-personal-collaboration-profile.md) — A draft per-person file of reading, deciding and interrupting preferences that grants no permissions; the project's tests show it loads, not that models follow it

## System Prompts

Designing, replacing, and dynamically augmenting the system-level instructions that define an agent's identity and capabilities.

- [Domain-Specific System Prompts with Concrete Examples](domain-specific-system-prompts.md) — Domain-specific system prompts with worked examples produce consistent, high-quality agent behavior in your specific context
- [System Prompt Replacement for Domain-Specific Agent Personas](system-prompt-replacement.md) — Replace the default coding-focused system prompt entirely to transform an agent into a domain specialist while preserving its tool ecosystem
- [Event-Driven System Reminders](event-driven-system-reminders.md) — Inject targeted guidance at specific points during agent execution to combat instruction fade-out without bloating the static system prompt
- [Repairing Agent Prompts from Trace Contrast, Not Search](trace-contrast-prompt-repair.md) — Mine divergent runs of the same task for the semantic features that separate pass from fail, then inject those as prompt rules with no candidate ranking

## Specifications & Standards

Leveraging existing artifacts — specs, schemas, standards files — as agent instructions rather than writing natural-language duplicates.

- [The Specification as Prompt](specification-as-prompt.md) — Use types, schemas, tests, and API definitions as agent instructions instead of natural language descriptions
- [Behavioral Obligations in Specs for LLM-Generated Code](behavioral-obligations-in-specs.md) — In one 72-person study, listing invariants, negative requirements, and edge cases cut mean failed hidden tests 47.2%; the adjusted effect is not significant after Holm correction
- [Frozen Spec File](frozen-spec-file.md) — Write goals, non-goals, constraints, and completion criteria into an immutable file the agent reads but cannot modify, preventing drift across context compaction
- [Feature List Files](feature-list-files.md) — Maintain a structured JSON file defining every feature with status and acceptance criteria; agents work through it sequentially
- [Standards as Agent Instructions](standards-as-agent-instructions.md) — A standards file actionable for humans is, verbatim, an instruction file for agents — the same document does both jobs when written precisely
- [Encoding AI Writing Tells as a Prose Style Contract](ai-writing-tell-catalogue.md) — Adopt a catalog of AI writing tells as a revision standard for all prose, enforce only the entries with a narrow false-positive surface, and write the carve-outs first
- [Convention Over Configuration for Agent Workflows](convention-over-configuration.md) — Reduce agent errors by encoding decisions into naming conventions, directory structure, and label schemes so agents follow patterns rather than invent them
- [WRAP Framework for Agent Instructions](wrap-framework-agent-instructions.md) — A four-step checklist for writing agent-ready task descriptions that maximize autonomous execution quality
- [Agent-Ready Bug Reports for Software Repair Agents](agent-ready-bug-reports.md) — Rank bug report fields by measured effect on an AI repair agent's correct-fix rate; localization and suggested fixes beat human-style reproduction steps
- [Multi-Layer Specification Redundancy as a Robustness Budget](multi-layer-specification-redundancy.md) — Independent specification layers absorb prompt noise that would otherwise degrade code-generation correctness; prose repetition and brittle terminology do not
- [Stage-Targeted Prompt Structure for Pull Request Outcomes](stage-targeted-prompt-structure-pr-outcomes.md) — Specificity, Context, and Verification each move a different stage of the LLM-assisted PR pipeline — diagnose which stage is failing, then raise that dimension
- [Ubiquitous Language for AI Plans](ubiquitous-language-for-ai-plans.md) — A maintained domain glossary plus ADRs anchors agent plans in existing code so plans, source, and prompt share one vocabulary
- [Standard-Grounded NFR Specs: Quality Up, Correctness Flat](standard-grounded-nfr-specification.md) — Grounding a non-functional requirement in a published quality model cuts static defect density and wording variance, but leaves correctness flat and hurts error handling
- [Requirement Smells: No Category Signal, Density Unconfirmed](requirement-smell-density.md) — Pass rates fell in some model and application pairings as defective requirements accumulated, but no defect category did consistently more damage and no density correlation survived multiple-comparison correction
- [Match Architecture Spec Format to Model Capability](spec-format-by-model-tier.md) — Spec format barely moves a frontier model and decides what a weak one ships; pick the format from the tier you drive
- [Constraint Preambles and the Gain Your Scanner Misses](constraint-preamble-before-generation.md) — A fixed block of output constraints cut named defect classes in all five models tested, and the two classes that moved most sit outside every scanner's rule set
- [Specification Portability Across Coding Agents](specification-portability-across-agents.md) — Handing one agent's specification to another moves the generated code in both directions; measure the swap against a baseline instead of assuming the artifact is agent-neutral
- [Diagram as the Shared Spec: One Artifact for the Picture and the Prompt](diagram-as-shared-spec.md) — One diagram source serves the human's picture and the agent's spec, which removes the sync step; it does not raise output quality, and the rules still belong somewhere a checker can read
- [Zero-Decision Plans and Rejected Alternatives in Agent-Readable Specs](zero-decision-plans-alternatives-rule.md) — A plan fails if its implementer must make any design choice; a feature spec fails if it shows one path with no rejected alternatives
- [Stage Plans and Artifact Handoffs for Multi-Skill Tasks](multi-skill-stage-plans-and-artifact-handoffs.md) — Give an agent holding three or more skills stage objectives, and add named artifact handoffs at five or more; a bare use order helped one of three configurations
- [Per-Step Preconditions and Postconditions in Skill Files](per-step-skill-preconditions.md) — Give each skill step a precondition and a postcondition so a reviewer can compare declared intent against implementation; it finds silent mismatches and enforces nothing

## Governance & Maintenance

Reviewing, versioning, and repairing instruction files over time so they remain effective as projects evolve.

- [Enforcing Agent Behavior with Hooks](enforcing-agent-behavior-with-hooks.md) — Move critical behavioral rules out of prompts and into deterministic shell hooks that the model cannot override
- [Rule Lifecycle Metadata for Prunable Instruction Surfaces](rule-lifecycle-metadata.md) — Tagging each rule with source, applies_to, and retire_when converts the rule-budget audit from a counting exercise into a pruning exercise so the instruction surface can actually shrink
- [The No-Op Test: Prune Agent Docs by Behavior, Not Length](behavioral-no-op-test.md) — Delete a line, rerun the task, and keep it only if behavior moved; the two loads say where deleted material goes
- [Writing Retained Instructions for Later Tasks](retained-experience-scope.md) — Across seven informative transfer events in one study, the two adaptations covering what later sessions hit removed the targeted action; a list carrying a closed-world default drew the verification it was written to prevent
- [Skill Rule Novelty: Add What the Skill Does Not Name](skill-rule-novelty.md) — An added skill rule moves the agent when it names a command or path the file lacked; discount the gain for on-demand loading and for how rarely a request needs it
- [Irreducibility Triage: What to Write Down for Agents](irreducibility-triage.md) — Rank agent artifacts by whether a better model could ever supply their content; adequacy judgment, renegotiated domain knowledge, and a system's intended trajectory are the three kinds no corpus holds
- [Why an Encoded Rule Still Fails After a Passing Eval](encoded-rule-failure-diagnosis.md) — A rule that passes the eval and keeps failing in production is unclear, not loading, inexpressible in the available primitives, or in the wrong medium; only the first is wording
- [Agent Context File Evolution: Treating ACFs as Configuration Code](agent-context-file-evolution.md) — ACFs are actively-maintained artifacts that drift with code and grow monotonically; the maintenance discipline is two loops — add-on-drift and compact-on-add — that keep the file under the compliance ceiling
- [Verifier-Independent Skill Evolution from Scripts (VISE)](verifier-independent-skill-evolution.md) — Extract operational records from inspectable tool scripts and align them with SKILL.md and execution traces to revise workflow guidance without a task verifier
- [Correct Stale Instruction Lines Instead of Deleting Them](correct-stale-instruction-lines.md) — A stale test command sent agents to a dead path in 78 of 80 runs while agents still fixed the bug in nearly every run; correcting the line removed every detour and deleting it left some
- [Check Context-File Dependency Rules Against the Code](check-context-file-dependency-rules.md) — 18% of dependency rules in one 3,346-project study were broken the day they were written, usually by older code; check each rule then and mark target rules with their exceptions
- [Prompt Governance via PR](prompt-governance-via-pr.md) — Store agent instructions as plain markdown files in git and use pull requests to propose, review, and merge behavior changes
- [Agent Config as a Managed Supply Chain](agent-config-as-managed-supply-chain.md) — Treat CLAUDE.md and AGENTS.md as a content-addressed, version-pinned, permission-declaring artifact; the benefit is provenance and rollback at multi-repo scale, not model compliance
- [Frontmatter and Body Rule Drift in Agentic Workflows](frontmatter-body-rule-drift.md) — A workflow file's configuration region is enforced and its prose region is not, and most maintenance edits touch only one of the two
- [Policy File Validation: Catching Silent Non-Enforcement](policy-file-validation.md) — A defect in a governance config file stops the rule applying instead of erroring; a commit-time check that names the file and the path inside it turns that silence into a fixable error, and never reaches the well-formed typo
- [Pre-Execution Skill Selection: Layers Over Install Counts](pre-execution-skill-selection.md) — Among candidate skills that are all already popular, community popularity signals tracked measured task performance at between -0.1557 and 0.0679, none significant; score the metadata, constraints, resources, and instructions layers instead
- [Skill Packs: Registry Distribution Needs Pinning Discipline](skill-pack-registry-distribution.md) — A registry pack gives a team one addressable, updatable skill bundle; the version pin, the review gate, and the size limit stay the team's job
- [Shipping a Shared Agent Toolkit as a Versioned Plugin](shared-toolkit-plugin-ownership.md) — Shared constraints, instructions, and tool connections belong in the package while application evidence and decisions stay in the repo; in Copilot CLI a packaged agent or skill loses to a local definition of the same identifier, and a packaged MCP server overrides the consumer's
- [Workspace-Hosted Skills: Authorship Outside the Repo](workspace-hosted-skills.md) — A skill whose source of truth is a document workspace makes page edit permission the mutation gate and page view permission the install gate; mirror the workspace into git to keep a revision you can roll back to
- [Skills Served from MCP Servers in Claude Code: When to Use](skills-served-from-mcp-servers.md) — A Claude Code skill served from an MCP server runs as `server:skill`, changes when the server owner changes it, and does not load in `claude -p` or GitHub Actions
- [Dependabot Version Updates for Agent Package Dependencies](apm-dependency-version-updates.md)
- [Skill File Linting: Which Three Checks to Run First](skill-file-linting.md) — Description shape, no name-as-H1, and externalized code cover most SKILL.md defects; the gate buys routing and review hygiene, never a safety verdict
- [Plugin Component Co-Change: Scripts and Their Instructions Move Together](plugin-component-co-change.md) — Inside one plugin a bundled script and the markdown describing it are one interface; pair the edits where the prose carries operational detail, and `claude plugin validate` will not catch the gap
- [Post-Compaction Re-read Protocol](post-compaction-reread-protocol.md) — Restore behavioral contracts after context compaction by triggering a targeted re-read of CLAUDE.md or AGENTS.md
- [Content Exclusion Gap in Agent Systems](content-exclusion-gap.md) — Security boundaries defined for one AI interaction mode may not apply across all modes; content exclusion rules for completions and chat can be silently ignored in agent mode
- [Prompt-Rewrite Discipline on Cross-Generation Model Migration](prompt-rewrite-on-cross-generation-migration.md) — Discard the inherited prompt stack on cross-generation hops, start from the smallest prompt that preserves the product contract, and re-tune reasoning effort, verbosity, tool descriptions, and output format against representative examples
- [HTML as Agent Output Format: When to Ask for HTML Instead of Markdown](html-as-output-format.md) — Markdown won by token efficiency on small context windows; on frontier models, asking for HTML unlocks interactive review artifacts and explainers — but only when the output will be opened in a browser, not piped into a Markdown-rendering surface
- [Mermaid as Agent Output Format: When to Ask for a Diagram Instead of Prose](mermaid-as-agent-output-format.md) — Asking the agent for a Mermaid block instead of a prose list scans faster for graph-shaped information — but only on surfaces that render Mermaid inline; the decision is a property of the consumer surface, not the model
