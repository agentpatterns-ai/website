---
title: "Triaging Cross-Tool Instruction Conflicts for Human Review"
description: "About one in five sampled multi-tool repos held a real instruction-file conflict. Tested cheap screeners caught at most 1 of 23, so flag for human review."
term: "Cross-Tool Instruction Conflict"
aliases:
  - instruction file conflict
  - conflicting agent instruction files
tags:
  - instructions
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-03
maturity: emerging
---

# Triaging Cross-Tool Instruction Conflicts for Human Review

> About one in five sampled repositories with instruction files for several coding tools hold a cross-tool conflict, and tested lightweight screeners caught almost none.

Canonical web edition: https://agentpatterns.ai/instructions/cross-tool-instruction-conflict-triage/ · CC BY 4.0

A cross-tool instruction conflict is a pair of rules, in the instruction files of two coding tools, that one agent cannot follow at once. One single-author preprint puts the rate at 20.83% of eligible public GitHub repositories, those with English instruction files for at least two tools ([Context Clash, arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)). The three lightweight screeners it tested each found at most one of 23 held-out conflicts. Route instruction changes to a human reviewer, and do not let a screener block a merge.

## What counts as a conflict

The paper sets a strict bar: "Conflict requires three conditions: the statements concern the same subject, their operational scopes overlap, and a competent agent cannot satisfy both" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)). Different text is not enough. Tool-specific setup can be complementary, and two commands can both be correct for different packages.

Two annotators read both complete files in every pair, blind to detector output and to each other's labels, and disagreements went to evidence-based adjudication. They agreed on 216 of 241 pairs (89.63%, Cohen's kappa 0.629). The final labels hold 38 conflicting pairs in 28 of the 128 sampled repositories ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

The sample frame is active public GitHub projects in ten languages. The author warns that "Private projects, teams that configure agents outside the repository, and monorepos relying on subtree policies may have different rates" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## How common conflicts are

The design-weighted estimate is 20.83%, with a 95% interval of 12.87% to 29.44% and a one-sided lower bound of 14.01%. The figure moves with the labeler: the author's own labels give 17.30%, and the external annotator's give 21.88% ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

A sibling study found no contradictory pair among 386 corresponding section pairs ([Shanto et al., arXiv:2611.02383v1](https://arxiv.org/abs/2611.02383v1)), against 38 of 241 file pairs here. The two studies count different units. Shanto et al. paired sections, while Context Clash compares "complete files, including rules that occur under different headings" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)). [Divergent Rules Across Coexisting Agent Instruction Files](cross-format-instruction-divergence.md) covers the section-level method.

Command and toolchain conflicts lead, with 16 of 58 type mentions. Style and API conflicts follow with 11, and safety and permission conflicts appear once. Across the five common file combinations, rates run from 9.66% to 21.77%, but "Most intervals are wide, so the estimates give little basis for ranking tool combinations" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## Where to look first

Three repository signals each go with more conflict. Per one standard deviation, the odds ratios are 2.38 for log-transformed mean instruction-file length, 1.87 for the number of configured tools, and 1.35 for lopsided commit counts across the files. Project age and repository size show no link. The tool count is partly mechanical, because each added tool adds file pairs at risk. The author calls these "separate design-weighted models, not causal effects or a multivariable risk model" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## What the detectors found

The paper froze each screener's threshold on development data, then ran it on held-out repositories with 23 conflicts ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)):

| Screener | Alerts on test set | Conflicts found | Precision | AUROC |
|---|---|---|---|---|
| Lexical | 0 | 0 of 23 | 0 | 0.526 |
| NLI (DeBERTa-v3) | 7 | 1 of 23 | 0.143 | 0.736 |
| Structured-atom | 3 | 1 of 23 | 0.333 | 0.606 |

None reached the 0.80 precision target on development data. "Calibration is poor for all three methods, so their scores should not be read as probabilities." With 23 positives, the null result "is not evidence that the methods are equivalent" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## Why it works

The paper describes the problem that parallel files create: "a build command is updated in one file, a version is bumped in another, and an architectural rule survives in a third" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)). It did not measure how its conflicts arose, because "A single snapshot cannot establish when or why the files diverged." Each file can look sensible when reviewed alone, so a reviewer who opens only the changed file may see nothing wrong. The paper's advice targets that gap: review all affected copies in the same pull request.

Sentence-level contradiction scores need not transfer to independently maintained coding-tool files, because the decision turns on operational scope. A detector must establish "whether two commands run the same suite", or whether an exception covers the change at hand. The paper ties this to earlier work: contradiction "often requires determining whether two statements concern the same event or situation" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## How to triage

The paper offers this workflow as "suggested by these findings", not as a tested intervention ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)):

