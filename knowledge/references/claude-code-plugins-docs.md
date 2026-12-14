---
type: Reference
title: Claude Code plugins and marketplaces documentation
description: Official Claude Code documentation pages on how to create, install, distribute and manage plugins and plugin marketplaces.
tags:
  - claude-code
  - plugins
  - marketplace
  - documentation
sources:
  - id: plugins-overview
    resource: https://code.claude.com/docs/en/plugins
    title: Plugins overview
  - id: create-plugin
    resource: https://code.claude.com/docs/en/plugins/create
    title: Create a Claude Code plugin
  - id: plugins-reference
    resource: https://code.claude.com/docs/en/plugins-reference
    title: Plugin manifest reference
  - id: dependencies
    resource: https://code.claude.com/docs/en/plugins/dependencies
    title: Plugin dependencies
  - id: create-marketplace
    resource: https://code.claude.com/docs/en/plugins/create-marketplace
    title: Create a marketplace
  - id: marketplace-reference
    resource: https://code.claude.com/docs/en/plugins/marketplace-reference
    title: Marketplace reference
  - id: host-marketplace
    resource: https://code.claude.com/docs/en/plugins/host-marketplace
    title: Host and maintain a marketplace
  - id: publish
    resource: https://code.claude.com/docs/en/plugins/publish
    title: Publish and distribute a plugin
  - id: discover-plugins
    resource: https://code.claude.com/docs/en/discover-plugins
    title: Install and manage plugins
  - id: cli-reference
    resource: https://code.claude.com/docs/en/plugins/cli-reference
    title: Plugin commands reference
  - id: security
    resource: https://code.claude.com/docs/en/plugins/security
    title: Plugin security and trust
generated:
  by: "claude-code/claude-opus-5-5"
  at: "2026-12-14T07:47:14Z"
verified:
  - by: "human:antonio-marquez"
    at: "2026-12-14T07:51:32Z"
---

# Claude Code plugins and marketplaces documentation

The official Claude Code documentation is the source of truth for how plugins and marketplaces work. Read the relevant page before changing a `plugin.json`, the `marketplace.json` or how plugins are released.

## Plugins

* **Plugins overview.** What a plugin is (skills, agents, hooks, MCP servers and other components installed as one unit), when to prefer it over a standalone component, marketplaces and install scopes.[^plugins-overview]
* **Create a Claude Code plugin.** Build a first plugin with a `plugin.json` manifest and one skill, run it with `--plugin-dir`, use the `claude plugin init` scaffold, test, debug, and convert an existing `.claude/` setup.[^create-plugin]
* **Plugin manifest reference.** Every `plugin.json` field, component path forms and path rules, `userConfig`, environment variables such as `${CLAUDE_PLUGIN_ROOT}`, and the standard directory layout.[^plugins-reference]
* **Plugin dependencies.** Declaring dependencies in `plugin.json` with optional semver ranges, cross-marketplace allowlists, resolution against `<plugin>--v<version>` git tags, and conflicting constraints.[^dependencies]

## Marketplaces

* **Create a marketplace.** Build a directory with `.claude-plugin/marketplace.json`, add plugin entries, choose a plugin source, validate, test locally and host it.[^create-marketplace] The same content is also served at `https://code.claude.com/docs/en/plugin-marketplaces`.
* **Marketplace reference.** Top-level fields of `marketplace.json`, plugin entries, plugin and marketplace source types, reserved marketplace names, and strict-mode rules for combining entries with `plugin.json`.[^marketplace-reference]
* **Host and maintain a marketplace.** Hosting on git hosts, a URL or a shared directory, private access, keeping users updated, releasing versions, release channels, renames and removals.[^host-marketplace]
* **Publish and distribute a plugin.** The three ways to distribute (direct sharing, your own marketplace, Anthropic's directory) and a pre-release checklist on naming, versioning, validation and metadata.[^publish]

## Using and operating

* **Install and manage plugins.** Installing from a marketplace, user, project and local scopes, adding marketplaces (GitHub, git URL, local path, hosted JSON), CLI management and auto-update.[^discover-plugins]
* **Plugin commands reference.** The `claude plugin` subcommands, the `/plugin` and `/reload-plugins` session commands, and per-session loading flags, with flags, output and exit codes.[^cli-reference]
* **Plugin security and trust.** What an installed plugin can do on a machine (hooks, monitors, MCP and LSP servers, `bin/`), how to review one before installing and how to remove it.[^security]

[^plugins-overview]: [Plugins overview](https://code.claude.com/docs/en/plugins)
[^create-plugin]: [Create a Claude Code plugin](https://code.claude.com/docs/en/plugins/create)
[^plugins-reference]: [Plugin manifest reference](https://code.claude.com/docs/en/plugins-reference)
[^dependencies]: [Plugin dependencies](https://code.claude.com/docs/en/plugins/dependencies)
[^create-marketplace]: [Create a marketplace](https://code.claude.com/docs/en/plugins/create-marketplace)
[^marketplace-reference]: [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)
[^host-marketplace]: [Host and maintain a marketplace](https://code.claude.com/docs/en/plugins/host-marketplace)
[^publish]: [Publish and distribute a plugin](https://code.claude.com/docs/en/plugins/publish)
[^discover-plugins]: [Install and manage plugins](https://code.claude.com/docs/en/discover-plugins)
[^cli-reference]: [Plugin commands reference](https://code.claude.com/docs/en/plugins/cli-reference)
[^security]: [Plugin security and trust](https://code.claude.com/docs/en/plugins/security)
