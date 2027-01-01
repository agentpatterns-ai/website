---
title: "Library Design for Coding Agents"
description: "Design a library so coding agents can test its output, see its inputs, and read docs for the installed version, then watch whether agents find them."
tags:
  - tool-engineering
  - tool-agnostic
aliases:
  - "designing libraries for coding agents"
last_reviewed: 2026-12-26
maturity: emerging
---

# Library Design for Coding Agents

> A library built for coding agents makes wrong output testable, keeps inputs declared in visible code, and ships version-matched docs.

Canonical web edition: https://agentpatterns.ai/tool-engineering/library-design-for-coding-agents/ · CC BY 4.0

Use these moves when your library can run without errors and still produce the wrong result. They come from Vercel's account of building [vgpu](https://github.com/vercel-labs/vgpu), its WebGPU library designed by and for agents ([Gonzalez Fernandez and Charles, 2026](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)). One vendor is describing its own library, and its eval suite says of itself, ["It is not a benchmark."](https://github.com/vercel-labs/vgpu/blob/7510e373990785fd3cd1ad2b87986c1688dcb6e3/apps/agent-evals/README.md)

Each move holds under a condition:

- A check helps only if it can fail on the real defect.
- Visible inputs should not push the setup code back onto every caller.
- Bundled docs need an entry point that agents reach in practice.

For errors, response size, naming, signatures, and headless access, see [Designing for Agent Consumers](designing-for-agent-consumers.md).

## Make wrong output fail a check

A successful compile misses some defects. In Vercel's words, "A shader can compile and run successfully while producing the wrong image" ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)).

vgpu renders in Node.js through Dawn, Chrome's WebGPU implementation, without opening a browser. A script reads the image's pixel values into an array and compares them with expected values. On Linux, a CPU renderer makes this possible without a GPU ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)).

The blog's first test checks that one pixel's blue value is within 1 of 128, and changing blue to 0.8 makes it fail. Blue is the same in every pixel of that shader. By our reading, a gradient drawn backwards would pass. Assert on values that change when the defect you fear occurs.

Two further moves narrow down where a failure is ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)):

- Check intermediate stages. Vercel drew a prism's light paths as lines before adding the glass material, shading, and bloom.
- Test a calculation on its own. A small test shader calls the same functions that render the glass and writes results into pixels. The test compares 16 sets of inputs with independent TypeScript calculations.

Charts, audio, layouts, and emitted SQL can also run cleanly and be wrong. Applying readback to them is our extrapolation, since the vgpu account covers shaders.

## Keep inputs visible in the code the agent reads

An early vgpu supplied time and screen resolution to shaders automatically. That cut setup code, but a reader had to know which inputs the library provided. In long sessions, after the conversation was compacted into a summary, agents sometimes redeclared them. The duplicate declarations caused compile errors ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)). The blog gives no count.

A second design, closer to raw WebGPU, made inputs clear but left a lot of setup code to review, even for simple effects. In the design Vercel settled on, the shader declares its inputs and the application supplies the values ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)):

```wgsl
struct Params {
  time: f32,
}
@group(0) @binding(0) var<uniform> params: Params;
```

```typescript
const gradient = effect(gpu, shader);
gradient.set({ params: { time: 1 } });
```

The library still sets up the GPU buffer and packs the value into the layout the shader expects. The names at the call site match a declaration the agent can open. A test can also keep `time` fixed so each render uses the same animation time ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)).

## Ship docs that match the installed version

Vercel ships vgpu's docs inside the npm package so agents can "read instructions for the version installed in their project, even when offline" ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)).

The repository's [agent skill](https://github.com/vercel-labs/vgpu/blob/c68f39bbd0ff9e0dbb24a4528b70328732c0b3b4/skills/vgpu/SKILL.md) routes agents to that copy. It tells them to treat the installed package's docs as the authority. It also warns that bare `npx vgpu` may download a missing package, so agents should not use it to discover the local version.

A version-matched copy counters [training-data gravity](../patterns/anti-patterns/training-data-gravity.md) only if an agent opens it.

## Watch agents use the library

Vercel gave agents a Next.js page with unoptimized rendering code and asked them to get it ready to merge. The task said to use `npx vgpu` and did not mention the package's shipping checklist ([vgpu blog](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)).