1. Keep shared policy in one canonical source, and generate thin per-tool adapters where formats permit. [Project Instruction File Ecosystem](instruction-file-ecosystem.md) lists the convergence options.
2. Assign an owner to each copy that remains.
3. Review all affected copies in the same pull request.
4. Add a CI check that "can flag changed commands, versions, paths, and modal language for review without declaring them conflicts."

To order a review queue, a post hoc analysis suggests NLI ranking could help. Its top 37 pairs held 13 of the 23 conflicts (56.5% recall at 35.1% precision), which "supports triage but not automatic warnings" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)). The author asks for a test on an independent sample.

Claude Code has a check for the instruction files it covers. `/doctor prompt-audit` looks for "files that contradict each other" and proposes edits, and "nothing in your files changes until you ask Claude to apply them". By default it covers `CLAUDE.md`, `CLAUDE.local.md` and `AGENTS.md` files, plus rules, skills, commands, subagents and output styles under `.claude/` and `~/.claude/`, a list with no Copilot instructions file or Cursor rules ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). No source on this page measures that check's precision.

## When this backfires

- Single-tool repositories, or ones that generate every tool file from one source. There is nothing to compare, and the CI check adds a step with no target.
- Monorepos with component-scoped files. Two commands can both be correct for different packages, so a check that ignores scope raises false alarms. Even the NLI top quarter had only 35.1% precision ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).
- Gating merges on a tested screener. At their thresholds they found at most 1 of 23 conflicts, and the results "give maintainers little basis for letting a screener block commits or rewrite files automatically" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).
- Reading the null as proof that no detector works. The paper tested lexical, NLI, and structured-atom screeners only. On conflicting constraints generated inside a single user instruction, the two best models in ConInstruct scored 91.5% and 87.3% average F1 ([ConInstruct, arXiv:2511.14342v2](https://arxiv.org/abs/2511.14342v2)). Context Clash did not test a judge that reads both files: "That comparison remains open" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).
- Expecting agent results to improve. Context Clash measures written rules, not behavior. A factorial study of 1,650 Claude Code sessions measured compliance with a trivial annotation rule. Contradictions in adjacent files had no detectable effect, a null its Bayes factors support ([McMillan, arXiv:2605.10039v1](https://arxiv.org/abs/2605.10039v1)).
- Assuming one agent sees both files. By default, Claude Code reads `AGENTS.md` only when no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` exists in the working directory or above ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). The paper's point applies there: "Two developers using different assistants could therefore get opposite advice on the same task, even if each assistant reads only its own file." It also notes that Copilot Chat in VS Code supports both a root `AGENTS.md` and the repository-wide Copilot instructions, so some file pairs can reach one assistant ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## Example

The paper opens on a sampled project whose repository it does not name ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)):

> "In one sampled project, CLAUDE.md forbids uv run python test.py and suggests bash test or uv run test.py instead. The same project's Cursor rules give the forbidden command as an example of how a background agent should run an existing script."

Both annotators marked this pair as conflicting on their own. The scope condition decides it: "Had the rules applied to different scripts, the shared command alone would not justify that judgment." All three screeners missed the pair at their frozen thresholds. NLI ranked it 29th of 149 test pairs, so "A maintainer reviewing the top quarter would therefore see this pair despite receiving no alert" ([arXiv:2612.00485v1](https://arxiv.org/abs/2612.00485v1)).

## Key Takeaways

- Count a conflict only when two rules share a subject and a scope and cannot both be satisfied. Different wording alone is not one.
- Long instruction files, many tool configurations, and lopsided commit histories mark where to look first. None of the three is a proven cause.
- No tested lightweight screener is fit to block a merge. The post hoc ranking evidence for ordering a human review queue is about NLI, and it still needs a test on an independent sample.
- By default Claude Code reads `AGENTS.md` only when no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` exists in the working directory or above, so conflicting advice can reach developers on different tools. Copilot Chat in VS Code supports both `AGENTS.md` and the Copilot instructions file.

## Related

- [Divergent Rules Across Coexisting Agent Instruction Files](cross-format-instruction-divergence.md) — the section-level study that found divergence but no contradictions
- [Project Instruction File Ecosystem](instruction-file-ecosystem.md) — which tool reads which file, and how to converge on one source
- [Auditing an Instruction File for Interference Between Its Own Rules](../verification/instruction-file-interference-audit.md) — conflicts inside a single file
- [Stale AI Configuration Artifacts (Context Rot)](../patterns/anti-patterns/stale-ai-configuration-artifacts.md) — instruction files drifting from the code they describe
- [@import Composition Pattern for Agent Instruction Files](import-composition-pattern.md) — building one instruction file from shared parts
