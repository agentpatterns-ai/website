---
title: "Aggregating Independent Reviewers in AI Code Review"
term: "Independent Reviewer Aggregation"
description: "Several independent AI reviewers can catch more bugs than one pass. A vote threshold or an aggregator agent then decides which findings reach you."
tags:
  - code-review
  - testing-verification
  - multi-agent
  - tool-agnostic
aliases:
  - review finding aggregation
  - independent reviewer ensemble
last_reviewed: 2026-12-02
maturity: emerging
---

# Aggregating Independent Reviewers in AI Code Review

> Running several independent reviewers and merging their findings can catch more bugs, and the merge rule decides which findings and false alarms survive.

Canonical web edition: https://agentpatterns.ai/code-review/independent-reviewer-aggregation/ · CC BY 4.0

Independent reviewer aggregation gives the same review task to several reviewers in parallel, then merges their findings into one report. In a [committee review](committee-review-pattern.md), by contrast, each reviewer takes its own dimension. Consider it when all three conditions hold:

- The extra cost fits the stage you review at. GitHub designs the Lite tier of Copilot code review for frequent reviews as you iterate and its Max tier for a thorough pass before you merge ([GitHub Blog, 2026-11-30](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)).
- Your reviewers can miss different things, across separate runs or across models with different blind spots (same post).
- Something filters the combined list, such as a vote threshold or an aggregator agent (same post).

## Why it works

One review pass is a sample. GitHub's illustration assumes a reviewer with a 60% chance of flagging a particular bug. Two independent runs raise the chance that at least one flags it to 84%, and three raise it to 94%, at two and three times the cost ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)). The formula, `1 − (1 − p)^n`, is a model with an assumed probability. It holds only for independent runs.

Measured runs do vary. The SWR-Bench authors built a benchmark of 1,000 pull requests from 12 Python projects, with an LLM grading the reviews. They report that "Single passes of large language models exhibit significant randomness and miss different defects across runs" ([Zeng et al., arXiv:2509.01494v2](https://arxiv.org/abs/2509.01494v2)). When Gemini-2.5-Flash merged ten of its own review runs, recall reached 30.44% and F1 21.91%, up 118.83% and 43.67% on the unaggregated baseline ([arXiv:2509.01494v2](https://arxiv.org/abs/2509.01494v2)). The authors add that, to raise F1 further, improving precision by cutting false positives "remains a key priority".

The same paper reports that five aggregated Flash runs scored 20.48% F1, against 19.38% for one Gemini-2.5-Pro pass, at a lower API cost ([arXiv:2509.01494v2](https://arxiv.org/abs/2509.01494v2)). GitHub states a broader version: at a fixed price, several smaller independent reviewers on complementary models "often outperform a single reviewer powered by a stronger model" ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)). Its post shows no chart for that comparison.

Repetition has a limit. "Some bugs remain difficult for a given model to flag, no matter how many times it reviews a pull request" (same post). A second model can add coverage. On ReviewBench at $3 per pull request, mixing GPT-6.1 Sol and Claude Opus 5.5, both at high reasoning, raised the share of critical bugs caught to 66.2%. Repeating either one caught at most 61.3% (same post). ReviewBench is GitHub's own benchmark, so check [the caveats on ReviewBench scores](../verification/open-code-review-benchmarks.md) first.

A different vendor does not guarantee independence. A study of multiple-choice leaderboards and resume screening, not code review, found that "larger and more accurate models have highly correlated errors, even with distinct architectures and providers" ([Kim et al., arXiv:2506.07962v1](https://arxiv.org/abs/2506.07962v1)). By inference, correlated reviewers gain less than the formula predicts.

## Voting or agentic aggregation

Two reviewers may find the same bug, so the merge step deduplicates findings and removes false positives. Copilot code review uses two strategies ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)):

| | Voting | Agentic aggregation |
|---|---|---|
| Mechanism | Deduplicates, counts the reviewers behind each finding, and suppresses findings under a threshold | An agent reconciles all findings into one review; it can curate them, resolve disagreements, and double-check accuracy |
| Cost and time | Fast and cost-effective: deduplication takes only one-shot LLM calls | Takes longer and costs more |

Voting assumes that fewer votes signal lower confidence, and the right threshold can vary between pull requests. GitHub reports that agentic aggregation "produced higher-quality findings" in its experiments. The post gives no figures that compare the two on the same reviewers.

A checking step can also reject real findings. One study ran a quantized LLaMA3.1-405B on the C++ merge requests behind 45 fault reports at one company ([Lu et al., arXiv:2505.17928v2](https://arxiv.org/abs/2505.17928v2)). A meta-reviewer merged each reviewer's top five comments. Going from one reviewer to three raised both key-bug inclusion (the share of the reported faults the review caught) and the false alarm rate averaged over all merge requests, in all four context-slicing setups. The authors then added a validator after the merge. In the setup they call Left Flow, with three reviewers, it cut the false alarm rate from 87.81% to 75.37%. Key-bug inclusion also fell, from 31.11% to 20.00%. The study counts any comment unrelated to the reported fault as a false alarm.

## Setting it up in your own tool

These are recommendations inferred from the sources, so test each on past pull requests with known defects.

1. Give every reviewer the same diff, prompt, and tools, and keep each one blind to the others. Copilot code review uses the same tools and review prompt in every tier ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)).
2. Have each reviewer return findings in one shared format (file, line, defect, severity), so the merge step can match duplicates. Deduplicate before you count votes, so two wordings of one bug count once.
3. With two reviewers, a threshold of two keeps only the findings both raised.
4. Try a second model before you add a fourth copy of the first.
5. Record recall, precision, findings per review, cost, and wall-clock time for each reviewer you add. GitHub saw diminishing returns after the third run of the same reviewer ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)). The SWR-Bench authors saw them beyond five runs of one model, while cost kept rising linearly ([arXiv:2509.01494v2](https://arxiv.org/abs/2509.01494v2)). Find your own limit.
6. Sample the findings your filter drops, and count how many were real.

## GitHub's three tiers as a worked case

GitHub published these configurations and online results on 2026-11-30, calls them a snapshot, and says it will update them. Result figures come from the text descriptions of the post's charts ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)).

| | Lite | Balanced | Max |
|---|---|---|---|
| Reviewers | 4× GPT-5.6 Luna | 3× GPT-6.1 Sol | 4× GPT-6.1 Sol, 2× Claude Opus 5.5, 2× GPT-6 Astra |
| Merge step | Voting | Agent (GPT-6 Astra) | Agent (GPT-6.1 Sol) |
| Online precision | 69% | 75% | 73% |
| Recall | 57% | 61% | 67% |
| Findings per review | 1.24 | 1.14 | 2.01 |
| Median cost per review | $0.19 | $1.18 | $7.90 |
| Median time, minutes | 3.8 | 3.9 | 12.4 |

On these figures, Max gains 6 points of recall over Balanced and loses 2 points of precision, at about 6.7 times the median cost. Treat the table as a product comparison:

- Reviewer count, reviewer models, and merge step change together between tiers. The post reports no single-reviewer arm online.
- The design samples differ. The Lite and Balanced experiments involved 1.4 million pull requests, including external ones. GitHub designed and tested Max on 30,000 internal reviews from GitHub and Microsoft.
- GitHub estimates recall against issues that other agents or humans raised.
- The vendor is measuring its own product.

The post names no vote threshold for Lite. Max launched in public preview on 2026-10-28 ([GitHub Changelog](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals)). For choosing a level per pull request, see [Copilot adaptive review effort](copilot-adaptive-review-effort-secret-detection.md).

## When this backfires

- The reviewers share a blind spot. Some bugs stay hard for a given model to flag, however many times it reviews the pull request ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)).
- The missing input is project context. GitHub writes that "Your repository's context sets what it knows to look for, including your team's conventions, the exceptions you allow, and the mistakes your reviewers keep catching" ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)). By inference, another replica with the same context adds none of it.
- A strict threshold discards a real bug that too few reviewers flag, as the example shows at three votes.
- A weak filter meets a team with no time to triage. In the C++ study above, three reviewers merged by a meta-reviewer had a higher false alarm rate than one.
- You run Max on every iteration. Max takes 12.4 minutes at the median and 20.0 at the 90th percentile, and GitHub says it fits best as a final pass ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)).
- One strong reviewer with good context may be the better buy. The tier table cannot settle that, because it never varies reviewer count alone.

