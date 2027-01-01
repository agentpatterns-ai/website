---
title: "Rewriting Workaround Hooks That Outlive the Bug They Cover"
term: "Stale Workaround Hook"
description: "A PreToolUse hook that doubles backslashes to cover a Windows Bash bug alters correct commands once Claude Code changes how Bash treats them, so record when each rewriting hook ends."
tags:
  - anti-pattern
  - claude
  - hooks
aliases:
  - retiring a workaround hook
  - stale updatedInput hook
  - backslash-doubling hook
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-13
maturity: emerging
status: current
---

# Rewriting Workaround Hooks That Outlive the Bug They Cover

> A hook that rewrites tool input to cover a harness bug starts changing correct commands when the harness changes the path it covered.

Canonical web edition: https://agentpatterns.ai/patterns/anti-patterns/stale-input-rewriting-workaround-hooks/ · CC BY 4.0

This applies to a `PreToolUse` hook that returns `updatedInput` to compensate for a fault in the harness. The documented case is Claude Code on Windows with Git Bash, where the tracker reports that "`n` backslashes arrive as `ceil(n/2)`" ([anthropics/claude-code#85856](https://github.com/anthropics/claude-code/issues/85856)). One commenter posted a hook that doubles each backslash run that is followed by a character other than a double quote, in commands that contain a space, a tab, or a double quote, and warned: "It has to be removed once this is fixed, or backslashes will double." ([comment, 2026-11-29](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7262970945)). The risk applies to installs past the change and to hooks that rewrite.

## What the changelog says

The changelog lists two Windows entries about backslashes:

- 2.1.340, December 8, 2026: "Windows: Changed how Bash commands treat backslashes, to match Git Bash; check skills and instructions for commands with two backslashes in a row" ([changelog](https://code.claude.com/docs/en/changelog#2-1-340)).
- 2.1.341, December 9, 2026: "Windows: Changed Bash to refuse most commands whose backslashes a `PreToolUse` hook doubled. Remove such a hook: since 2.1.340 it isn't needed, and it can make `rm` delete the wrong files" ([changelog](https://code.claude.com/docs/en/changelog#2-1-341)).

Neither entry names a bug or an issue number. The tracker issue was still open on 2026-12-13. Its one fix report is a user's measurement on 2.1.345 and 2.1.346, with the caveat "We did not test 2.1.340 itself." ([comment, 2026-12-12](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7644710557)). Read the evidence as a vendor statement plus one measurement, not as a confirmed bug fix.

## Why it works

The hook runs before the loss. A commenter wrote that "PreToolUse hooks receive it intact, so the halving happens after the hooks" ([comment, 2026-11-29](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7262970945)). Doubling the runs in the hook therefore delivered the right text to bash while the transport halved them.

When the halving stops, the doubling is the only change left, and bash receives a different string than the model wrote. The hook sees the command before the transport, so nothing in its input tells it the transport changed. The vendor names a destructive result: the hook "can make `rm` delete the wrong files" ([changelog 2.1.341](https://code.claude.com/docs/en/changelog#2-1-341)).

A hook that only refuses commands with two backslashes in a row rewrites nothing. After the change it can only deny commands that now run correctly, and the user who measured the fix called it "no longer needed on a fixed version" ([comment, 2026-12-12](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7644710557)).

## Retire the hook against a recorded condition

1. For each hook that rewrites input, record the fault it covers, the tracker issue, and the condition that ends the need. Here that is halved backslashes on Windows with Git Bash, issue #85856, and a probe that passes on every install.
2. Test each install, not the version number. The probe from the fix report is `printf '%s\n' '[\]' '[\\]' '[\\\]' '[\\\\]' '[\\\\\]' | od -An -c`. Switch the doubling hook off first, because it rewrites the probe like any other command.
3. Check every copy. The same user found that their "editor extension had updated itself to 2.1.345 while `claude` in the terminal was still 2.1.331" ([comment, 2026-12-12](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7644710557)).
4. Delete the hook when every install passes, and keep the probe for the next update. The same user wrote: "We are switching ours off and keeping the test above to run after each update."

Instruction files use the same habit. [Catastrophic Remembering](catastrophic-remembering-instruction-files.md) shows rule comments such as "Retire once the dependency hook matches bare `pip`."

## Example

The hook as posted, on Claude Code 2.1.332 ([comment, 2026-11-29](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7262970945)).

**Before** — a rewriting hook with no end condition:

```js
const keep = (c) => (/[ \t"]/.test(c) ? c.replace(/\\+(?=[^"\\])/g, (m) => m + m) : c);
```

**After** — the probe from step 2, run with the hook off. The user counted the backslashes that arrived for runs of 1 to 5, on the same Git for Windows ([comment, 2026-12-12](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7644710557)):

```text
2.1.331: 1, 1, 2, 2, 3
2.1.346: 1, 2, 3, 4, 5
```

The 2.1.331 install still halves runs, so the hook stays there. The 2.1.346 install passes, so the hook goes.

## When this backfires

- Mixed fleets. An install still on 2.1.331 halves backslashes, as measured above, so retiring the hook on the first changelog sighting breaks it.
- Hooks that only refuse. The user who measured the fix called such a hook "no longer needed on a fixed version" ([comment, 2026-12-12](https://github.com/anthropics/claude-code/issues/85856#issuecomment-7644710557)).
- Machines that are not Windows with Git Bash. The reports name Windows, and issue #98733 says "Not checked on macOS or Linux." ([#98733](https://github.com/anthropics/claude-code/issues/98733)). A team without Windows users has no such hook to retire.
- A gate instead of a removal. A hook that does nothing on 2.1.340 or later covers both old and new installs and needs no removal day. It keeps a second path alive, and the thread reports no measurement on 2.1.340 to 2.1.344.
- The scope of the 2.1.341 refusal. The entry says "most commands" and does not say which pass, so a rewriting hook left in place may be refused or may alter a command.

## Key Takeaways

- Every hook that rewrites input needs a recorded end condition, because the hook cannot see the fix that makes it harmful.
- The changelog states the change and one user measured it; verify each install with a probe before you delete the hook.
- Check the editor extension and the terminal CLI separately, since they can run different versions.
- A refusing hook is "no longer needed on a fixed version", per the user who measured the fix. Rewriting hooks are the ones to track.

## Related

- [Attributing a Changed Tool Call to the Model (Intent-Execution Correspondence)](changed-tool-call-attribution.md) — the fault this hook covered, and the paper that measured it
- [Auto Mode Review of Hook-Rewritten Tool Input](../../security/auto-mode-review-of-hook-rewritten-input.md) — the other way a `PreToolUse` rewrite changes what runs
- [Catastrophic Remembering: Instruction Files That Only Grow](catastrophic-remembering-instruction-files.md) — retire-condition comments on instruction rules
- [Stale Bug-Reference TODOs as Coding Agent Distractors](stale-bug-reference-todos.md) — the same decay in code comments that cite a closed bug
- [Hook Catalog for Claude Code Enforcement](../../tool-engineering/hook-catalog.md) — the enforcement hooks a team accumulates, each one worth an end condition
