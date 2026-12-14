# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

A Claude Code plugin marketplace (Claude Code only, no other agents). The manifest is `.claude-plugin/marketplace.json`; every plugin lives under `plugins/`. It combines:

1. **Knowledge bundles** in Open Knowledge Format (OKF): what is true, good practices, and why.
2. **Skills, agents and hooks**: how to do a task with a specific tool.
3. **Principles and workflow** inspired by pstack (Lauren Tan, MIT license).

## Structure

```
knowledge/                           the marketplace's own OKF bundle (not a plugin)
plugins/
  principles/                        OKF bundle with universal principles (from pstack)
  workflow/                          workflow skills (eng-mode, architect, review, verify), agents, hooks
  knowledge/<domain>/                one plugin per OKF bundle: golang, typescript, terraform, security, testing, observability...
  knowledge/kubernetes/practices
  knowledge/kubernetes/operators
  tools/<ecosystem>/<tool>/          one plugin per tool: golang/cli, terraform/module, kubernetes/helm, kubernetes/kubebuilder...
```

`plugins/knowledge/` and `plugins/tools/` are grouping folders only. A folder is a plugin if and only if it contains `.claude-plugin/plugin.json`.

A knowledge plugin *is* an OKF bundle, packaged as a plugin only so it can be versioned, installed anywhere and declared as a dependency. It is reference documentation, not a skill, and is never wrapped in one:
- `.claude-plugin/plugin.json` — name and version of the bundle
- `bundle/` — OKF files, with a root `index.md`
- `hooks/` — a `SessionStart` hook that announces the bundle (name, version, path to `bundle/index.md` via `${CLAUDE_PLUGIN_ROOT}`) so Claude knows it exists and where to read it

`knowledge/` is an [OKF v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) bundle about the marketplace as a whole. It is not a plugin, is not in `marketplace.json` and is versioned with the repo.
- `architecture/` (`type: Architecture`): design of the marketplace.
- `decisions/` (`type: Decision`): ADRs, numbered `NNNN-slug.md`.
- `runbooks/` (`type: Playbook`): procedures to add, change and release plugins.
- `references/` (`type: Reference`): external sources useful to the marketplace, such as the official Claude Code plugin and marketplace docs.

The `okf` plugin (from the OKF repo) is enabled in `.claude/settings.json`: use `okf-generate` to write, update, migrate or validate a bundle and `okf-consume` to answer questions from one.

## Rules

**Working**
- Read the relevant `knowledge/` pages before changing how plugins are structured, named, versioned or combined. Record non-obvious decisions as an ADR in `knowledge/decisions/`.

**Boundaries**
- One OKF bundle = one plugin = its own semver version.
- `principles` and `workflow` are universal: technology-agnostic, always loaded via a `SessionStart` hook.
- Knowledge plugins never depend on other technologies (`knowledge-golang` knows nothing about Kubernetes).
- Only tools plugins combine knowledge, declared in `plugin.json` `"dependencies"` with a version range.
- OKF holds the *what* and *why*, tool-independent. Skills hold the *how* with a given tool (commands, templates, layout). Skills reference bundle concepts; they never copy them.
- A plugin cannot read files outside its own folder: no `../`, no `shared/` folder. A tools plugin reaches a bundle only by declaring it as a dependency and using the path that bundle's hook announces.

**Naming**
- Plugin name derives from its path, no abbreviations: `knowledge-golang`, `knowledge-kubernetes-operators`, `tools-kubernetes-helm`.
- Forbidden: `k8s`, `kb`, `tf`, `ts`, `core`. No name may start with `claude-`.

**Versioning**
- MAJOR: a rule changes or is removed. MINOR: new concepts. PATCH: wording and examples.
- Per-plugin tags with prefix (`knowledge-golang/v1.2.0`) and a `CHANGELOG.md` per plugin.

**Attribution**
- Anything taken from pstack is recorded in the `ATTRIBUTION.md` of the plugin that uses it.

## OKF rules (`knowledge/` and every plugin `bundle/`)

- **Only write what a source supports.** Do not invent numbers, URLs, owners or policies. If a fact has no source, omit it or ask the user. Unsettled content gets `status: draft`.
- **Frontmatter.** Every concept has a non-empty `type` (reuse the bundle's existing types), a one-sentence `description`, and `tags` as a YAML list. Quote timestamps and values that look like numbers or booleans. Omit `status` for normal content (absent means `stable`).
- **Provenance.** List origins in `sources` (each with `id`, `resource`, `title`) and cite claims with footnotes whose label equals a `sources[].id` (no numbered `[^1]`).
- **Authorship.** On every concept you create or change in meaning, set `generated: { by: "claude-code/<model>", at: "<UTC RFC 3339>" }`.
- **Never record a verification yourself.** A person verifies content: they launch `/okf:okf-generate` themselves, say they want to verify it, that they are a human, and give their own id (`human:<id>`). Never launch it for that purpose, never write a `verified` entry, and never infer an id from the machine, login or git config. Tell the user which content is unverified and how to verify it.
- **Keep what you do not own:** unknown keys, `verified` history and human-written text. A change in meaning needs a new verification; tell the user.
- **Never delete or rename a concept:** keep the file, set `status: deprecated` and `superseded_by`, and leave a short deprecated concept at the old path.
- **Links.** Standard Markdown links only. In the body use paths relative to the file; in path fields (`resource`, `sources[].resource`, `superseded_by`, ...) use a leading `/`. Link only to concepts that exist.
- **Files.** Lowercase names, no two paths differing only by case. `index.md` and `log.md` are reserved. Only the bundle-root `index.md` has frontmatter (`okf_version: "0.3"`, `title`, `description`); `log.md` never has. Index entries are `* [Title](path) - description`. Log entries use `## YYYY-MM-DD`, newest first; every change gets one.
- **Big changes:** if you plan more than 10 new files, show the tree to the user first.

## Commands

- Validate a plugin: `claude plugin validate ./plugins/<path>`
- Validate an OKF bundle (Python 3.9+ and PyYAML): `python3 <okf-generate skill dir>/scripts/validate.py <bundle-root>`, e.g. `knowledge` or `plugins/<path>/bundle`. The skill dir is inside the installed `okf` plugin (`~/.claude/plugins/cache/open-knowledge-format/okf/<version>/okf-generate`). Fix errors and warnings; `W120` is fine only for files such as a `README.md`.
- Test the marketplace locally: `/plugin marketplace add ./`

Before calling work done: validate every touched plugin and bundle, and confirm each touched plugin's version was bumped with a `CHANGELOG.md` entry.
