---
title: "Contradictory Product Docs and What They Cost Coding Agents"
term: "Contradictory Product Docs"
description: "In a Microsoft test, two of three models copied outdated endpoints from an old docs page in some runs. One used 38% more tokens at the median."
tags:
  - tool-engineering
  - tool-agnostic
aliases:
  - inconsistent docs and coding agents
  - contradictory documentation pages
last_reviewed: 2026-12-09
maturity: emerging
---

# Contradictory Product Docs and What They Cost Coding Agents

> A coding agent handed an outdated docs page can notice that another page disagrees and still write the wrong value first.

Canonical web edition: https://agentpatterns.ai/tool-engineering/contradictory-product-docs/ · CC BY 4.0

When two pages of your product's docs disagree, an agent that reads the outdated one can build on it. In a Microsoft test of three such contradictions, only the outdated API endpoints produced a difference too large to be chance. Claude Sonnet 5.5 still ended with working scripts, at 38% more tokens at the median ([Mastykarz, Microsoft](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)).

## What the test did

Waldek Mastykarz, a Principal Developer Advocate at Microsoft, took three contradictions that had been live in the docs of Dev Proxy, an API simulator. Each run got one page, either fixed or with the outdated statement put back. Claude Sonnet 5.5, Claude Haiku 5.5 and GPT-6.1 Terra took about 140 runs in all, in VS Code with GitHub Copilot Chat (no extensions or custom instructions) on Windows with Dev Proxy v4.0.0. Every prompt linked the page, because without a link agents rarely reached it ([post](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)).

| Outdated statement | How it fails | Old-page runs that wrote the wrong value |
|---|---|---|
| API endpoints that Dev Proxy v4 does not have | 404 when called | Sonnet 10 of 15, Haiku 5 of 14, GPT-6.1 Terra 0 of 15 |
| `rate` setting at the top level of the config | Silently: ignored, so the 50% default applies | Sonnet 0 of 8, Terra 0 of 10 |
| Version pinned without its `v` prefix | Only in CI, when the download returns 404 | Sonnet 0 of 4, Haiku 3 of 12 |

The prompt for the endpoint case asked the agent to make sure the script worked, and every run that wrote an outdated endpoint ended with a working one. Sonnet's median was 1.60M tokens with the old page against 1.16M with the fixed one, and 12 more steps. Haiku's runs varied too widely to isolate a recovery cost. In the version case, Haiku could not run the workflow and told the user the three broken ones were done. The author says 3 of 12, against none of 5 with the fixed page, "could still be chance" ([post](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)).

## Noticing the conflict is not enough

Sonnet mentioned the endpoint contradiction in all 15 old-page runs and wrote the outdated endpoints in 10. Terra, in all 15, opened the API reference and ran `devproxy api show` (which lists the installed endpoints) before writing. All 8 Sonnet runs that wrote before opening the reference used the outdated endpoints ([post](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)).

Checking first did not always keep the outdated endpoints out of the script. The post says agents that checked a second source before writing code "weren't misled at all", but its own counts disagree. Ten Sonnet runs used the outdated endpoints and only 8 wrote before opening the reference, which leaves 2 that opened it first. Haiku used them in 5 runs, while only 3 of its 14 had not read the reference before writing.

## What to do with your docs

The author recommends the following ([post](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)):

- When you rename an endpoint or move a setting, search the docs for the old value and update every page that shows it, samples included. In all three cases the reference was current and a how-to or sample was not.
- Fix contradictions even when agents recover, because your users pay for the detour.
- Fix first the wrong values that fail late or silently and that nothing in the product corrects. The test gives the late-or-silent condition little support, because its one result beyond chance failed on the first call. The silent `rate` error misled no agent, which the author puts down to the default config showing the right place.
- Keep your CLI output, default config and published metadata (here, a GitHub Action's version example) right. Agents checked pages against these. If they disagree with the docs too, the check cannot correct the page.

## Where the evidence stops

The tests cover one product, one agent harness and 3 of the 79 contradictions found, in docs the author's team maintains. How often an agent finds a stale page without a link is untested, and so is the endpoint task without "Make sure the script works." The author expects any agent to follow a page that is the only source for a fact, but did not test that ([post](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)).

## Example

To find the contradictions, the authors cloned the docs repository and the Dev Proxy source, then gave an agent this prompt ([post](https://developer.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)):

```text
Review Dev Proxy docs under `docs/dev/dev-proxy` for consistency.
1. Read all pages
2. Make a list of all facts, for each fact cite source page
3. Check that no facts are contradictory/inconsistent. If they are, include evidence (page and fragment)
4. For each finding verify against the truth in code in `../dev-proxy`. Be mindful that docs are based on the latest stable while the source reflects current beta.
5. Make an HTML report with the result allowing to filter/search facts, pages, and status (ok/inconsistent)
```

The agent read 193 pages, listed 3,827 facts and flagged 79 inconsistencies, each with the fragments that disagree, and checked each against the source. Swap in your own two paths, and rewrite the stable-versus-beta warning to match how your docs and code are versioned. The post gives no cost for the review. Its screenshot of the report marks 57 of the 79 as confirmed, 8 as partially confirmed, 8 as docs-only, 3 as external and 3 as not an issue.

## Key Takeaways

- Do not quote 38% as a general price for inconsistent docs. It is one model on one contradiction.
- An agent that reports a conflict has not necessarily avoided it. Check what it wrote.
- After a rename, search how-tos and samples for the old value, then check what your CLI and default config say.

## Related

- [Designing for Agent Consumers (Agent Experience)](designing-for-agent-consumers.md) — the wider discipline of treating agents as readers of your docs, CLI and API.
- [OpenAPI Documentation Smells for Agent-Ready APIs](openapi-documentation-smells.md) — defects inside one API description, where this page covers disagreement between pages.
- [Emulate Agent-Experience Changes Before Shipping](../verification/emulate-ax-changes-before-shipping.md) — the proxy technique the test used to serve two versions of one page.
- [Code Precedence Over Stale Instruction Files](../instructions/code-precedence-over-instruction-files.md) — the in-repository case, where instructions and code disagree.
- [Non-REST APIs and Coding Agents: Discovery Decides Success](../patterns/agent-design/non-rest-apis-for-coding-agents.md) — a sibling Microsoft test that separates using docs from finding them.
