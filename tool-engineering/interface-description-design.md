---
title: "Interface Description Design for Agents"
term: "Interface Description Design"
description: "In one study, what an agent was told before its first call, from help text to a command sheet, changed what a CLI or MCP server cost."
tags:
  - tool-engineering
  - cost-performance
  - tool-agnostic
  - mcp
  - arxiv
aliases:
  - agent command sheet design
  - CLI command sheet for agents
last_reviewed: 2026-12-23
maturity: emerging
---

# Interface Description Design for Agents

> On multi-step chains in one study, what the agent was told about an interface moved cost more than CLI-versus-MCP did.

Canonical web edition: https://agentpatterns.ai/tool-engineering/interface-description-design/ · CC BY 4.0

Interface description design treats what an agent reads before its first call as part of the interface. That reading can be `--help` output, a skill, a command sheet, or a Model Context Protocol (MCP) tool catalog.

The evidence is one preprint on one personal-finance product. Its author built the product, has a commercial interest in it, and wrote all six tasks. The runs used Claude Haiku 5.5 and Sonnet 5.5 in Claude Code 2.1.293 with [MCP tool search](https://code.claude.com/docs/en/mcp) switched off ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)). The study measured cost under a warm shared prompt cache. Treat every ratio below as a hypothesis about your own product.

## What the study measured

Each figure is cost relative to a curated MCP server with 24 tools, shown as Haiku / Sonnet. Below 1 is cheaper than that server ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2), Table A2).

| What the agent got | Dependent chains | Repeated operations |
|---|---|---|
| CLI, help output only, composed | 1.99 / 1.62 | not run |
| CLI, rules skill without options, composed | 2.08 / 1.22 | 0.79 / 0.64 |
| CLI, five skills loaded on demand, composed | 2.74 / 1.95 | 1.18 / 1.11 |
| CLI, command sheet, one command per call | 1.28 / 1.24 | 1.15 / 2.90 |
| CLI, command sheet, composed | 1.21 / 0.89 | 0.64 / 0.61 |
| MCP, 102 tools generated from the CLI | 1.79 / 1.57 | 1.53 / 1.34 |

"Composed" means the agent could join commands with pipes and scripts. Some figures do not differ reliably from 1: Sonnet's 0.89 and 1.22 on chains, both skill rows on repetition, and Haiku's 1.15. The repetition column rests on two tasks.

On chains, the sheet did more than composition. It was 1,134 tokens of usage, options, and JSON output shapes for 14 commands, generated from the CLI's own definitions. The author concludes that "what the agent was told had a larger effect on cost than the protocol did". On repeated operations, composition did most of the work ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

The generated server also returned fuller results than the curated one, so its extra cost is not all catalog size. The author estimates that tool search would lower its chain ratios to 1.43 / 1.24 ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

A later wave reran the tasks on the rewritten product, whose server had grown to 46 tools. The composed CLI with a regenerated sheet then cost 0.60 to 0.90 times that server on chains, partly because of the growth. Help-only still cost 1.34 to 2.00 times as much on chains. With a cold cache, it cost 1.10 times as much for Haiku and 0.78 times for Sonnet. The author did the rewrite and designed this wave after seeing the first results ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

## Why it works

An agent without the commands in front of it spends extra model passes reading help. On the study's chains, "those passes cost more than the CLI saved elsewhere" ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)). A sheet supplies that knowledge up front, in the prompt prefix that caching can hold. The author's cost model finds that what each pass carries predicts the ratios, and a pass count alone does not. That check used the data the model was built for.

## Writing the description

- Give options and output shapes for the commands your tasks need. With only the options removed, Haiku's chains cost 1.18 times as much and Sonnet's did not rise, so measure per model.
- Keep output shapes. Without them, agents discarded write output in 17 of 32 repetition runs, against 4 of 32 with the full sheet.
- Size the sheet for your cache. A 4,620-token sheet covering 111 of 125 commands cost about the same with a warm shared cache. Priced as if each run wrote its own cache, it cost 1.27 to 1.59 times as much as the 14-command sheet.
- Curate an MCP catalog, or defer it with tool search, instead of exposing every command.

