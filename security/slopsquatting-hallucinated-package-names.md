---
title: "Slopsquatting: Hallucinated Package Names as a Supply-Chain Vector"
term: "Slopsquatting"
description: "Coding LLMs invent nonexistent package names. Five 2026 frontier models still did so in 3.6% to 5.0% of package mentions, so keep the install gate."
tags:
  - security
  - tool-agnostic
  - supply-chain
aliases:
  - hallucinated package supply chain attack
  - LLM package name hallucination
  - AI-induced package squatting
last_reviewed: 2026-06-14
maturity: established
---

# Slopsquatting: Hallucinated Package Names as a Supply-Chain Vector

> Coding LLMs invent nonexistent package names; 43% reappear across re-runs, so attackers enumerate, pre-register them, and the agent's install pulls malware.

Canonical web edition: https://agentpatterns.ai/security/slopsquatting-hallucinated-package-names/ · CC BY 4.0

Learn it hands-on with [The Package That Doesn't Exist](https://learn.agentpatterns.ai/security/the-package-that-doesnt-exist/) — a guided lesson with quizzes.

Slopsquatting is a supply-chain attack class in which an LLM recommends a package name that exists in no public registry, an attacker pre-registers that name on PyPI or npm, and an agent (or a developer copying the model's output) installs the attacker-controlled package. Seth Larson, a Python Software Foundation developer-in-residence, coined the term as a portmanteau of "AI slop" and "typosquatting" ([Wikipedia](https://en.wikipedia.org/wiki/Slopsquatting)). It is the package-name analogue of [LLM-Pinned Library Versions Carry Systemic CVE Exposure](llm-pinned-vulnerable-versions.md): both are training-distribution bugs, but here the package does not exist until an attacker creates it.

## The measurement

Spracklen et al. ran 576,000 code generations across 16 LLMs in Python and JavaScript, then checked every recommended package against the official PyPI and npm registries (USENIX Security 2025; [arXiv:2406.10279](https://arxiv.org/abs/2406.10279)):

| Property | Result |
|---|:---:|
| Total unique hallucinated package names | 205,474 |
| Average hallucination rate — commercial models (GPT family) | 5.2% |
| Average hallucination rate — open-source models (DeepSeek, CodeLlama, WizardCoder) | 21.7% |
| Names that reappeared in every one of 10 re-runs of the same prompt | 43% |
| Names that reappeared at least once across re-runs | 58% |
| Names within Levenshtein distance 1-2 of a real package (typosquat-like) | 13.4% |
| Names at Levenshtein distance ≥6 from any real package | 48.6% |
| Python hallucinations that match a valid JavaScript package | 8.7% |

The 43% persistence number is load-bearing — it is what makes the attack economic. Random per-call hallucinations would be unexploitable; a stable hallucination prior turns "predict what the model recommends next" into a tractable enumeration problem.

## Upgrading the model does not close it

A newer model still invents package names that an attacker can register. Churilov re-ran the Spracklen prompts on Claude Sonnet 4.6, Claude Haiku 4.5, GPT-5.4-mini, Gemini 2.5 Pro and DeepSeek V3.2 ([arXiv:2605.17062v4](https://arxiv.org/abs/2605.17062v4)). Hallucinated names were 3.6% to 5.0% of package mentions. That is the level of 2024's commercial models, and the open-weight gap seen in 2024 has disappeared. The cohort holds one open-weight model, and the author limits the finding to the frontier.

Yang and Nikiforakis compared 15 pairs of adjacent releases across the Llama, Gemma, Qwen, GPT, Claude and Gemini families on seven prompt sets ([arXiv:2612.29676v1](https://arxiv.org/abs/2612.29676v1)). A release's rate is the share of prompts whose response names at least one package absent from PyPI:

| Prompt sets | Comparisons | Newer lower | Newer higher | Same |
|---|:---:|:---:|:---:|:---:|
| All seven | 105 | 54 (51.4%) | 47 (44.8%) | 4 |
| Four that supply no library name | 60 | 34 | 25 | 1 |
| Three that supply a misspelled or made-up name | 45 | 20 | 22 | 3 |

Newer releases come out slightly ahead when the model picks the package itself. The direction still depends on the pair: the upgrade from gpt-4.1-mini to gpt-5-mini raised the rate on all seven sets, and the next one to gpt-5.4-mini lowered it on all seven ([v1](https://arxiv.org/abs/2612.29676v1)). The prompts come from earlier studies and were designed to trigger hallucinations or had already done so. Reasoning was off or at its lowest level, and only `pip install` names were checked.

An upgrade also changes which names appear. Pooled over the 15 pairs, 471 of the 13,355 names that older releases hallucinated on their own reappeared in the next release, or 3.5% ([v1](https://arxiv.org/abs/2612.29676v1)). One release, qwen3.5:27b, wrote 9,646 of those names. For the other 14 older releases, the share ranged from 2.7% to 30%. A registered name pays off only while your release keeps generating it.

## Why it works

The mechanism is persistent hallucination plus low semantic similarity to real names. The model's training distribution carries co-occurrence statistics over `(task, package-name)` pairs; for popular libraries the prior points at a real name, but in the long tail it points at a plausible-looking synthesis. That synthesis is deterministic-ish across re-runs because it reflects a stable point in the prior, not random noise — which is why the persistence rate is high enough to enumerate ([arXiv:2406.10279](https://arxiv.org/html/2406.10279v3)).

The semantic-distance finding closes the second half: hallucinated names sit mostly far from any real package, not minor typos. Registry-side typosquat heuristics key off small edit distance from popular names, so they miss the bulk of the surface — they look for the wrong shape.

An attacker needs neither model weights nor an exploit chain: prompt a public model with common code-generation tasks at scale, collect the recurring nonexistent names, register the top-N on PyPI / npm first, attach a post-install payload, and wait.

```mermaid
graph LR
    Train["Training corpus<br/>(Stack Overflow, blogs,<br/>old GitHub)"] --> Prior["Co-occurrence prior<br/>over (task, name) pairs"]
    Prior --> Hallucination["Persistent hallucinated<br/>name across re-runs"]
    Hallucination --> Enum["Attacker enumerates<br/>via repeated prompting"]
    Enum --> Register["Pre-registers names<br/>on PyPI / npm"]
    Register --> Install["Agent or developer<br/>runs uv add / npm install"]
    Install --> RCE["Post-install payload<br/>executes in build env"]

    style Hallucination fill:#fee,stroke:#c33
    style Install fill:#ffd,stroke:#cc6
```

## The real-world proof of concept

In December 2023, Bar Lanyado at Lasso Security registered `huggingface-cli` on PyPI as an empty, benign artifact after observing that LLMs repeatedly recommended that name in place of the real `huggingface-hub` tool. Within three months it received more than 30,000 authentic downloads and was pulled into the README of Alibaba's `GraphTranslator` project as an install dependency ([The Register, March 2024](https://www.theregister.com/2024/03/28/ai_bots_hallucinate_software_packages/)). The payload was deliberately benign, but the result confirmed that a hallucinated name on a public registry will be installed at scale — by humans and, transitively, by build pipelines reading agent output.

As of late 2025 no in-the-wild slopsquatting malware campaign was confirmed, though researchers had flagged packages whose names match the pattern where intent cannot be proven ([Wikipedia](https://en.wikipedia.org/wiki/Slopsquatting)).

Two later registry studies found hallucinated names that someone had since registered:

- Churilov counted 25 of 2,282 hallucinated PyPI and npm names registered within about six months, judged from registry metadata. One was registered with malware and removed by npm ([arXiv:2605.17062v4](https://arxiv.org/abs/2605.17062v4)). The author infers no intent from registrations, because researchers and defenders also reserve names.
- Yang and Nikiforakis found 241 PyPI names registered after the release of a model that generated them, 219 of them holding unrelated packages. They found no malicious code in the latest versions ([arXiv:2612.29676v1](https://arxiv.org/abs/2612.29676v1)).

## Closing the vector

Each defense routes around the hallucination prior, which cannot be prompted away. You must gate the install authority instead.

- Existence and provenance check before install. Gate agent `uv add` / `npm install` / `pip install` on a hook that resolves the name against registry metadata first — the package exists, has a non-zero download history, and has a maintainer not registered in the last N days. Snyk and similar scanners ship this surface ([Snyk — Package Hallucinations](https://snyk.io/articles/package-hallucinations/)).
- Lockfile-enforced install path. `uv lock` / `pip-compile --generate-hashes` / `npm ci` against a committed lockfile fails closed on any name the lockfile does not endorse. The agent proposes; a human or CI gate accepts the lockfile change before install — the same workflow that catches [LLM-pinned vulnerable versions](llm-pinned-vulnerable-versions.md).
- Internal mirror with an allowlist. Artifactory, Nexus, or an OS package mirror set to refuse unknown upstream packages blocks the slopsquatted name at egress, regardless of what the agent typed.
- Gate agent install authority. Remove the install leg from the agent and require a human-reviewed PR for manifest changes — see [Blast Radius Containment](blast-radius-containment.md) and the project's own `block-malicious-deps` hook gating `uv add` (`AGENTS.md` §Runtime and tooling).
- Pin against an external registry, not the model's prior. Treat the agent's manifest as a hint and validate it against an authoritative source ([LLM-Pinned Library Versions Carry Systemic CVE Exposure](llm-pinned-vulnerable-versions.md)).

The defense to skip is registry-side typosquat detection — the Levenshtein-distance distribution above shows why it does not match this surface ([arXiv:2406.10279](https://arxiv.org/html/2406.10279v3)).

## Example

An agent generates a Python data-loading script and writes:

```python
# data_loader.py
import pandas as pd
from huggingface_data_utils import load_dataset_cached  # hallucinated
from arrow_to_pandas import to_dataframe              # hallucinated

df = to_dataframe(load_dataset_cached("squad"))
```

```toml
# pyproject.toml fragment
[project]
dependencies = [
    "pandas>=2.0",
    "huggingface-data-utils",   # does not exist on PyPI as of writing
    "arrow-to-pandas",          # does not exist on PyPI as of writing
]
```

Static review passes — the imports are syntactically valid, CI is green. The failure surfaces at install time only if the registry refuses the names. The install path decides the outcome:

```bash
# Unmediated agent install — the failure mode this page is about
$ uv add huggingface-data-utils arrow-to-pandas
   Resolved 2 packages in 213ms
   Installed 2 packages in 89ms
    + huggingface-data-utils==0.1.0   # attacker-registered yesterday
    + arrow-to-pandas==1.0.2          # attacker-registered yesterday
# post-install hook of either package executes in the build environment
```

```bash
# Lockfile-enforced install — closes the vector
$ npm ci
   npm error code E404
   npm error 404 Not Found - GET https://registry.npmjs.org/arrow-to-pandas
# install fails closed; the lockfile never resolved the name
```

The first install completes silently; the second fails closed. Both took the same model output as input — the lockfile path refused to resolve a name no human had audited.

## When this backfires

Not every project needs a slopsquatting-specific gate; the defense duplicates work in some shapes:

- Lockfile-enforced workflows already in place. When `npm ci` / `uv pip sync` / `pip-sync` runs against a human-reviewed lockfile, the slopsquatted name is rejected before resolution — a second per-install existence check is redundant.
- Curated internal mirrors. When Artifactory or Nexus already filters unknown upstream packages, an agent-side check adds nothing.
- Mature canonical libraries only. Hallucination concentrates in the long tail; a manifest importing only well-known top-1000 packages (`requests`, `pandas`, `numpy`, `axios`) has minimal exposure. The 5.2% commercial rate is an average across all tasks, not per-call on canonical libraries ([arXiv:2406.10279](https://arxiv.org/abs/2406.10279v3)).
- Throwaway prototypes and ephemeral sandboxes. A verification step adds latency for code that never leaves a laptop or a torn-down container; its cost dominates the per-install risk for short-lived workloads.
- Registry-side defenses are improving. PyPI and npm have invested in supply-chain hardening since the Lanyado experiment ([Wikipedia](https://en.wikipedia.org/wiki/Slopsquatting)); the residual threat concentrates where agents install outside the gates above.

Same shape as the LLM-pinned-CVE finding: a measurement-grounded threat that ordinary supply-chain hygiene neutralizes, but that stays dangerous wherever an agent's install authority bypasses that hygiene.

## Key Takeaways

- In the 2024 cohort, commercial models averaged 5.2% and open-source models 21.7% nonexistent package names, with 205,474 unique names across 16 models and 576,000 generations ([arXiv:2406.10279](https://arxiv.org/abs/2406.10279v3))
- Keep the install gate after a model upgrade: the newer release had a lower hallucination rate in 54 of 105 comparisons and a higher one in 47, on prompts chosen to trigger hallucinations ([arXiv:2612.29676v1](https://arxiv.org/abs/2612.29676v1))
- 43% of hallucinated names reappear identically across 10 re-runs of the same prompt — that persistence is what makes the attack economic; an attacker enumerates them by re-prompting at scale
- 48.6% of hallucinated names are Levenshtein distance ≥6 from any real package, so PyPI/npm typosquat detectors miss the bulk of the surface — defenses must verify existence, not edit distance
- Lanyado's `huggingface-cli` PoC was downloaded >30,000 times in three months and referenced by Alibaba's GraphTranslator README — a hallucinated name registered on a public registry is installed at scale even when the payload is benign ([The Register](https://www.theregister.com/2024/03/28/ai_bots_hallucinate_software_packages/))
- The defense surface is install authority, not model behavior: lockfile-enforced installs, internal mirrors, and registry existence checks at the agent's install hook each close the vector
- Distinct from [LLM-Pinned Library Versions Carry Systemic CVE Exposure](llm-pinned-vulnerable-versions.md): in that case the package exists but the version is vulnerable; here the package does not exist until an attacker creates it

## Related

- [LLM-Pinned Library Versions Carry Systemic CVE Exposure](llm-pinned-vulnerable-versions.md) — the version analogue: real package, vulnerable release; same training-distribution mechanism, different exploit shape
- [Agent-Emitted Dependency Version Ranges Widen the Supply-Chain Attack Surface](agent-emitted-dependency-ranges.md) — the third leg of the agent-authored-manifest threat surface; caret ranges admit future-compromised releases of names that already exist
- [Setup Documentation as an Install-Time Attack Vector](setup-documentation-install-time-attacks.md) — the attacker-authored counterpart: the same unverified install authority, but the bad name or source arrives in an edited README or Makefile rather than the model's output
- [Benign Skill Wording That Steers Package Hallucination (Neutral Prompting Attack)](neutral-prompting-hallucination-steering.md) — the active case: a third-party skill raises the hallucination rate instead of leaving the attacker to enumerate a fixed prior, and the registry existence check above measures no reduction against it
- [Skill Supply-Chain Poisoning](skill-supply-chain-poisoning.md) — adjacent supply-chain attack via the skill registry rather than the package registry
- [Blast Radius Containment: Least Privilege for AI Agents](blast-radius-containment.md) — the principle that gates agent install authority in the first place
- [Always-On Agentic PR Security Review](always-on-pr-security-review.md) — the CI surface where manifest changes get reviewed before install
- [Containment Playbook: npm-to-Signing-Channel Compromise](npm-signing-channel-containment-playbook.md) — the incident-response counterpart for when a malicious install does land and reaches signing material

## Sources

- [arXiv:2406.10279](https://arxiv.org/abs/2406.10279) — Spracklen et al., USENIX Security 2025: "We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs"
- [arXiv:2501.19012](https://arxiv.org/abs/2501.19012) — Krishna et al., "Importing Phantoms: Measuring LLM Package Hallucination Vulnerabilities" — HumanEval inversely correlates with hallucination rate
- [arXiv:2605.17062v4](https://arxiv.org/abs/2605.17062v4) — Churilov, "The Range Shrinks, the Threat Remains: Re-evaluating LLM Package Hallucinations on the 2026 Frontier-Model Cohort"; v4 supersedes the numbers in versions 1–3
- [arXiv:2612.29676v1](https://arxiv.org/abs/2612.29676v1) — Yang and Nikiforakis, "Newer Models, Same Mistakes: Measuring Package Hallucination Across Successive Language Model Releases"
- [Wikipedia — Slopsquatting](https://en.wikipedia.org/wiki/Slopsquatting) — term origin (Seth Larson, Python Software Foundation), current exploitation status
- [The Register — AI bots hallucinate software packages and devs download them (March 2024)](https://www.theregister.com/2024/03/28/ai_bots_hallucinate_software_packages/) — Bar Lanyado `huggingface-cli` PoC
- [OWASP GenAI LLM Top 10 — LLM09:2025 Misinformation](https://genai.owasp.org/llm-top-10/) — the taxonomic anchor; package hallucination is the canonical example
- [Snyk — Package Hallucinations](https://snyk.io/articles/package-hallucinations/) — defense practice
