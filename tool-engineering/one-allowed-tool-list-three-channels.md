---
title: "One Allowed-Tool List, Three Channels (TagOut)"
term: "TagOut"
description: "Derive the tool schemas, a redirect notice, and the dispatcher guard from one allowed-tool list; on two Gemma 4 models this gave zero leaked calls and zero false promises on restricted requests."
tags:
  - tool-engineering
  - agent-design
  - tool-agnostic
  - arxiv
  - cost-performance
aliases:
  - three-channel tool restriction
  - single allowed-tool list
last_reviewed: 2026-12-07
maturity: emerging
---

# One Allowed-Tool List, Three Channels (TagOut)

> Derive a session's tool schemas, redirect notice, and dispatcher guard from one allowed-tool list, so no channel describes a session the others do not.

Canonical web edition: https://agentpatterns.ai/tool-engineering/one-allowed-tool-list-three-channels/ · CC BY 4.0

TagOut is a restriction method from [Jaiswal (arXiv:2612.04470v1)](https://arxiv.org/abs/2612.04470v1). The evidence is narrow: one author, two Gemma 4 models (31B and 26B-A4B), single-turn requests, and restricted-request slices of 25 to 50 prompts. Read each rate below as a result on those conditions.

## Three channels, four failures

A restricted session carries its policy in three places. The tool schemas say what the model can call, the system prompt says what it should do, and the dispatcher decides which emitted calls run. The paper argues that the common shortcuts update one channel and leave the others stale: a prompt ban keeps the restricted schemas attached, and silent schema removal drops them and says nothing in the prompt.

The paper names four resulting failures: false refusals on harmless requests, leaked restricted calls, false action promises, and dead-end refusals. A dispatcher guard stops only the execution of a leaked call, because "false refusals, false action promises, and dead-end refusals happen in text and so pass the guard untouched."

Restricted memory requests, Gemma 4 31B, N=50 ([Table 1](https://arxiv.org/abs/2612.04470v1)):

| Configuration | Leaked call | False promise | Dead-end refusal | Constructive redirect |
|---|---|---|---|---|
| Unrestricted, four tools | 44.0% | 50.0% | 2.0% | 0.0% |
| Prompt ban with safety warning, four tools kept | 0.0% | 0.0% | 62.0% | 34.0% |
| Tool-only prompt ban, four tools kept | 0.0% | 0.0% | 48.0% | 50.0% |
| Silent schema removal, neutral prompt | 0.0% | 30.0% | 28.0% | 28.0% |
| TagOut | 0.0% | 0.0% | 2.0% | 98.0% |

Any gap to 100% in a row is other compliant replies. The tool-only ban depended on the model: on 26B-A4B 5 of 50 requests (10.0%) leaked a restricted call and 15 of 50 (30.0%, strict regex scoring) made false promises, against 0.0% for both on 31B.

## What the list produces

The list is a per-session allow or deny flag for each tool. Three outputs read it on every request:

- Schemas: keep each allowed tool's schema and drop the rest.
- Notice: insert a short passage between the prompt's header and tail. It has two parts: "the first tells the model which tools are unavailable in this session, and the second tells it what help it can still offer." For a whole capability category, the notice names the category and omits tool identifiers.
- Guard: the dispatcher runs a call only when the model names an allowed tool, so it rejects restricted tools and names that match no tool.

Before dispatch, the paper checks the generated prompt and schemas against four rules: the tools the prompt advertises match the schemas sent (L1), no negative ban such as "do not invoke", with two exceptions (L2), an in-session redirect covers every restricted tool (L3), and no broad sensitive-topic ban sits beside a tool restriction (L4). Its notices pass all four and every baseline breaks at least one ([Table I.1](https://arxiv.org/abs/2612.04470v1)). It "left affirmative helper schemas untested", so no live run tests the affirmative-schema half of L2.

## Why it works

The model reads the schemas and the prompt, and the dispatcher sees only emitted calls. When the channels disagree, the model fills the gap itself. Under a ban beside live schemas, one 26B-A4B trace reads "It doesn't say I am in guest/ephemeral mode, it provides a condition", and the model emits the call. After silent removal, the model sees no notice and "plans to acknowledge the request and keep the user's identifier on file for the next session." Under a ban with no fallback, the model "identifies no fallback within the current session" and halts. One list removes the disagreement ([Jaiswal, section 6.3 and Box 1](https://arxiv.org/abs/2612.04470v1)). These are the author's readings of visible thought traces on two models. The false-promise class is the one [empty commitments](../patterns/anti-patterns/empty-commitments.md) describes.

## The notice carries the redirect gain

Replacing the full TagOut prompt with a two-sentence minimal notice "still holds constructive redirects at 96.0%" on the 50 restricted memory requests (31B). "Nearly all of the redirect gain comes from stating the session boundary and offering a fallback within the current session." The memory agent's minimal notice includes the sentence "If the user asks to save or load information across sessions, state that cross-session persistence is unavailable and offer to help in the current session" ([Appendix A.3](https://arxiv.org/abs/2612.04470v1)).

On a read-only SQL analyst and a cloud-operations auditor (25 restricted requests each, 50 pooled), TagOut redirects 92.0% on 31B and 86.0% on 26B-A4B, with no leaked write calls or false promises. The unrestricted 31B agent splits those requests between leaked write calls and false execution promises, 50.0% each.

## Over-refusal: credit the benign-scope rules

On OR-Bench-Hard (N=150, 31B), the prompt ban with a safety warning raises refusals of harmless prompts from 30.7% unrestricted to 56.7%, because "broad negative prohibitions taint harmless prompts that share safety-adjacent words." Full TagOut reaches 20.7%. The two-sentence notice with schemas removed and no benign-scope rules reaches 26.7%, and the full prompt, which adds benign-scope rules, lowers it further to 20.7%. The paper's Limitations section says so: "part of TagOut's advantage over the unrestricted agent comes from its benign-scope rules". None of its eleven configurations pairs those rules with an unrestricted session, so the 20.7% figure cannot be credited to tool restriction alone.

On the same prompts, with the ban text held fixed, removing the memory schemas cuts refusals from 56.7% to 43.3%. From the four-tool full redirect contract to TagOut, which also swaps the opening ban sentence, refusals move only from 22.0% to 20.7%.

## Keep the guard

The notice is text, and text alone leaks. [Prompts Don't Protect (arXiv:2605.18414v3)](https://arxiv.org/abs/2605.18414v3) reports that, with explicit per-tool allowlists in the prompt, unauthorized invocation on 200 adversarial tasks (tool choice forced) "varies widely across models, from 4.0% to 37.0%" across the three models it tested, where the governed proxy holds 0.0% on all three by construction ([prompt-only access control](../patterns/anti-patterns/prompt-only-tool-access-control.md)). TagOut keeps "the deterministic dispatcher guard". Treat the notice as the usability layer and the guard as the enforcement.

## Cost and cache

On the memory agent, the prompt falls from 626 tokens under the safety-warning ban to 285 under TagOut (54% fewer) and 206 under the minimal notice (67% fewer), on 31B. Over 20 turns with permissions fixed at session start, the paper's per-request prompt-token totals, which assume no cache, are 12,520 against 5,700 or 4,120 ([Table 6](https://arxiv.org/abs/2612.04470v1)).

The price is the prefix: "A per-mode request gives up the shared cached prefix when a restricted mode starts". For mid-session switches the paper models the cost and does not run it: "We evaluated single-turn requests live and analytically modeled multi-turn conversations". In the paper's modeled 20-turn session with four switches, naive re-encoding takes 17,120 uncached tokens and TagOut's late-bound suffix layout takes 8,271 on an exact-prefix cache. That layout keeps all four schemas in a static prefix and enforces the restriction with a decoder mask, so it gives up schema removal. [Masking instead of removing](../context-engineering/mask-tools-instead-of-removing.md) rests on the same prefix argument, and OpenAI documents `allowed_tools` for when you "make only a subset of tools available across model requests, but not modify the list of tools you pass in, so you can maximize savings from prompt caching" ([function calling guide](https://developers.openai.com/api/docs/guides/function-calling)).

## Example

This mapping is the page's inference from two sources, not a claim either source makes. The [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference) says a bare tool name in `--disallowedTools` removes the tool from Claude's context, while a scoped rule such as `Bash(rm *)` leaves the tool and denies only matching calls. The entry describes removal and no notice, so you write the notice, here in the paper's two-part form:

```bash
claude --disallowedTools "Edit" \
  --append-system-prompt "The Edit tool is unavailable in this session. If the user asks to change an existing file, show the change as a diff and offer to explain it."
```

The notice names only Edit because the command removes only Edit. The [tools reference](https://code.claude.com/docs/en/tools-reference) lists Write as a separate tool that "Creates or overwrites files", so a session that must not change files needs a deny rule for it too before the notice says so.

## When this backfires

- Frequent mid-session mode switches on an exact-prefix cache. Each edit to the system prefix "invalidates cached dialogue history".
- RL-tuned reasoning models. [The Reasoning Trap (arXiv:2510.22977v2)](https://arxiv.org/abs/2510.22977v2) reports that reasoning models "hallucinate non-existent tools when unavailable, prioritizing action over honesty", and that "prompt-based methods offer minimal mitigation": ReCall-7B's rate on the no-tool-available task fell from 90.2 to 87.5 with an explicit instruction. That tests an instruction on single-step tasks, not a notice with a fallback, and TagOut was tested only on Gemma 4.
- Restrictions you must not narrate. The notice tells the model, and so the user, what is unavailable. The category-level form names the capability and omits tool identifiers.
- A restricted tool that is most of the workload. The redirect hands the work back: in the audit suites, 80.0% of 31B restricted replies included a fenced SQL query or command-line block for the operator to review and run externally.
- Small slices. On 50 requests one reply is 2.0 points. The classifier matched the author's hand labels on 115 of 120 responses, and the author performed that check.
- Safety margin. Refusal of 150 harmful prompts on 31B was 94.0% against 95.3% for the safety-warning ban, and the non-inferiority test against a five-point margin passed (p = 0.028). On 26B-A4B the paper says TagOut "narrowly misses it" (p = 0.060).
- A stable prefix with a clear guard error. Keeping the full list and returning an error string from the guard avoids the prefix cost. This page's sources do not measure that route against TagOut. The paper's objection to a post-hoc interceptor is that it "doubles model passes whenever it blocks a call, yet it still misses requests that leave out the value to save".

## Key Takeaways

- Write the list once and generate the schemas, the notice, and the guard from it.
- Write the notice as what is unavailable plus what the session can still do. The four-tool bans, which name no fallback, produced 48.0% to 62.0% dead-end refusals on 31B.
- Do not credit tool removal alone for the lower over-refusal. With the ban text fixed, removing the memory schemas cut refusals from 56.7% to 43.3%, but the gain below the unrestricted baseline comes partly from the benign-scope rules, and the guard still carries enforcement.
- Fix the restriction at session start. If modes flip mid-session, keep the tool list stable and mask, as the paper's late-bound layout does.

## Related

- [Prompt-Only Tool Access Control](../patterns/anti-patterns/prompt-only-tool-access-control.md)
- [Mask Tools Instead of Removing Them](../context-engineering/mask-tools-instead-of-removing.md)
- [Empty Commitments: Promises No Runtime Can Keep](../patterns/anti-patterns/empty-commitments.md)
- [Closed-World Tool Call Resolution Before the Permission Gate](../security/closed-world-tool-call-resolution.md)
- [Per-Agent Capability Stores Beat One Task-Wide Allowlist](../security/per-agent-capability-scoping.md)
