---
title: "How AI Engines Cite — ChatGPT, Perplexity, Claude, Gemini"
description: "Platform-by-platform breakdown of how the major AI answer engines retrieve, evaluate, and select their sources for citation."
term: "How AI Engines Cite"
tags:
  - geo
  - technique
  - tool-agnostic
aliases:
  - "AI citation behavior"
  - "how LLMs cite sources"
  - "AI engine citation mechanics"
last_reviewed: 2026-07-20
maturity: established
---

# How AI Engines Cite

> The four major AI answer engines are four entirely different retrieval systems. Optimizing for one does not transfer to another.

Canonical web edition: https://agentpatterns.ai/geo/how-ai-engines-cite/ · CC BY 4.0

Learn it hands-on with the [Four Engines, Four Backends guided lesson](https://learn.agentpatterns.ai/geo/four-engines-four-backends/), which includes quizzes.

Only 11% of cited domains appear on both ChatGPT and Perplexity for identical queries ([Whitehat SEO, 2025](https://whitehat-seo.co.uk/blog/ai-engines-comparison-citations)). Search backends, freshness weights, and crawlers differ by platform. Work out which engine you are targeting before you optimize.

## The crawler split: training vs retrieval

Every major platform runs separate crawlers for training and real-time citation. Blocking the wrong bot has no effect on citation behavior ([Momentic AI Crawlers Guide](https://momenticmarketing.com/blog/ai-search-crawlers-bots)).

| Platform | Training bot | Retrieval bot | On-demand bot |
|----------|-------------|---------------|---------------|
| OpenAI | `GPTBot` | `OAI-SearchBot` | `ChatGPT-User` |
| Anthropic | `anthropic-ai`, `ClaudeBot` | `Claude-SearchBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | `PerplexityBot` | `Perplexity-User` |
| Google | `Google-Extended` (opt-out) | `Googlebot` | — |

To appear in AI answers while blocking training crawls, allow the retrieval bot and block the training bot in `robots.txt`. Retrieval bots: `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`.

Most AI crawlers cannot render JavaScript — only Googlebot, Applebot, and Bingbot execute JS. OpenAI and Perplexity crawlers see raw HTML only. Server-side rendering is mandatory ([Momentic AI Crawlers Guide](https://momenticmarketing.com/blog/ai-search-crawlers-bots)).

## Platform retrieval architectures

### ChatGPT — Bing-backed RAG

- Routes through Bing's index when web search activates — only 31% of prompts trigger live retrieval ([Whitehat SEO](https://whitehat-seo.co.uk/blog/ai-engines-comparison-citations))
- ChatGPT citations closely track Bing's top-10 results, so pages that rank highly on Bing are far more likely to be cited ([Whitehat SEO](https://whitehat-seo.co.uk/blog/ai-engines-comparison-citations))
- Takes 4.8% of citations from Wikipedia, a rate no other major platform matches ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025))
- Citations average 7.92 per response ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025))

### Claude — Brave Search backend

- Routes through Brave Search: Claude citations overlap Brave's top non-sponsored results 86.7% of the time ([TechCrunch, 2025](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/))
- Prioritizes high factual density — specific data points, named sources, verifiable statistics — and uses `Claude-SearchBot` for index crawling and `Claude-User` for on-demand fetches

### Perplexity — retrieval-first, always

- Runs its own large-scale index, and real-time search fires on every query without exception
- Averages 21.87 citations per response — 2.8x more than ChatGPT ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025))
- Applies the strongest freshness weighting of any major platform, favoring recent content over older material ([Metrics Rule, 2026](https://www.metricsrule.com/research/rag-author-markup-publication-date-citations/))
- Favors niche and community-generated sources at higher rates than other platforms ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025))

### Gemini — Google AI Overviews

- Draws from Google's own index and Knowledge Graph — no external backend
- Draws 52.15% of citations from brand-owned websites — the highest brand preference of any platform ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025))
- Multimodal content (text + images + video) receives higher citation rates than text-only pages ([ConvertMate Gemini Visibility Study](https://www.convertmate.io/research/gemini-visibility))
- Citation placement averages later in responses than ChatGPT ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025))

## Citation volume by platform

| Platform | Citations per response | Unique source domains |
|----------|----------------------|-----------------------|
| Perplexity | 21.87 | 37,399 |
| Google AI Overviews | 17.93 | 25,785 |
| ChatGPT | 7.92 | 42,592 |
| Microsoft Copilot | 2.47 | 111 |

## What predicts citation across all platforms

- Brand search volume — strongest cross-platform predictor (0.334 correlation), outperforming backlink metrics ([The Digital Bloom, 2025](https://thedigitalbloom.com/learn/2025-ai-citation-llm-visibility-report/))
- Content freshness — AI-cited URLs run 25.7% fresher than organic search results, so older pages drop off across all platforms ([Ahrefs, 2026](https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/))
- Embedded citations and statistics — adding citations and quotations increases AI visibility, with mid-ranked sites seeing the largest gains ([The Digital Bloom, 2025](https://thedigitalbloom.com/learn/2025-ai-citation-llm-visibility-report/))
- Factual density — specific claims, named sources, verifiable data
- Multi-platform presence — strong cross-platform citation presence compounds ([The Digital Bloom, 2025](https://thedigitalbloom.com/learn/2025-ai-citation-llm-visibility-report/))

## How fresh content needs to be

Freshness is now measured, not assumed. Across 17 million citations spanning seven platforms (February–March 2026), AI-cited URLs averaged 1,064 days old versus 1,432 days for organic SERP results — 25.7% fresher ([Ahrefs, 2026](https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/)). About half of cited pages had been published or updated within the prior 13 weeks. ChatGPT skews toward the newest content, while Google AI Overviews are the exception — citing older pages than the other engines ([Ahrefs, 2026](https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/)).

Ranking and citation have decoupled. Only about 38% of Google AI Overview citations come from pages ranking in the organic top 10 ([Ahrefs, 2026](https://ahrefs.com/blog/ai-overview-citations-top-10/)), so a strong SERP position no longer guarantees a citation. Freshness and other signals now select sources largely independently of rank. Keeping `Last-Modified` and `ETag` headers accurate — alongside a visible update date — helps crawlers register when a page has genuinely changed.

## Why citation behavior differs

Citation profiles follow retrieval architecture. ChatGPT inherits Bing ranking signals. Claude inherits Brave's bias toward factual content and away from ad-heavy domains. Perplexity's short-TTL crawler makes freshness the primary signal. Gemini filters through Google's Knowledge Graph, where brand authority (E-E-A-T) dominates. Signals do not transfer because the ranking mechanisms differ structurally.

## When this backfires

1. Backend changes invalidate the tactic. Claude's shift to Brave Search changed its citation profile overnight. Any optimization tied to a specific backend can become stale without warning.
2. Freshness optimization conflicts with depth. Perplexity rewards short-cycle publishing, while ChatGPT and Gemini weight authority. Publishing shallow content frequently to win Perplexity citations can suppress performance elsewhere.
3. Over-specialization reduces cross-platform citation. The 11% domain overlap between ChatGPT and Perplexity means winning both requires different content architecture, not the same page with minor tweaks.

## FAQ

**Why do ChatGPT and Perplexity not cite the same sources for the same query?**

Only 11% of cited domains appear on both ChatGPT and Perplexity for identical queries ([Whitehat SEO, 2025](https://whitehat-seo.co.uk/blog/ai-engines-comparison-citations)), because each platform runs its own retrieval backend — ChatGPT inherits Bing's rankings while Perplexity crawls its own index. Winning both requires different content architecture, not the same page with minor tweaks.

**Why does blocking an AI crawler sometimes have no effect on citation?**

Every major platform runs separate crawlers for training and real-time citation — for example Anthropic uses `anthropic-ai`/`ClaudeBot` for training but `Claude-SearchBot` for retrieval ([Momentic AI Crawlers Guide](https://momenticmarketing.com/blog/ai-search-crawlers-bots)). Blocking the training bot in `robots.txt` while leaving the retrieval bot open does not remove a page from citation results — it only stops that page from feeding future model training data.

**Which AI platform cites the most sources per response?**

Perplexity averages 21.87 citations per response — 2.8x more than ChatGPT's 7.92 ([Qwairy Q3 2025](https://www.qwairy.co/blog/provider-citation-behavior-q3-2025)) — because its retrieval-first architecture fires real-time search on every query without exception, unlike ChatGPT, which only triggers live retrieval on 31% of prompts ([Whitehat SEO](https://whitehat-seo.co.uk/blog/ai-engines-comparison-citations)).

**What happens to a page's citation performance when a platform switches search backends?**

The tactic that worked can silently stop working. Claude's shift to using Brave Search changed its citation profile overnight, so any optimization tied to a specific backend can become stale without warning ([TechCrunch, 2025](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/)). Because citation profiles follow retrieval architecture, a backend change resets which ranking signals matter for that platform.

## Key Takeaways

- Allow retrieval bots, block training bots in `robots.txt` — each platform uses separate user-agent strings
- Four backends: Bing (ChatGPT), Brave (Claude), own index (Perplexity), Google (Gemini)
- Server-side rendering is mandatory; most AI crawlers cannot execute JavaScript ([Momentic AI Crawlers Guide](https://momenticmarketing.com/blog/ai-search-crawlers-bots))
- Brand search volume is the strongest cross-platform citation predictor

## Related

- [AI Crawler Policy](ai-crawler-policy.md)
- [Atomic Pages and Chunking](atomic-pages-and-chunking.md)
- [Answer-First Writing](answer-first-writing.md)
- [Assertion Density](assertion-density.md)
- [SEO vs GEO](seo-vs-geo.md)
- [Topical Authority](topical-authority.md)
- [llms.txt](llms-txt.md)
- [Measuring GEO Performance](measuring-geo-performance.md)
- [Schema Markup for AI Citation](schema-and-structured-data.md)
- [GEO for Technical Docs](geo-for-technical-docs.md)
- [What Is GEO](what-is-geo.md)
