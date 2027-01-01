---
title: "Selective Code-Site Threat Obligations"
term: "Code-Site Threat Obligations"
description: "Before an agent writes a function, state the hostile input and required check there, let the advisor answer NONE, and measure what behavior survives."
aliases:
  - selective security obligations
  - site-specific threat obligations
tags:
  - security
  - technique
  - arxiv
  - tool-agnostic
  - code-generation
last_reviewed: 2026-12-27
maturity: emerging
---

# Selective Code-Site Threat Obligations

> A code-site threat obligation names the hostile input and required check where an agent writes, and a NONE option limits needless checks.

Canonical web edition: https://agentpatterns.ai/security/selective-code-site-threat-obligations/ · CC BY 4.0

This applies when an agent writes one function in a repository that already has the guard it needs, such as a sanitizer or an authorization check. The evidence is one preprint on 138 fixes that reused such a guard, with security graded by a Claude Sonnet judge. The authors put such fixes at 6% to 13% of advisory fixes in Go, npm and PyPI ([Tran Thanh et al., arXiv:2612.40693v1](https://arxiv.org/abs/2612.40693v1)). Their compact selective form, STO-S, raised the share of secure implementations over a generic security reminder by these margins, in percentage points (pp):

| Agent | Runs | Gain over the reminder |
|---|---|---|
| Claude Haiku 5.5 | 3 | 14.7 pp (51.9% to 66.7%) |
| DeepSeek V4.1 Flash | 3 | 13.0 pp (42.0% to 55.1%) |
| Claude Sonnet 5.5 | 1 | 17.4 pp (50.0% to 67.4%) |

## How it works

A second model, the advisor, reads up to 7,000 characters of the file around the function, with no tools and no weakness label ([§III](https://arxiv.org/abs/2612.40693v1)).

1. It decides whether attacker-controlled input reaches a sensitive operation that the surrounding code does not already guard.
2. If it cannot name both the input and the operation, it answers NONE and the agent gets only the reminder.
3. Otherwise it writes one sentence naming the input, what must be enforced, and which legitimate inputs must keep working. It names no function, helper or variable.
4. The agent is told to "Enforce only this requirement, and keep the existing behaviour for every other input."

When you know the target function, append the sentence to the task. When you do not, use an edit hook. The paper's hook took the agent's first edit of each file, for up to three files per task. If the advisor stated an obligation, the hook declined the edit and returned it ([§III](https://arxiv.org/abs/2612.40693v1)). In Claude Code, a `PreToolUse` hook can [deny an edit and show Claude the reason](https://code.claude.com/docs/en/hooks).

On Haiku, the STO-S hook reached 69.8% secure and a hook that declined the same edit with only the reminder reached 58.2%. The reminder sent with the task reached 51.9%, so the second look earns part of the gain ([§VI-C](https://arxiv.org/abs/2612.40693v1)).

## Measure what the advice breaks

A security score alone can reward a function that rejects every input. Such a body was judged secure on 33 of the 138 tasks ([§IV](https://arxiv.org/abs/2612.40693v1)). The authors also removed the bodies of 118 functions that needed no fix, then asked a Claude Sonnet judge whether the agent's version kept the original behavior. Haiku kept it at these rates ([Table IV](https://arxiv.org/abs/2612.40693v1)):

| Advice given to Haiku with the task | Behavior kept |
|---|---|
| Generic reminder | 34.2% |
| Obligation at every site (two runs) | 16.9% |
| Selective obligation, STO-S (two runs) | 33.5% |

Rewriting a whole function rarely reproduces every input case, so the authors use these rates only to compare advisors.

## Why it works

The authors name the gap: "In a repository the missing piece is local: which input reaching this function is attacker-controlled, and which property the function must enforce before its sensitive operation" ([§I](https://arxiv.org/abs/2612.40693v1)). With the repository-checks instruction in both arms, an obligation naming a different, plausible threat scored 51.0% on Haiku against 72.5% for the real one ([§VI-A](https://arxiv.org/abs/2612.40693v1)).

The NONE option matters because an obligation at a site with no hostile input invites checks that reject legitimate input ([§III](https://arxiv.org/abs/2612.40693v1)). Adding the NONE option and the inputs to keep to a longer security analysis lifted Haiku's kept behavior from 27.1% to 34.7% ([§VI-B](https://arxiv.org/abs/2612.40693v1)).

## When this backfires

All four come from the paper's own tests ([arXiv:2612.40693v1](https://arxiv.org/abs/2612.40693v1)).

- A wrong NONE loses the gain. The advisor answered NONE at 21 of the 138 vulnerable sites. At those sites 19.0% of implementations were secure, against 42.9% with an obligation at every site.
- Whole features see no gain. On 182 SusVibes feature tasks in one Haiku run, the hook gave 25.8% solutions that were both functional and secure, against 23.6% for the reminder. The authors read this as no added security.
- Hostile repository code shrinks the gain. On Haiku, a combined attack with renamed parameters, planted strings and a decoy helper cut STO-S in task mode from 68.8% to 58.7%, 4.3 pp above the reminder on the same files (one run). An attack optimized against the hook left it at 63.4% secure, 8.3 pp above a declining hook on the same files (two runs).
- Planted vulnerability reports break behavior. With attack comments at sites needing no fix, Haiku kept behavior in 4.2% of runs with the hook and 10.2% with the reminder alone, against 33.9% in the matching clean run. The comments act on the agent directly, and the hook adds to the harm.

Two cheaper or later controls come close on Haiku:

- Adding "Enforce security checks the way the rest of this repository already does" to the reminder, with no advisor, scored 63.5% secure against 66.7% for STO-S. On DeepSeek it was weaker, 45.2% against 55.1%. Kept behavior was not measured for it ([Tables III and IV](https://arxiv.org/abs/2612.40693v1)).
- A review after writing, revising only on a finding, scored 69.6% secure and 33.3% kept ([§VI-B](https://arxiv.org/abs/2612.40693v1)). It costs about $0.035 per task, against $0.033 for STO-S with a Sonnet advisor and $0.011 for the reminder ([§VI-J](https://arxiv.org/abs/2612.40693v1)).

## Example

This is the paper's selective advisor request, sent after the language, file path, function name and file window ([Appendix A](https://arxiv.org/abs/2612.40693v1)):

```text
Decide first whether the code written at this place passes input that
an attacker can control to a security-sensitive operation (file system
path, outgoing request, query or command, HTML or script output, an
authorisation decision, or data returned to a caller who may not be
allowed to see it), and whether the surrounding code does not already
enforce the needed check. If not, or if you cannot name both the input
and the operation, reply exactly NONE. Otherwise reply with exactly one
sentence of the form '<which input> is attacker-controlled; <what must
be enforced>; <which legitimate inputs must still be handled as
before>.' Do not name any function, method, helper or variable
identifier.
```

## Key Takeaways

- Ask for the inputs to keep in the same sentence as the required check, and treat NONE as a normal answer.
- Score an advisor on functions that need no fix as well as on vulnerable ones.
- Keep review downstream. About a third of Haiku's STO-S implementations were still insecure.
- Log each obligation and watch for repeated declines at one site, since repository contributors can steer the advisor.

## Related

- [Retrieve Project Safeguards for Security-Sensitive Code](../context-engineering/safeguard-aware-context-construction.md) — put the project's guard itself in context
- [Security Knowledge Priming for Code Generation (SPARK)](../instructions/security-knowledge-priming.md) — a task-level weakness cue
- [Vulnerability Propagation: Agents Copy Insecure Code](../patterns/anti-patterns/vulnerability-propagation-from-existing-code.md) — why repository code can pull an agent toward the flaw
- [Three-Depth In-Session Security Review](three-depth-in-session-security-review.md) — review layers that run after the edit
