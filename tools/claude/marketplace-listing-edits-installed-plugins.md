---
title: "When Marketplace Listing Edits Reach Installed Claude Code Plugins"
description: "From Claude Code 2.1.340, most third-party marketplace listing edits reach installed copies only with a new version or reinstall. See what sets the version."
tags:
  - claude
  - plugins
  - supply-chain
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-12
status: current
---

# When Marketplace Listing Edits Reach Installed Claude Code Plugins

> From Claude Code 2.1.340, most listing edits from third-party marketplaces reach you only with a new plugin version or a reinstall.

Canonical web edition: https://agentpatterns.ai/tools/claude/marketplace-listing-edits-installed-plugins/ · CC BY 4.0

The rule comes from one line in the [2.1.340 changelog](https://code.claude.com/docs/en/changelog#2-1-340), dated December 8, 2026: "Changed plugins from third-party marketplaces: most edits to a plugin's marketplace listing now reach you only with a new version or a reinstall". Check these conditions before you rely on it:

- It says "most". The line names no exception and gives no reason.
- It covers third-party marketplaces.
- In an interactive session where auto-update is on, Claude Code [updates installed plugins in the background](https://code.claude.com/docs/en/plugins/loading#when-auto-update-runs).

## What a listing edit can change

The changelog does not define "listing". This page reads it as the plugin's entry in `marketplace.json`. Apart from the directory listing fields, an entry [accepts every `plugin.json` field](https://code.claude.com/docs/en/plugins/marketplace-reference), including `description`, `commands` and `hooks`.

How a field applies depends on the plugin. When it ships its own `plugin.json`, the entry's `mcpServers`, `lspServers`, `userConfig` and `channels` do not apply.

## What counts as a new version

For a marketplace you added by source, Claude Code [computes the version](https://code.claude.com/docs/en/plugins/loading#how-claude-code-computes-the-version) from the first of these:

1. `version` in the plugin's `plugin.json`
2. `version` in the marketplace entry
3. a value from the source type, such as the commit SHA for a `github`, `url` or `git-subdir` source

A `command` source differs. Its version always comes from what the command produced, and Claude Code ignores the entry's `version`.

When `plugin.json` sets `version`, a bump to the entry's `version` alone leaves the computed version unchanged. A publisher can leave `version` out of both files. For a `github`, `url` or `git-subdir` source, [users then track commits](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version). For a relative path inside a Git-hosted marketplace, the version is the commit SHA of the installed directory. An `archive` source gets a SHA-256 digest and an `npm` source gets `unknown`. The changelog does not say whether a commit that edits only the listing counts.

## Catalog edits with their own rules

The hosting guide also describes `marketplace.json` edits that [affect installed users](https://code.claude.com/docs/en/plugins/host-marketplace#rename-or-remove-a-plugin), and it ties none of them to a version bump:

- A rename in the `renames` map loads the plugin under its new name. Claude Code rewrites the old key in your user, project and local settings.
- With `forceRemoveDeletedPlugins` set, Claude Code uninstalls a removed plugin from the user, project and local scopes. This happens at a session start after your copy of the marketplace updates.
- A changed `command` or `mode` on a command source stops the once-per-session background run after your copy updates. The new command [runs only after you install or update](https://code.claude.com/docs/en/plugins/host-marketplace#change-the-command-of-a-command-source) the plugin again.

The changelog does not say whether these are among the edits that "most" leaves out.

## Why it works

Apart from a few in-place cases, Claude Code [copies a marketplace plugin](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins) into a cache directory named by version. On update, it computes the version again. It keeps the cached copy when that value [matches the install record](https://code.claude.com/docs/en/plugins/loading#versions-and-updates), so the plugin files stay as they are. The docs cited here do not describe how 2.1.340 holds back entry fields, which sit in `marketplace.json`.

## When this backfires

- You assume auto-update is off. It [defaults to on](https://code.claude.com/docs/en/plugins/loading#which-marketplaces-and-plugins-auto-update) for Anthropic's official marketplaces such as `claude-plugins-official` and for those added from claude.ai. It is off for `knowledge-work-plugins`, `first-party-plugins` and every other marketplace.
- An enabled plugin has a command source. Claude Code [re-runs the command once per session](https://code.claude.com/docs/en/plugins/loading#when-a-command-source-re-runs) whatever the auto-update setting, and installs changed output as a new version.
- The publisher sets `version` and does not bump it. A listing fix can then wait until you reinstall.
- The marketplace came from a local path. Its relative-path plugins [load in place](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins), and file edits apply at the next session with no version change.
- You treat the rule as a freeze. The rename and removal changes above can still change your install.

## Example

Record the installed copy first, then refresh the catalog. The names `formatter` and `your-marketplace` come from the Claude Code docs.

```bash
claude plugin list --json
claude plugin details formatter
claude plugin marketplace update your-marketplace
```

- `list --json` reports each install's `version`, `installPath`, `installedAt` and `lastUpdated` ([CLI reference](https://code.claude.com/docs/en/plugins/cli-reference)).
- `details` prints the [component inventory](https://code.claude.com/docs/en/plugins/cli-reference): skills, agents, hooks, MCP servers and LSP servers.
- A marketplace added from GitHub, another Git host or a URL keeps its copy by default under [`~/.claude/plugins/marketplaces/<name>/`](https://code.claude.com/docs/en/plugins/loading#find-plugins-on-disk). Read the refreshed entry there.

The order matters because a refresh can change your install. The hosting guide counts `/plugin marketplace update <name>` among the ways [users receive a publisher's changes](https://code.claude.com/docs/en/plugins/host-marketplace#turn-on-auto-update).

To stop auto-update, turn it off for the marketplace in `/plugin`. Admins can set `"autoUpdate": false` on a [managed `extraKnownMarketplaces` entry](https://code.claude.com/docs/en/plugins/org), which overrides your toggle.

## Key Takeaways

- Before you expect an edit to arrive, check whether the plugin's own `plugin.json` pins `version`.
- Do not count the version rule as a review step on a marketplace that auto-updates.
- Save the `list --json` output at install time, so a later comparison has a baseline.

## Related

- [Install-Once Plugin Trust](../../patterns/anti-patterns/install-once-plugin-trust.md) — what an update can change in a plugin's hook config
- [Seller-Written Tool Listings as a Capability Signal](../../patterns/anti-patterns/seller-written-listings-as-capability-signal.md) — how seller-written listing text can stop predicting capability
- [Enterprise-Managed Plugin Governance for Agent CLIs](../../security/enterprise-managed-plugin-governance.md) — admin controls over marketplaces and versions
- [Pre-Install Plugin Transparency](../../standards/pre-install-plugin-transparency.md) — what you can inspect before you install
