---
title: "Cross-Cycle Consensus Relay"
description: "A structured relay document that agents read at cycle start and write at cycle end, preserving decisions and forward momentum across multi-session autonomous loops."
term: "Cross-Cycle Consensus Relay"
tags:
  - agent-design
  - memory
  - tool-agnostic
  - loop-engineering
aliases:
  - consensus relay document
  - cross-session relay pattern
last_reviewed: 2026-06-12
maturity: emerging
---

<!-- source: nibzard/awesome-agentic-patterns (Apache 2.0, https://github.com/nibzard/awesome-agentic-patterns) — retain attribution per license -->

# Cross-Cycle Consensus Relay

> A structured relay document that agents read at cycle start and write at cycle end, preserving decisions and forward momentum across multi-session autonomous loops.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/cross-cycle-consensus-relay/ · CC BY 4.0

## The problem

Long-running autonomous loops — agents working over hours or days across repeated sessions — fail in three predictable ways when cross-session state is unstructured. [Anthropic's engineering team identified this directly](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents): "each new session begins with no memory of what came before," requiring explicit structured handoff artifacts so agents can "quickly understand the state of work when starting with a fresh context window."

- Drift: each restart discards prior decisions. The agent starts again with no awareness of what was already resolved.
- Repetition: agents re-debate questions settled in earlier cycles, wasting tokens and compute on resolved trade-offs.
- Stalls: without a [convergence signal](../../loop-engineering/convergence-detection.md), loops spin forever without producing output.

A progress file records what happened. The relay addresses why it happened and what must happen next — a reasoning contract, not a log.

## Relay document schema

The relay document is a single markdown file structured to drive the next cycle's reasoning, not to archive the current one. Every field serves a forward purpose:

| Field | Purpose |
|---|---|
| Current Phase | Progress checkpoint — where in the overall workflow |
| What We Did This Cycle | Recent history — compact, not exhaustive |
| Key Decisions Made | Institutional memory with rationale — prevents repetition |
| Active Projects | In-flight work state — what is underway |
| Metrics | Performance tracking — quantified progress signals |
| Next Action | Single directive for the following cycle |
| Open Questions | Forward pressure points — unresolved issues to carry forward |

Keep the relay under ~2,000 tokens to preserve context window space for agent reasoning. Archive older decisions to `memories/archive/` as the document grows. Commit the relay to Git after each cycle for audit trail and human inspection.

## Atomic write protocol

Write the relay atomically to prevent partial-write corruption on crash or restart:

```bash
cat > memories/.consensus.tmp << 'EOF'
## Current Phase
Implementation — auth module complete, starting profile page

## Key Decisions Made
- JWT over sessions: simpler deployment (2026-04-09)
- Postgres over SQLite: concurrent write requirement (2026-04-09)

## Next Action
Implement POST /profile endpoint with validation

## Open Questions
- Rate limiting strategy for profile updates?
EOF
mv memories/.consensus.tmp memories/consensus.md
```

Write to a temp file in the same directory, then rename. The rename is atomic on POSIX filesystems — the relay is either fully updated or unchanged, never in a partial state ([`rename(2)`](https://man7.org/linux/man-pages/man2/rename.2.html): "If newpath already exists, it will be atomically replaced").

## Convergence detection

Compare the Next Action field across consecutive cycles. If two cycles produce identical directives, the agent is stalling — it cannot make progress without intervention.

When you detect a stall, inject a direction-change signal into the next cycle's prompt:

```bash
prev_action=$(sed -n '/## Next Action/{n;p}' memories/prev_consensus.md)
curr_action=$(sed -n '/## Next Action/{n;p}' memories/consensus.md)

if [ "$prev_action" = "$curr_action" ]; then
  STALL_SIGNAL="STALL DETECTED: previous cycle produced same next action. You must change approach."
fi
```

The [nibzard/awesome-agentic-patterns catalog](https://github.com/nibzard/awesome-agentic-patterns/blob/main/patterns/cross-cycle-consensus-relay.md) defines escalating convergence rules that complement stall detection: Cycle 1 brainstorms with ranked options, Cycle 2 selects a winner and validates via pre-mortem, Cycle 3 and beyond ship artifacts only — discussion is prohibited after the decision cycle.

## Relay versus progress file

| Aspect | Relay Document | Progress File |
|---|---|---|
| Primary purpose | Drive next-cycle reasoning | Record completed work |
| Key Decisions field | Yes — with rationale | No |
| Next Action field | Yes — single directive | No |
| Convergence detection | Via Next Action comparison | Not applicable |
| Structure | Schema-disciplined | Flexible |
| Token budget | ~2,000 token cap | Grows with project |

The relay complements a [progress file](agent-harness.md) and [trajectory logging](../../observability/trajectory-logging-progress-files.md) — it does not replace them. Run both: the relay guides reasoning; the progress file tracks completion status.

## Trade-offs

Advantages: full context recovery after crashes; prevents drift through structured handoff; human-readable for inspection; Git-diffable for audit.

Limitations: schema discipline must stay consistent — degraded structure degrades reasoning; a single-file relay becomes a bottleneck for loops running faster than once per minute; relay size grows and needs periodic archiving.

## Example

A minimal loop wrapper that reads the relay at cycle start and writes it atomically at cycle end:

```bash
#!/usr/bin/env bash
# cycle-runner.sh

RELAY="memories/consensus.md"
PREV_RELAY="memories/prev_consensus.md"
MAX_CYCLES=10
CYCLE=0

while [[ $CYCLE -lt $MAX_CYCLES ]]; do
  echo "=== Cycle $((CYCLE + 1)) ==="

  # Stall detection
  STALL_SIGNAL=""
  if [[ -f "$PREV_RELAY" ]]; then
    prev=$(sed -n '/## Next Action/{n;p}' "$PREV_RELAY")
    curr=$(sed -n '/## Next Action/{n;p}' "$RELAY")
    if [[ "$prev" = "$curr" ]]; then
      STALL_SIGNAL="STALL DETECTED: repeat next action. Change approach."
    fi
  fi

  cp "$RELAY" "$PREV_RELAY"

  # Run agent cycle with relay context
  claude -p "$(cat PROMPT.md)" \
    --context "$(cat "$RELAY")" \
    --context "$STALL_SIGNAL"

  # Atomic relay write performed by agent at cycle end
  CYCLE=$((CYCLE + 1))
done
```

The agent writes the relay at cycle end using the temp-file-rename pattern. The runner detects stalls and injects correction signals.

## Key Takeaways

- The relay is a reasoning contract — every field directs next-cycle reasoning, not past-cycle archiving.
- Atomic writes (temp file + rename) prevent partial-write corruption across crashes.
- Stall detection — comparing consecutive Next Action fields — provides a mechanical convergence signal.
- Keep the relay under ~2,000 tokens; archive older decisions separately.
- Use the relay alongside progress files and trajectory logging, not instead of them.

## Related

- [Agent Harness: Initializer and Coding Agent](agent-harness.md) — the initializer/coding agent pattern that the relay extends with consensus structure
- [Session Initialization Ritual](session-initialization-ritual.md) — startup sequence that reads the relay before acting
- [The Ralph Wiggum Loop](../../loop-engineering/ralph-wiggum-loop.md) — fresh-context iteration pattern that the relay enables across cycles
- [Convergence Detection in Iterative Refinement](../../loop-engineering/convergence-detection.md) — convergence signals for within-session refinement loops
- [Trajectory Logging via Progress Files and Git History](../../observability/trajectory-logging-progress-files.md) — progress file pattern that complements the relay
- [Loop Strategy Spectrum](../../loop-engineering/loop-strategy-spectrum.md) — choosing between accumulated, compressed, and fresh context across loops
- [Agent Memory Patterns](agent-memory-patterns.md) — scoped memory systems that persist knowledge across sessions and complement the relay
- [Agent Handoff Protocols](../multi-agent/agent-handoff-protocols.md) — structured contracts for passing work between pipeline stages
