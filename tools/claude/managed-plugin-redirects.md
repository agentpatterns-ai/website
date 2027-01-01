---
title: "Moving Users to a Vetted Plugin Copy with Managed Plugin Redirects"
term: "Managed Plugin Redirects"
description: "Claude Code's managed pluginRedirects setting can move users to your reviewed plugin copy. See what carries over, what stays behind, and when it applies."
aliases:
  - pluginRedirects managed setting
tags:
  - claude
  - plugins
  - supply-chain
applies_to: "claude-code@2.x"
last_reviewed: 2026-12-19
status: current
---

# Moving Users to a Vetted Plugin Copy with Managed Plugin Redirects

> Managed plugin redirects can move Claude Code users to your vetted copy, but secrets and the plugin's data folder stay under the old ID.

Canonical web edition: https://agentpatterns.ai/tools/claude/managed-plugin-redirects/ · CC BY 4.0

`pluginRedirects` is a managed setting that maps an old plugin ID, written `plugin@marketplace`, to a new one. Claude Code [added it in 2.1.352](https://code.claude.com/docs/en/changelog#2-1-352) on December 17, 2026. The changelog says "organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options". Marketplace restrictions are a separate control. The `strictKnownMarketplaces` and `blockedMarketplaces` lists cover marketplace sources, and an installed plugin from a disallowed source [stops loading](https://code.claude.com/docs/en/plugins/org#restrict-what-users-can-install).

The detail on this page comes from the `pluginRedirects` comment in `sdk.d.ts`, the type file inside the [Claude Agent SDK 0.3.353 package](https://registry.npmjs.org/@anthropic-ai/claude-agent-sdk/-/claude-agent-sdk-0.3.353.tgz). The [settings reference](https://code.claude.com/docs/en/settings-reference) and the [organization plugin guide](https://code.claude.com/docs/en/plugins/org) did not mention the setting on December 19, 2026.

## Check these conditions first

- Set the key in server-managed settings, MDM or OS policy, or `managed-settings.json`. Claude Code ignores it in user, project and local settings, and in the document a launching application passes with `--managed-settings`.
- Require 2.1.353 or later. That release [fixed a data loss](https://code.claude.com/docs/en/changelog#2-1-353): settings, secrets and data could be deleted before the redirect moved the plugin. It happened when the old marketplace stopped listing the plugin and `forceRemoveDeletedPlugins` was on. From 2.1.163, [`requiredMinimumVersion`](https://code.claude.com/docs/en/settings-reference#requiredminimumversion) makes a version older than the one you set exit at startup.
- Register the new marketplace from the source that managed `extraKnownMarketplaces` declares under its name. An official Anthropic marketplace needs no such declaration. Any `strictKnownMarketplaces` or `blockedMarketplaces` list must allow the marketplace, and it must list the plugin. Until then Claude Code leaves the entry as it is.
- Point each entry at the final ID. Claude Code ignores an entry whose target is itself redirected.

## What carries over

| Item | What happens |
|---|---|
| Enabled or disabled choice | Applies to the new ID |
| `enabledPlugins` entry and plugin options in the user's own settings files | Move to the new ID once the copy is on the machine |
| Repository settings files | Stay unchanged |
| Secrets and the plugin's data folder | Stay under the old ID |
| Data the plugin's hooks saved with `$.store` | Copied on the first load of the new ID, unless it already has saved data |
| Managed `pluginConfigs` | Not rewritten |

An old-ID entry in managed `pluginConfigs` applies to the new ID only while a settings file still names the old one. Set those options under the new ID too.

Claude Code keeps [sensitive options](https://code.claude.com/docs/en/settings-reference#pluginconfigs) in the macOS Keychain or `~/.claude/.credentials.json`, apart from `pluginConfigs`. Secrets stay under the old ID, so this page infers that users enter them again for the copy. Neither the type file nor the settings reference says whether Claude Code prompts for them.

## Migrate in this order

1. Review the plugin, then publish the copy in your marketplace under the same plugin name. The type file shows one plugin name on both sides and does not say whether a different name works.
2. Declare the marketplace in managed `extraKnownMarketplaces` with [`"autoUpdate": true`](https://code.claude.com/docs/en/plugins/org#turn-auto-update-on-or-off-per-marketplace). Background auto-update is [off by default for a marketplace you host](https://code.claude.com/docs/en/plugins/host-marketplace#turn-on-auto-update).
3. Add the redirect, along with entries for the plugin's dependencies and dependents. The new marketplace must list each dependency under the name the plugin declares. A plugin left depending on an old ID does not load.
4. If managed `enabledPlugins` sets the old ID, set the new ID there too. Without it, a plugin you enable this way does not stay on after you remove the redirect. Where both IDs are set, the higher scope decides, so a user's `false` on the new ID does not undo your `true` on the old one. A managed `false` on the old ID stays as a block.
5. For an ID in managed `prependPlugins` or `appendPlugins`, replace the old ID yourself in those keys and in `enabledPlugins`. Claude Code does not redirect it.
6. Edit repository settings files that name the old ID.

## When the move happens

When the user's own or managed settings enabled the old ID, Claude Code fetches the copy and moves the user at the next session start or `/reload-plugins`. A running session whose old copy no longer loads moves at its next plugin reload. Until then the old ID keeps loading, provided its marketplace is still allowed and lists it.

Some cases differ. Two of them:

- A full plugin load that cannot fetch the copy loads neither ID that time.
- When only repository settings turn the old ID on, it stays until the user installs the new one. The exception is a new marketplace that is a folder on that machine and holds the plugin.

Do step 4 before you rely on hooks in sessions that run only managed plugins' hooks, such as under `allowManagedHooksOnly`, `--safe-mode` or `--bare`. Until the new ID is in managed `enabledPlugins`, a plugin that managed settings enable keeps its old ID there. That holds while the old copy is on the machine and managed settings declare and allow its marketplace, which still lists it. Otherwise the plugin moves and its hooks do not run.

## Retire the old source last

Removing the old source from your allowlist, or blocking it, stops the old copy from loading. Ship that change after users can fetch the new copy and step 4 is done. Blocking also moves plugins held on the old ID. The lists [match a whole marketplace source](https://code.claude.com/docs/en/plugins/org#restrict-what-users-can-install), so any plugin still installed from that source stops too.

## Why it works

Claude Code keys `enabledPlugins` and [`pluginConfigs`](https://code.claude.com/docs/en/settings-reference#pluginconfigs) by `plugin@marketplace`, so your copy is a different plugin to the client. The redirect links the two IDs for enabled state and non-secret options. The type file gives no reason why secrets and the data folder stay behind.

## When this backfires

- You only need to freeze a reviewed version. For a `github` or `git` marketplace, [set `ref` to the commit's full SHA](https://code.claude.com/docs/en/plugins/marketplace-reference#marketplace-sources) (2.1.324 or later; refused for a reserved name such as `claude-plugins-official`). Then confirm that each plugin entry with its own remote source is pinned too, such as with `sha`. Plugin IDs stay the same, and you maintain no second copy.
- The plugin depends on stored secrets or files in its data folder. Neither moves.
- Nobody owns upstream syncs. Users get only what you publish. If the copy sets `version` and you patch it without a bump, [users do not receive the patch](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version), except on an in-place load or a `command` source.
- Your marketplace is unreachable during the rollout. A full load that cannot fetch the copy leaves the user with neither one that time.
- You need a rollback path. The type file does not describe how to reverse a move.

## Example

This `managed-settings.json` moves a required plugin from `acme-tools` to your marketplace. The names come from examples in the Claude Code docs. The combined file is illustrative and untested.

```json
{
  "requiredMinimumVersion": "2.1.353",
  "extraKnownMarketplaces": {
    "your-marketplace": {
      "source": { "source": "github", "repo": "your-org/your-marketplace" },
      "autoUpdate": true
    }
  },
  "pluginRedirects": {
    "code-formatter@acme-tools": "code-formatter@your-marketplace"
  },
  "enabledPlugins": {
    "code-formatter@your-marketplace": true
  }
}
```

The `enabledPlugins` line [force-enables the copy](https://code.claude.com/docs/en/plugins/org#require-a-marketplace-and-its-plugins) for every user. Leave it out for an optional plugin that managed settings never set, so each user's own choice carries over. If you set `strictKnownMarketplaces`, add your marketplace's source to it.

## Key Takeaways

- Before you redirect a plugin, list its sensitive options and data folder contents, then warn the users who rely on them.
- Roll out the redirect and the old-source block as two separate changes.
- Before you fork, check whether a SHA pin already gives you the control you need.

## Related

- [Enterprise Skill Marketplace: Distribution and Quality](../../workflows/enterprise-skill-marketplace.md) — distributing the marketplace that holds your copy
- [Enterprise-Managed Plugin Governance for Agent CLIs](../../security/enterprise-managed-plugin-governance.md) — the allowlist, pin and force-enable controls
- [When Marketplace Listing Edits Reach Installed Claude Code Plugins](marketplace-listing-edits-installed-plugins.md) — what counts as a new version of your copy
- [Install-Once Plugin Trust](../../patterns/anti-patterns/install-once-plugin-trust.md) — why a review at install time does not cover later updates