## Example

GitHub illustrates the threshold trade-off with a change to `src/catalog/service.py` ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)):

```python
from catalog import cache, repository as repo

CACHE_TTL_SECONDS = 60


def get_product(product_id):
    cached = cache.get(product_id)
    if cached is not None:
        return cached

    product = repo.find(product_id)
    if product is not None:
        cache.put(
            product_id,
            product,
            ttl_ms=CACHE_TTL_SECONDS,
        )

    return product


def rename_product(product_id, name):
    repo.rename(product_id, name)
```

Three independent reviewers report three findings:

| Candidate finding | A | B | C | Verdict |
|---|---|---|---|---|
| Cache expiration uses the wrong units | X | X | X | Real |
| Renaming a product leaves stale cached data | X | | X | Real |
| Missing products crash the endpoint | | | X | False |

The third finding is false because an unchanged file, `src/api/products.py`, already returns a 404:

```python
from catalog.service import get_product


def product_endpoint(product_id):
    product = get_product(product_id)

    if product is None:
        return 404, {"error": "Not found"}

    return 200, {"name": product["name"]}
```

| Vote threshold | True positives | False positives | Precision | Recall |
|---|---|---|---|---|
| 1 | 2 | 1 | 67% | 100% |
| 2 | 2 | 0 | 100% | 100% |
| 3 | 1 | 0 | 100% | 50% |

GitHub notes that an aggregator that checked `src/api/products.py` could drop the false positive and keep both real bugs, at the cost of a longer, more expensive review.

## Key Takeaways

- Choose the merge rule before you choose the reviewer count.
- A vote count measures agreement. It cannot tell a rare real bug from a rare false one, so any threshold above one can drop both.
- Quote GitHub's tier results as vendor data on three bundles, never as the effect of adding reviewers.
- Treat `1 − (1 − p)^n` as the optimistic case and measure overlap on your own changes.

## Related

- [Committee Review Pattern](committee-review-pattern.md) — reviewers split by dimension instead of repeating one task
- [Voting / Ensemble Pattern](../patterns/multi-agent/voting-ensemble-pattern.md) — voting on discrete outputs such as classifications
- [When a Second Model Helps in LLM Review](../verification/cross-model-review-independence.md) — evidence on which second reviewer to pair
- [Cloud Parallel Review Pattern](cloud-parallel-review-pattern.md) — fan-out with a verification step before deduplication
- [Copilot Adaptive Review Effort and Secret Detection](copilot-adaptive-review-effort-secret-detection.md) — how Copilot's Adaptive setting picks Lite, Balanced, or Max per pull request
