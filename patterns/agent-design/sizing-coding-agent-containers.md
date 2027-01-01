---
title: "Sizing Containers for Coding Agents Under CPU and Memory Limits"
description: "What CPU, memory and process limits do to a coding agent in a container: model wait hides part of the CPU cost, while memory kills can end a run silently."
tags:
  - agent-design
  - tool-agnostic
  - cost-performance
  - arxiv
aliases:
  - coding agent container sizing
  - agent sandbox resource limits
last_reviewed: 2026-12-24
maturity: emerging
---

# Sizing Containers for Coding Agents Under CPU and Memory Limits

> Sizing a coding agent container: model wait hides part of a CPU quota's cost, while a tight memory limit can kill the agent silently.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/sizing-coding-agent-containers/ · CC BY 4.0

The measurements come from one preprint, [Sehgal et al. (2026)](https://arxiv.org/abs/2612.33685v1). It ran Claude Code headless 2,199 times, mostly with Opus, under cgroup limits on Google Cloud VMs with 2, 4 and 8 vCPUs and no swap. Its real tasks are eleven Python issues from SWE-bench Verified. Treat its thresholds as starting points to check on your own agent and tests. Its CPU results hold for a quota, not for a smaller machine, which also changes the runtime's thread pools.

## CPU quotas cost less than they look

While the agent does the same work, a CPU quota slows only the local part of a run, and waiting for the model takes as long as before. Limits can also change what the agent does. At a quarter of a core, the smaller model Haiku did extra work on one coding task when a test printed its slow run time, but not on a second task. On a coding task at a quarter of a core, local work took 3.9 to 4.8 times longer across the three machine sizes. The user waited 1.8 to 2.6 times longer.

The paper estimates this with Amdahl's law. If `f` is the local share of an unlimited run and the limit makes local time `s` times longer, the run takes `1 + f(s - 1)` times longer. This assumes the model side does not change. Fed the measured `s`, it was within 10% of the measured slowdown on 52 of 68 limited settings in the first run set.

The local share `f` was 0.20 to 0.30 on small coding tasks and 0.17 to 0.73 on real tasks. For quotas below one core, Claude Code had `s` close to 1 divided by the quota. A one-task check found the same for Codex, but that estimate overstated local time by 31 to 98% for OpenHands.

Compare local time as well as wall time when you test a limit. A 50% cost on the machine reaches the user as 10 to 15% on the small tasks and 9 to 37% on the real ones.

At real platform sizes, six short tasks showed no detectable slowdown with 1 CPU or more, though the intervals were wide. At 0.25 CPU and 512 MB, all were still solved, but the wait was 1.74 times longer.

## Memory and process limits fail abruptly

These limits cost little until a threshold:

- A soft memory limit (`memory.high`) slows the run. A task that re-reads a 1 GB file ran at full speed down to 1,344 MB and was 3.4 times slower at 1,152 MB.
- A hard memory limit (`memory.max`) kills. A tool that needs 512 MB ran at 704 MB and was killed at 640 MB in all five runs.
- A process limit (`pids.max`) crashes the agent. With the limit at or below 12, 16 and 24 on 2, 4 and 8 vCPUs, Claude Code almost always aborted. Its runtime keeps more threads alive on larger machines.

The kernel can also kill the agent itself. With a test needing 700 MB under a 768 MB hard limit, the agent died in 9 of 20 runs. The run ended with no message, although its code was already correct in all nine.

A kill inside a test run can also go unnoticed. In a task whose tests needed about 810 MB under a 512 MB limit, the agent saw no error in 6 of 10 runs, and its final answer never mentioned memory.

## What to set

1. Give each agent at least one CPU, and more if tests run in parallel. The paper's tasks ran tests on one core.
2. Size memory from the test suite. A small coding task peaked at about 300 MB, with the agent holding about 150 MB, while one test suite needed 810 MB. Claude Code's [documented minimum](https://code.claude.com/docs/en/setup) is 4 GB+ of RAM.
3. Keep tool memory away from the agent. On one task, running each tool in a child memory cgroup, or raising its `oom_score_adj`, took agent kills from 9 of 20 runs to 0 of 20. Raising `oom_score_adj` made runs slower; the child cgroup did not.
4. Set the process limit above the agent's peak count of processes and threads on the target machine. One unlimited run measures it.
5. Measure CPU per agent with the machine full before you pack it. On the main task, throughput stopped growing at about four agents per vCPU, and an estimate from one agent alone was 2.3 to 2.5 times too high. A lighter task still gained at 16 agents on 4 vCPUs.

On Linux and WSL, Claude Code v2.1.233 or later offers a memory cgroup cap through [`CLAUDE_CODE_TOOL_MEMORY_LIMIT`](https://code.claude.com/docs/en/tools-reference#memory-limit-on-linux-and-wsl). One cap covers all Bash and PowerShell commands in the session, and Monitor commands from v2.1.246. If the cgroup cannot be set up, commands run uncapped and `claude --debug` logs why. The paper did not test this setting. We infer that the cap helps only if it trips before the container limit, so leave room for the agent.

On Kubernetes with cgroup v2, the kubelet's [`singleProcessOOMKill`](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/apis/config/types.go) option, when true, stops the kubelet setting `memory.oom.group` on containers. The [cgroup v2 documentation](https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/cgroup-v2.rst) says the tasks of a group with that flag are killed together. We infer that unless the option is true, a kill at the container limit takes the agent too, even if your tools carry a raised `oom_score_adj`.

## Why it works

A CPU quota pauses the cgroup once its share of each period is used, so it adds waiting and leaves the work unchanged. On the coding task, threads ran 6.3 seconds unlimited and 6.7 seconds at 0.25 core, while quota wait grew from 0.1 to 26.4 seconds. Model wait sits outside the quota, so only the local share stretches ([Sehgal et al., 2026](https://arxiv.org/abs/2612.33685v1)).

Under a hard memory limit, the kernel kills a process when reclaim is not enough. In all 60 kills on the 700 MB test task, it picked the largest, and the test died first. Where the agent also died, the cgroup had hit its limit again within seconds, leaving the agent as the largest process. The authors do not know why it was still full.

## Example

One typical run of the paper's coding task takes 21 seconds: 15 waiting for the model and 6 of local work. At 0.25 core it takes 39 seconds, with the same 15 of model wait and 24 of local work ([Sehgal et al., 2026](https://arxiv.org/abs/2612.33685v1)). Put the measured values in the formula: `f` is 6/21 and `s` is 3.9, so `1 + (6/21)(3.9 - 1)` gives about 1.8 times longer.

## When this backfires

- Heavy test suites dilute little. A long task with `f` of 0.73 ran 2.9 times longer at 0.25 CPU. At 1 CPU and 512 MB it ran 2.3 times longer, which the authors put down to memory reclaim on the strength of cgroup counters.
- Tool timeouts hide cost. In that same task at 0.25 CPU, the 2-minute default stopped long tests 1 to 5 times per run and the agent then ran smaller tests. That held the slowdown down, so check which tests ran.
- Heavier work can lose success under tight limits. No size changed whether the paper's tasks were solved, but [Anthropic measured](https://www.anthropic.com/engineering/infrastructure-noise) a 6 percentage point success gap between the most and least resourced Terminal-Bench 2.0 setups.
- A small fleet may not repay the work. Generous sizing can cost less than measuring `f` and thresholds for each project.

## Key Takeaways

- Model wait dilutes a CPU quota's cost. A test that reads only wall time can miss a real slowdown.
- A memory or process limit can end or distort a run with no message, so a clean final answer does not show the run was unaffected.
- Confirm that a tool memory cap is active before you rely on it.
- Every threshold comes from one preprint on a narrow Python workload.

## Related

- [Production Hosting Topology for Self-Hosted Agent SDK Runtimes](agent-sdk-hosting-topology.md) covers starting container sizes and measuring peak memory.
- [Container Operational Contracts for Durable Agent State](container-operational-contracts-agent-state.md) covers what survives when a container is replaced.
- [Runtime Resource Limits as Prompt Context](../../context-engineering/runtime-resource-limits-as-prompt-context.md) covers telling the model the limits its code must run within.