On the previous help text, GPT-5.6 Luna and Terra ran no `vgpu docs` command. Vercel gave `npx vgpu docs cat getting-started.md` its own line under a "Run this first" heading, with a line saying not to skip it. In one run each on that final wording, both models opened getting-started and the shipping guide, and only Terra measured performance ([vgpu PR #432](https://github.com/vercel-labs/vgpu/pull/432)).

Read these as single observations, with two limits from the same [pull request](https://github.com/vercel-labs/vgpu/pull/432):

- Help text cannot reach an agent that never runs it. The pull request reports that Terra looked at the top-level help in 2 of 4 runs.
- Models differ. On the previous help, all three `claude-sonnet-5` runs and the one `gemini-3.1-pro-preview` run opened getting-started on their own.

So give your target models a realistic task and read which commands they run. You can [emulate the change](../verification/emulate-ax-changes-before-shipping.md) before releasing it.

A separate benchmark, LibraryDesignBench, found that downstream agents underuse both agent-written and human-written libraries, reimplementing what those already provide. Its authors also gave one designer model, GPT-6 Astra, more prescriptive, agent-first guidance that included testing with subagents. Downstream scores for its libraries rose by 2.3 points and still fell just short of the production library's ([Orlanski et al., arXiv:2609.36730v1](https://arxiv.org/abs/2609.36730v1)).

## Why it works

An agent can act on a failure or a fact only when something exposes it. A controlled study of coding agents building web applications concluded that "A verification tool improves the output artifact only where its reach covers the way the application actually fails" ([Mehta, arXiv:2608.28795v2](https://arxiv.org/abs/2608.28795v2)).

Our reading is that pixel readback extends that reach from compile errors to output values. A declaration in a source file can be re-read after a conversation is summarized. Docs inside the dependency tie the reference to the version that will run.

## When this backfires

- The check is switched off. vgpu's glass-calculation test is skipped unless `VGPU_DOCKER_TEST` is `1` ([test source](https://github.com/vercel-labs/vgpu/blob/c68f39bbd0ff9e0dbb24a4528b70328732c0b3b4/apps/docs/app/%5Blang%5D/%28home%29/components/prism-background/pipelines/shared/glass/ray-footprint.test.ts)).
- Image baselines cross machines. Playwright warns that browser rendering "can vary based on the host OS, version, settings, hardware", among other factors ([Playwright visual comparisons](https://github.com/microsoft/playwright/blob/v1.56.0/docs/src/test-snapshots-js.md)). Generate and compare in the same environment.
- The check passes without your library. vgpu's gradient eval reads the PNG the agent leaves behind, so plain JavaScript that writes each pixel passes its gates ([eval README](https://github.com/vercel-labs/vgpu/blob/7510e373990785fd3cd1ad2b87986c1688dcb6e3/apps/agent-evals/README.md)).
- Quality is a matter of looks or motion. A pixel assertion tests only what you thought to assert, so keep a human review.
- The failure is intermittent. Vercel's agents sometimes redeclared inputs, so a clearer duplicate-declaration error might be cheaper than explicit wiring. That is our suggestion, and untested.
- Doc fixes wait for an upgrade. A mistake in bundled docs stays in each installed copy until the user upgrades, while a [hosted docs server](documentation-grounding-mcp-servers.md) is only as fresh as its index rebuild cadence.

## Example

vgpu's gradient eval shows assertions aimed at specific wrong images. It asks for a 128x128 horizontal gradient, red at the left edge and blue at the right. Its gates are ([eval README](https://github.com/vercel-labs/vgpu/blob/7510e373990785fd3cd1ad2b87986c1688dcb6e3/apps/agent-evals/README.md)):

- the image size
- both end columns within 2 levels per channel
- red falling and blue rising, with green at zero, across three probed rows
- a middle column that blends red and blue, between 32 and 223 per channel

The README explains that checking monotonicity alone would accept two flat halves joined by a hard step, or a ramp that passes through black. It would also accept an image that is correct only along the sampled line. The tolerance allows rasterizers to differ in the last bit or two. The middle window is wide because a correct midpoint is about 127 in sRGB space and about 186 in linear light.

## Key Takeaways

- Before trusting a new check, feed it the wrong output you fear and confirm it fails.
- When you remove an automatic input, keep buffer and layout work inside the library. Move only the names and values into user code.
- Treat help text as part of the interface. vgpu pins its help wording with a unit test ([vgpu PR #432](https://github.com/vercel-labs/vgpu/pull/432)).
- Repeat agent trials when your users change models.

## Related

- [Designing for Agent Consumers (Agent Experience)](designing-for-agent-consumers.md) — the wider surface rules for errors, naming, and signatures that these three moves sit beside.
- [Verification Surface: Match the Tool to the Failure](../verification/verification-surface-reach-and-cost.md) — which checking tool catches which class of failure, with cost figures.
- [Emulate Agent-Experience Changes Before Shipping](../verification/emulate-ax-changes-before-shipping.md) — test a help-text or docs change against a baseline before release.
- [Documentation-Grounding MCP Servers for Vendor SDKs](documentation-grounding-mcp-servers.md) — the hosted alternative to bundled docs, and the conditions it needs.
- [Training-Data Gravity: Agents Default to Deprecated APIs](../patterns/anti-patterns/training-data-gravity.md) — why agents default to old APIs, and why injecting current docs narrows the gap without closing it.
