# Plugin & skill structure reference

How each Claude Desktop cowork plugin is laid out on disk, and every frontmatter field observed across the 99 skills mirrored here (the 4 proprietary office skills are omitted — see below). This dump is a **full verbatim mirror** — the descriptions below match exactly what's under `plugins/` and `anthropic-skills/`.

## Plugin anatomy (category plugins)

```
plugin_<id>/                 (mirrored here as plugins/<category>/)
├── .claude-plugin/
│   └── plugin.json          # manifest: name, version, description, author
├── .mcp.json                # MCP servers this plugin pre-wires (absent on cowork-plugin-management)
├── README.md                # human-facing overview + install line
├── CONNECTORS.md            # connector / placeholder reference (see below)
├── LICENSE
├── commands/                # OPTIONAL slash commands (e.g. product-management/commands/brainstorm.md)
└── skills/
    └── <skill-name>/
        ├── SKILL.md          # YAML frontmatter + markdown body
        ├── scripts/          # OPTIONAL bundled helper scripts
        ├── references/       # OPTIONAL reference docs the SKILL.md links to
        └── examples/         # OPTIONAL example files
```

Not every plugin/skill has every part. Observed extras in this dump:
- `productivity/skills/dashboard.html` — a local board/dashboard asset (non‑skill file under `skills/`).
- `data/skills/data-context-extractor/{scripts,references}/` — `package_data_skill.py` + 4 reference docs.
- `cowork-plugin-management/skills/cowork-plugin-customizer/{examples,references}/` and `create-cowork-plugin/references/`.
- `product-management/commands/brainstorm.md` — a plugin‑level slash command (separate from `skills/`).
- `small-business/skills/<name>/reference/examples/` — note the **singular `reference/`** here (not `references/` as elsewhere); ~14 skills bundle a `reference/examples/` tree. Many `small-business` skills also carry an `allowed-tools` frontmatter field and a few carry a per‑skill `version`. This plugin ships **no `LICENSE`/`CONNECTORS.md`** — only `.claude-plugin/`, `.mcp.json`, `README.md`, `skills/`.
- `operations/` — has `.mcp.json` + `CONNECTORS.md` + `README.md` but **no `LICENSE`**.
- `anthropic-skills/skills/{internal-comms/examples,theme-factory/themes}/` — bundled assets for the newer built‑ins (`theme-factory` ships 10 preset themes under `themes/`).

`plugin.json` is minimal — example (engineering):

```json
{
  "name": "engineering",
  "version": "1.2.0",
  "description": "Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone.",
  "author": { "name": "Anthropic" }
}
```

## SKILL.md frontmatter fields (observed)

Counts across the 99 mirrored skills (the omitted `docx`/`pdf`/`pptx`/`xlsx` each carried `license`, so full-set counts differ):

| Field | # skills | Meaning |
|---|---|---|
| `name` | 99 | the skill / slash‑command id (matches its directory name) |
| `description` | 99 | what it does + **trigger phrases** the model matches on to auto‑invoke |
| `argument-hint` | 37 | placeholder shown for invocable skills, e.g. `"<PR URL, diff, or file path>"` |
| `allowed-tools` | 15 | tool allow‑list on many `small-business` slash‑command skills, e.g. `Read, WebFetch, Bash` |
| `license` | 5 | only on `anthropic-skills` built‑ins; value `Complete terms in LICENSE.txt` (the 4 `Proprietary…` office skills were omitted) |
| `user-invocable` | 8 | present only as `false` — marks internal/background skills (see below) |
| `compatibility` | 4 | environment/compat hint on a handful of skills |
| `version` | 3 | per‑skill semver on a few `small-business` skills (e.g. `customer-pulse` 0.2.0) |

Example (engineering / code-review) frontmatter:

```yaml
---
name: code-review
description: Review code changes for security, performance, and correctness. Trigger with a PR URL or diff, "review this before I merge", "is this code safe?", or when checking a change for N+1 queries, injection risks, missing edge cases, or error handling gaps.
argument-hint: "<PR URL, diff, or file path>"
---
```

The body that follows (now included in full) is the actual instruction set — e.g. it opens with a pointer to `CONNECTORS.md` for placeholder/tool resolution, then the step‑by‑step workflow.

### `user-invocable: false` skills (background/internal)

- `productivity/memory-management`, `productivity/task-management`
- `data/data-visualization`, `data/sql-queries`, `data/statistical-analysis`
- `finance/audit-support`, `finance/close-management`, `finance/journal-entry-prep`

The rest are user‑invocable (most carry an `argument-hint`).

## Connectors convention (`CONNECTORS.md` + `.mcp.json`)

Plugins are **tool‑agnostic**. Skill bodies reference tools by **category placeholder** using a `~~category` token (e.g. `~~source control`, `~~chat`, `~~project tracker`, `~~knowledge base`). `.mcp.json` pre‑configures concrete MCP servers for those categories, but any MCP server in the category works; `CONNECTORS.md` documents the mapping.

Example — productivity `.mcp.json` wires: `slack, notion, asana, linear, atlassian, monday, clickup, google calendar, gmail` (the last two ship with empty `url`, filled when the user connects them).

## Built-in plugin (`anthropic-skills`) differences

```
anthropic-skills/                 (skills-plugin tree)
├── .claude-plugin/plugin.json     # name: anthropic-skills, v1.0.0
├── manifest.json                  # [{skillId, name, description, creatorType, updatedAt, enabled}]
└── skills/<skill>/
    ├── SKILL.md
    ├── LICENSE.txt                # most built-ins ship a license
    └── scripts/ references/ assets/ agents/ canvas-fonts/   # varies by skill
```

> **Omitted from this mirror (proprietary — `© 2025 Anthropic, PBC. All rights reserved.`):** `docx`, `pdf`, `pptx`, `xlsx`. `manifest.json` still lists them (it is kept verbatim), but their skill directories — and the `office/` OOXML toolchain (`pack.py`/`unpack.py`/`validate.py` + the full ISO‑IEC‑29500‑4 / ECMA / Microsoft XSD schema set) and the `pdf` form scripts — are **not** included. Everything else here is Apache 2.0.

Differences from category plugins:
- **No `.mcp.json` / `CONNECTORS.md`** at the plugin root — registry + enable/disable state live in `manifest.json` (all skills `enabled: true`, `creatorType: anthropic` at capture).
- Several skills carry a `license` frontmatter field and bundle substantial assets:
  - `canvas-design/canvas-fonts/` — ~40 OFL fonts.
  - `skill-creator` — `agents/{analyzer,comparator,grader}.md`, `eval-viewer/`, `scripts/{run_eval,aggregate_benchmark,improve_description,package_skill,…}.py`, `references/schemas.md`.
  - `web-artifacts-builder` — `scripts/{init-artifact.sh,bundle-artifact.sh}`, `shadcn-components.tar.gz`.
  - `theme-factory` — `themes/` (10 preset color/font themes).
