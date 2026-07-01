# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`clawd-sklz` is a **verbatim, installable mirror** of the skills and plugins that Claude Desktop (macOS app) materializes for its "cowork" / local-agent mode. It was extracted from the on-disk session store on **2026-06-20**. It is a data/reference dump, **not an application** — there is no build, lint, test, or run step, and nothing here executes as part of this repo. The bundled `scripts/` (Python OOXML tooling, shell helpers) belong to individual skills and run only inside their own skill's runtime, not from this repo's root.

The primary work here is curating and documenting the mirror faithfully, not changing behavior. Treat the mirrored content under `plugins/` and `anthropic-skills/` as a **snapshot to preserve byte-for-byte** unless explicitly asked to re-capture or edit it.

**Licensing constraint (this is a public repo).** Most content is Apache 2.0 and is redistributed under those terms. Four built-in skills — `docx`, `pdf`, `pptx`, `xlsx` — ship under `© 2025 Anthropic, PBC. All rights reserved.` and are **intentionally excluded** from this mirror (they are `.gitignore`d). Do **not** re-add them or commit their content, even if a re-capture pulls them back onto disk. `anthropic-skills/manifest.json` is kept verbatim and still lists all 14 built-ins, so it will not match the 10 skill directories present — that mismatch is expected and documented.

## Layout

- `plugins/<category>/` — the 9 first-party cowork "category" plugins (productivity, design, data, engineering, finance, product-management, operations, small-business, cowork-plugin-management), mirrored from the session store's `rpm/` tree.
- `anthropic-skills/` — the built-in plugin (canvas-design, skill-creator, web-artifacts-builder, theme-factory, …), mirrored from the `skills-plugin/` tree. Differs from category plugins: enable-state lives in `manifest.json` (not `.mcp.json`/`CONNECTORS.md`), and skills carry `license` frontmatter + bundled assets (fonts, tarballs, themes).
- `docs/` — the authoritative notes about the dump: `LOCATIONS.md` (source paths + UUID meanings), `STRUCTURE.md` (plugin anatomy + every frontmatter field), `INVENTORY.md` (all 99 mirrored skills' frontmatter verbatim).
- Each plugin dir has a `_source.txt` recording its original `plugin_<id>` and absolute source path.

A plugin/skill is: `plugins/<cat>/.claude-plugin/plugin.json` + optional `.mcp.json`/`README.md`/`CONNECTORS.md`/`commands/` + `skills/<name>/SKILL.md` (YAML frontmatter + markdown body) with optional `scripts/`/`references/`/`examples/`/`assets/`.

## Conventions that span multiple files

- **Tool-agnostic placeholders.** Skill bodies never name a concrete MCP server. They reference tool *categories* via a `~~category` token (`~~source control`, `~~chat`, `~~project tracker`, `~~knowledge base`). `.mcp.json` pre-wires concrete servers for those categories and `CONNECTORS.md` documents the mapping. When editing a skill body, keep this placeholder convention — don't hard-code a specific connector.
- **`user-invocable: false`** marks background/internal skills (8 of them, listed in `docs/STRUCTURE.md`). This field appears only when `false`.
- **Unstable plugin IDs.** `plugin_<id>` directory names are KSUID/ULID-style and change per install. Always resolve a plugin to its category by reading its `plugin.json` `name`, never by hard-coding the ID. The `_source.txt` files record the IDs as captured.
- **Two trees, reversed UUID order.** In the source store, category plugins live under `<accountId>/<sessionId>/rpm/` while built-ins live under `skills-plugin/<sessionId>/<accountId>/` — the two UUIDs appear in opposite order. See `docs/LOCATIONS.md`.

## Re-capturing / verifying against the live source

The mirror is a snapshot; the live source is re-materialized per cowork session, so its path UUIDs change. To re-find and re-resolve on any machine:

```sh
# every skill, wherever the session UUIDs landed
find ~/Library/Application\ Support/Claude/local-agent-mode-sessions -name SKILL.md

# resolve plugin_<id> -> category + version
RPM=$(find ~/Library/Application\ Support/Claude/local-agent-mode-sessions -type d -name rpm | head -1)
for p in "$RPM"/plugin_*; do
  python3 -c "import json;m=json.load(open('$p/.claude-plugin/plugin.json'));print('$(basename "$p")', m['name'], m['version'])"
done
```

When editing docs, keep them consistent with the mirror: the counts (10 plugins, 99 mirrored skills of 103 shipped), the per-skill frontmatter in `INVENTORY.md`, and the structural claims in `STRUCTURE.md` all describe the actual on-disk contents and should be re-derived from the files rather than assumed.
