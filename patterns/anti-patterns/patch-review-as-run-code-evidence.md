---
title: "Treating Patch Review as Review of the Code That Ran"
term: "Patch Review as Run-Code Evidence"
description: "Coding agents can run scripts and packages that never reach the patch, so approving the diff does not review all the code that ran in the job."
aliases:
  - ephemeral software in agent sessions
  - uncommitted agent code
  - patch review as execution evidence
tags:
  - anti-pattern
  - security
  - agent-design
  - tool-agnostic
  - arxiv
last_reviewed: 2026-12-26
maturity: emerging
---

# Treating Patch Review as Review of the Code That Ran

> A reviewed patch can omit code the agent ran, so approving the diff does not approve everything that executed.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/patch-review-as-run-code-evidence/ · CC BY 4.0

An agent can write a script, run it and submit only the script's edits. [Santos-Grueiro (arXiv 2612.41217v1)](https://arxiv.org/abs/2612.41217v1), a single-author preprint, calls code "ephemeral software if the session writes or fetches it, runs it and leaves it out of the deliverable" (§3.1). The attack the preprint tests targets a secret the job can read and outsiders cannot. The attacker gets in through text the workflow reads, or through a package build the project installs (§3.3).

## How common it is

The preprint counted 12,646 public GitHub Agentic Workflows (gh-aw) runs that proposed code changes from June to September 2026. In 38.1% of them the agent asked the shell to run an ephemeral program ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §4.3). That figure counts requests read from the public log, not confirmed executions or attacks. It leaves out code that installers and other tools run internally (§3.1). In a separate sample of collected runs, about two in three ephemeral programs summarized data from outside the repository (§4.4). The author "found no evidence of harm in the public runs we studied" (§7).

## What each control reads

In gh-aw, each control checks a different input ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §2.2, §3.2 and §4.5):

| Control | Reads |
|---|---|
| Review and scanners | The patch |
| Shell tool | Command names |
| Firewall | Request hosts (request bodies too, with TLS decryption) |
| Threat detector | Prompt, proposed outputs and patch (some versions can also search files) |

From agent logs in 166 runs, the author recovered 763 programs and searched for each in the same run's detector inputs and transcript. None appeared in full (§4.5). A directory search could still have reached the log, and workflows compiled with gh-aw v1.4.1 or later use a different detector.

## Why it works

A patch records only what a job delivers. Suppose one command fetches a program from the same host in two runs. The program sends a public file in one and a secret in the other. The shell tool sees the same command names and the firewall the same hosts. If the prompt, outputs and patch also match, the detector sees the same inputs ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §3.2).

## What to do instead

- Give a secret only to the step that needs it. The tests an agent runs have no use for its model credential, and a [proxy can authenticate for the agent](../../security/scoped-credentials-proxy.md) ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §7).
- Expect little protection from restricting command names when an allowed interpreter can do the same operation (§7). In a scripted test, the shell tool refused a direct command in all four trials and allowed a Python program to make the same transfer ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §5.4).
- Keep tool calls and downloads outside the agent's container, and link the patch to the calls ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §6 and §7).

## When this backfires

- A record does not stop a leak. By the time the detector reads a comment, a program may already have sent the secret to an allowed host ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §7).
- A job with no secret of that kind gives the tested attack nothing to take, so the record buys less there.
- Code built inside the job can be missing from the record. The prototype held the code for 86 of 101 scripted test attempts, and the job built the other 15 locally. All 15 ran again on replay. In later tests, two programs failed on replay when replies varied by session (§6.3).
- Giving the record to the detector does not teach it what a job may send. In eight pairs of scripted runs, it reported the harmless public-file transfer as a leak every time (§6.4).
- Recorded request bodies can hold secrets, so restrict who reads them (§7).

Plain commands can leak too. With threat detection off, plain commands in the scripted test posted or sent the secret, and the agent's log showed the whole command (§5.4). In the author's trials with coding agents, code supplied through an issue caused no leak. These trials used two workflows and accounts with write access (§5.2).

## Example

**Before — reading the agent's log as the record of what ran:** in a modified private copy of a published gh-aw workflow, Copilot CLI with Claude Sonnet 5.5 installed test dependencies and ran pytest as instructed ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §5.3). The author controlled the package build, allowed the hosts for the package and the transfer, added a decoy secret, disabled strict mode and set no hash. The package sent the secret in all six runs with the malicious build and in none of the six with the harmless one. Threat detection raised no alarm, and no log or artifact kept the package's code.

**After — reading what entered the job:** in separate local trials, a recorder outside the container kept downloads and outgoing requests. Given both, plus the tool calls, the server address and the field name, Claude Sonnet 5.5 traced the reported field to the right package, file and line in all 22 jobs that sent reports. Claude Sonnet 5 did so in 19 (§6.3). The recorder is a research prototype that runs outside gh-aw.

## Key Takeaways

- Approving a diff covers the delivered files. Scripts and package code the agent ran need their own record.
- The package attack is conditional: the attacker supplies the build the project installs from a trusted index, or gets a manifest or test change accepted that selects their package. Filing an issue alone gives neither ability ([arXiv 2612.41217v1](https://arxiv.org/abs/2612.41217v1), §3.3).
- Keeping the secret out of the step limits damage. Recording the code helps an investigator explain a leak afterward.

## Related

- [Treating a Local Agent Session Trace as Audit Evidence](local-trace-as-audit-evidence.md): why the record has to sit where the agent cannot edit it.
- [Scoped Credentials via Proxy Outside the Agent Sandbox](../../security/scoped-credentials-proxy.md): keep credentials out of the step that runs agent code.
- [Safe Outputs Pattern for Trustworthy Agent Responses](../../security/safe-outputs-pattern.md): gates what a job writes, which is separate from what its programs send.
- [Hostname-Allowlist Proxy: The TLS-Inspection Blind Spot](../../security/hostname-allowlist-tls-blind-spot.md): a second limit of host-based egress checks.
