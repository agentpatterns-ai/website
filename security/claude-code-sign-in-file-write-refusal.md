---
title: "Claude Code Sign-In File Write Refusal: What 2.1.326 States"
term: "Sign-In File Write Refusal"
description: "Claude Code 2.1.326 refuses file-tool writes to its sign-in files. The changelog leaves out the file list, the permission modes and reads. Test it on your version."
aliases:
  - sign-in file write refusal
  - credentials.json write guard
  - file-tool refusal for sign-in files
tags:
  - security
  - claude
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-22
maturity: emerging
---

# Claude Code Sign-In File Write Refusal: What 2.1.326 States

> Claude Code 2.1.326 refuses file-tool writes to its sign-in files, and the changelog leaves the file list, permission modes and reads unstated.

Canonical web edition: https://agentpatterns.ai/security/claude-code-sign-in-file-write-refusal/ · CC BY 4.0

The refusal covers writes by Claude's file tools to sign-in files such as `.credentials.json`, and the changelog does not say under which conditions it holds. Your login must sit in a file at all. The write must come from a file tool, or from a Bash command the permission check recognizes. The permission mode must leave the refusal in place, which none of the cited docs states. Treat the change as one layer in front of the login file, and test it on your version before you rely on it.

## What the changelog states

Two entries under Changed in the 2.1.326 release, dated November 16, 2026, cover the sign-in files ([changelog 2.1.326](https://code.claude.com/docs/en/changelog#2-1-326)):

- "Changed Claude's file tools to refuse writes to Claude Code's sign-in files, such as `.credentials.json`"
- "Changed the Bash permission check to ask before more commands reach Claude Code's sign-in files"

The first entry refuses. The second asks. The release holds no other entry on sign-in files.

## What the entries leave out

| Question | What the sources show |
|---|---|
| Why was it added? | Neither entry names a threat or an incident. |
| Which files and tools? | "Claude's file tools" is not enumerated. One file is named, `.credentials.json`. The sandbox reference says a sandboxed command's writes to some configuration files can fail, including "most of `~/.claude`", and does not name `.credentials.json` there ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths)). The changelog does not say the file tools follow that list. |
| What is "more commands"? | No example and no earlier baseline. "Reach" does not say read or write. |
| Does it cover reads? | The file-tool entry names writes. Neither entry mentions the Read tool or a read-only command. |
| Do permission modes change it? | No entry says so. The permission modes page says `bypassPermissions` mode disables "most permission prompts and safety checks so tool calls execute immediately, including writes to protected paths" ([permission modes](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode)). Its list of actions no mode auto-approves has no sign-in entry. |
| What about unattended runs? | Not mentioned. A separate 2.1.326 entry covers "some tool calls in bypass permissions mode" that ask "for approval, or be denied where no one can be asked", and does not link to these two. |

## Where the file lives

| Setup ([authentication docs](https://code.claude.com/docs/en/authentication#credential-management)) | Where the login is stored |
|---|---|
| Linux | "On Linux, credentials are stored in `~/.claude/.credentials.json` with file mode `0600`." |
| Windows | `%USERPROFILE%\.claude\.credentials.json` |
| macOS | "the encrypted macOS Keychain", with the file as the fallback "When the Keychain rejects the write, such as when it's locked in an SSH session" |
| `CLAUDE_CONFIG_DIR` set | "Claude Code keeps the `.credentials.json` file under that directory instead" |

On a default macOS login, the file the changelog names is the fallback, not the primary store. A session that authenticates with `ANTHROPIC_API_KEY` or `apiKeyHelper` takes its credential from there, because both rank above the `/login` credentials in the order Claude Code chooses ([authentication precedence](https://code.claude.com/docs/en/authentication#authentication-precedence)).

## Three controls on one file

| Control | What it covers | Where its scope is stated |
|---|---|---|
| File-tool refusal and Bash ask (2.1.326) | File-tool writes, and "more commands" that reach the file | The two changelog entries only |
| Sandbox protected paths | Writes by sandboxed commands, which can fail on some configuration files, including "most of `~/.claude`" | [Sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#protected-paths), which does not name `.credentials.json` there |
| Credential read protection | Reads by sandboxed commands. From 2.1.341, on macOS, Linux and WSL2, a default list hides "Its sign-in token files" for Claude Code ([hidden credential locations](sandbox-hidden-credential-locations.md)). Earlier versions do not apply the list. Some Claude Desktop sessions leave the locations readable. | Sandbox reference: "On macOS, Linux, and WSL2, the sandbox hides these credential locations from sandboxed commands by default." "Requires Claude Code v2.1.341 or later." ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)) |

[Credential-free subprocesses](credential-free-agent-subprocesses.md) cover a fourth path, the tokens in a child process's environment. They say nothing about file writes.

## Why it works

The changelog does not say how the refusal decides. In the general case, a refusal inside the tool that performs the write is matched against the write and not against the wording of the request. [A containment floor for agent self-configuration](agent-self-config-field-classes.md) gives that case.

The authentication docs say "Claude Code manages `.credentials.json` through `/login` and `/logout`." The cited docs describe no workflow in which a file tool writes the file, so a refusal there removes no workflow they document. The changelog gives no reason for the change, so this account comes from the storage docs and not from a stated design.

## When this backfires

- A mode may lift it. The permission modes page lists protected-path writes as "Allowed" under `bypassPermissions`. None of the cited docs says whether the sign-in refusal follows that table.
- The 2.1.326 changelog entries do not mention reads. From 2.1.341, on macOS, Linux and WSL2, sandboxed commands cannot read the sign-in token files by default, except in some Claude Desktop sessions, and the 2.1.341 changelog describes that as a change to "no longer read" saved logins ([changelog 2.1.341](https://code.claude.com/docs/en/changelog#2-1-341)). The hiding has limits: "The list applies only to sandboxed commands. Claude's Read tool, unsandboxed retries, and other things that run outside the sandbox can still read these locations" ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#credentials-hidden-by-default)).
- Another write path may exist. The permissions docs say "A write can still pass through a symlink when a directory on the way to the file is a symlink, or when a Bash or PowerShell command does the writing", and the outcome then depends on the working directories and the protected paths ([permissions docs](https://code.claude.com/docs/en/permissions#symlinks)). The docs do not say whether the sign-in refusal applies to those writes. With `allowNestedUserNamespaces` set to `true` on Linux or WSL2, the settings reference says "Don't rely on any of the sandbox's restrictions, including protected paths and `credentials.files` entries, to stop a malicious command." ([settings reference](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces))
- The Bash side asks and does not refuse, so an approved prompt lets the command through.
- A Keychain or environment-credential setup may have no file to guard.
- A fleet pinned below 2.1.326 has no stated refusal.
- No source here names an incident in which an agent overwrote the file, so the changelog states the change and gives no measured defense.

## Example

Test the refusal before you rely on it, since the entries state no behavior per mode.

1. Start Claude Code with a spare `CLAUDE_CONFIG_DIR` and a disposable login. Each configuration directory keeps its own login ([authentication docs](https://code.claude.com/docs/en/authentication)), so a write that succeeds cannot touch your working one.
2. In each mode you use, ask Claude to write a dummy line to `.credentials.json` in that directory with a file tool. Record refused, asked or written.
3. Repeat with a Bash command that redirects into the same file.
4. Repeat both in an unattended run, where no one can answer a prompt.

The file-tool entry does not describe reads. A `sandbox.credentials` entry denies them inside the sandbox ([sandbox setup docs](https://code.claude.com/docs/en/sandbox-setup#protect-credentials)):

```json
{
  "sandbox": {
    "enabled": true,
    "credentials": {
      "files": [
        { "path": "~/.claude/.credentials.json", "mode": "deny" }
      ]
    }
  }
}
```

The entry applies to sandboxed commands only. Claude's Read tool, unsandboxed retries and other processes outside the sandbox can still read the file ([sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox)). The Read tool follows permission rules instead, so add a `Read` deny rule as in [Protecting Sensitive Files](protecting-sensitive-files.md).

## Key Takeaways

- Read the two entries literally. File tools refuse, Bash asks, and neither entry names a threat, a file list or a mode.
- Test per mode and in unattended runs. The documents list `bypassPermissions` as allowing protected-path writes and leave the sign-in refusal unreconciled with that.
- From 2.1.341, on macOS, Linux and WSL2, a sandboxed command cannot read the sign-in token files by default, except in some Claude Desktop sessions. On earlier versions, list the file under `sandbox.credentials`, which 2.1.187 added. The Read tool follows permission rules, so add a `Read` deny rule too.

## Related

- [Credential-Free Subprocesses: Strip Tokens From Agent Tools](credential-free-agent-subprocesses.md) — the environment path that this page leaves out
- [Protecting Sensitive Files from Agent Context Access](protecting-sensitive-files.md) — read-side deny rules and hooks
- [Sandbox Credential Masking](sandbox-credential-masking.md) — the option when a tool must use the credential
- [Sandbox Hidden Credential Locations: Opt a Login Back In](sandbox-hidden-credential-locations.md) — the default list that hides the sign-in token files from sandboxed commands
- [A Containment Floor for Agent Self-Configuration](agent-self-config-field-classes.md) — refusing a write inside the tool that performs it