The sheet ablation ran after the first results, and the tool search advice rests on an estimate ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

## When this backfires

- You need approval for each write, or the agent has no shell. On bulk entry, a median of 25 writes sat behind one composed call. A curated server shows every write's arguments before it runs. No person reviewed any run, so the effect on oversight is untested ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).
- Speed matters more than tokens. The curated server took a median of 9.5 seconds per chain run, against 15.3 to 39.3 for the CLI setups ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).
- The sheet drifts from the CLI. A wrong line costs failed calls, as the example below shows.
- Volume is low. Differences ran from under a tenth of a cent to a few cents per task. At a hundred tasks a day, the author calls that noise next to developer time ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).
- The model already knows the CLI. The study's CLI was absent from training data, so it did not measure familiar tools such as `git` or `gh` ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

The sheet is also a best case, because it was generated for the operations the tasks needed ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

Other work leaves the choice open. Claude Code [defers MCP tools behind tool search](https://code.claude.com/docs/en/mcp) by default. Anthropic describes [presenting MCP servers as code APIs](https://www.anthropic.com/engineering/code-execution-with-mcp), which lets agents compose without a CLI but needs a sandbox. A study of enterprise platforms found that giving terminal agents official documentation gave no clear overall success benefit ([Terminal Agents Suffice, arXiv:2604.00073v4](https://arxiv.org/abs/2604.00073v4)). Its agents retrieved that documentation during the task, which differs from a short sheet in the prompt. Irugalbandara's related work also reports that Smithery found native MCP ahead of a CLI with descriptions on GitHub's REST API in success, tokens, and time ([arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

## Example

This excerpt comes from the [command sheet used in the runs](https://github.com/leafmonkeylabs/cli-first-paper/blob/2df6e81bbd0d803d3f822b59d95709c011fbd611/pilot/cli_reference.md). Each entry gives usage, options, and output shape.

```markdown
Every command prints one JSON document on stdout with --json; messages go to stderr; a non-zero exit code means it failed. Money is a decimal string. Ids can be shortened to a unique prefix. `jq` is available.

### `salli accounts add CODE NAME TYPE [options] --json`
Add an account to the chart of accounts.
  --currency: ISO currency code [default: LKR]
Output: `{id: str, code: str, name: str, type: str, currency: str}`

### `salli ledger trial-balance [options] --json`
Print the trial balance (must net to zero).
  --from: YYYY-MM-DD
  --to: YYYY-MM-DD
Output: `{<account_id>: "<decimal>"}`
```

The sheet's header, the core's documentation and the author's prompt all promised shortened ids, and `entry add` rejected them. Raw tracebacks reached the context in 48 of 512 CLI runs, and 30 of those followed a shortened id ([Irugalbandara, arXiv:2612.25155v2](https://arxiv.org/abs/2612.25155v2)).

Test the sheet like code. In CI, run each documented input form against a test instance and compare the output with the stated shape. Include flags that change the shape. The study's regenerated sheet missed that `accounts list --balances` returns a different one.

## Key Takeaways

- Price a description change in your own harness before you switch between CLI and MCP.
- Before you allow composed scripts, decide what a reviewer must still see for each write.
- Re-measure after a model change, because the parts of the sheet that mattered differed between two models.

## Related

- [MCP-vs-CLI Cost Ratios Depend on Interface and Scaffolding](mcp-cli-cost-ratio-scaffolding-bound.md) — why a ratio from one harness does not transfer to yours
- [Choosing an Agent Tool Interface: Shell or Typed Catalog](agent-tool-interface-selection.md) — the success-rate side of the same choice
- [Write Tool Descriptions as Agent Onboarding Documents](tool-descriptions-as-onboarding.md) — what to put inside each description
- [Task-Described CLI Command Discovery](../context-engineering/task-described-cli-command-discovery.md) — for CLIs too large to preload, search commands on demand
- [Auth-Isolation as the MCP-vs-CLI Selection Heuristic](mcp-auth-isolation-vs-cli-selection.md) — when the credential boundary decides before cost does
