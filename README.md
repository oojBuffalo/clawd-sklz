# clawd-sklz — Claude Desktop skill/plugin dump

A **faithful, installable mirror** of the skills and plugins that Claude Desktop (the macOS app) ships for its "cowork" / local‑agent mode, extracted from the on‑disk session store on **2026‑06‑20**, with an incremental re‑capture on **2026‑07‑01** (added the `operations` and `small-business` category plugins plus the `doc-coauthoring`, `internal-comms`, and `theme-factory` built‑ins). Each plugin's `_source.txt` records its own capture date.

This contains each skill's full `SKILL.md` (frontmatter **and** body), the bundled scripts / references / assets (fonts, eval harnesses, …), and every plugin‑level file (`.claude-plugin/plugin.json`, `.mcp.json`, `README.md`, `CONNECTORS.md`, `LICENSE`, `commands/`, `manifest.json`). Each plugin directory mirrors its source 1:1, so it could be dropped in as a Claude Code/Cowork plugin as‑is.

> **Licensing / omissions.** Most content here is **Apache 2.0** (see the per‑skill `LICENSE.txt`/`LICENSE` files) and is redistributed under those terms. Four built‑in skills — **`docx`, `pdf`, `pptx`, `xlsx`** — ship under `© 2025 Anthropic, PBC. All rights reserved.` and grant **no redistribution right**, so they are **intentionally excluded from this public mirror** (and `.gitignore`d). Claude Desktop ships **103 skills across 10 plugins**; this repo mirrors the **99** that are redistributable. Re‑capture the 4 omitted skills locally from your own install if you need them (see below). Nothing here is affiliated with or endorsed by Anthropic.

- **Where it comes from on disk:** [docs/LOCATIONS.md](docs/LOCATIONS.md)
- **Plugin anatomy + every frontmatter field:** [docs/STRUCTURE.md](docs/STRUCTURE.md)
- **All 99 mirrored skills' frontmatter in one place:** [docs/INVENTORY.md](docs/INVENTORY.md)

## TL;DR — where Claude Desktop keeps skills

Not in `/Applications/Claude.app` (zero `SKILL.md` there). They're materialized per cowork session under:

```
~/Library/Application Support/Claude/local-agent-mode-sessions/
```

in two trees:

| Tree | What it holds |
|---|---|
| `…/<accountId>/<sessionId>/rpm/plugin_<id>/` | The 9 first‑party **category plugins** |
| `…/skills-plugin/<sessionId>/<accountId>/skills/` | The **`anthropic-skills`** built‑in plugin (pdf, docx, xlsx, pptx, canvas‑design, learn, …) |

On this machine `accountId = 6ac84910-b0da-46a0-9fc1-71052c659a1f`, `sessionId = 01e9cf4f-2493-4669-a30f-3fb9cb41cf87`. Full paths + UUID meanings: [docs/LOCATIONS.md](docs/LOCATIONS.md).

## Layout of this dump  (~340 files, ~7.6 MB)

```
clawd-sklz/
├── README.md
├── docs/
│   ├── LOCATIONS.md        ← source paths, UUID meanings, how to re-find
│   ├── STRUCTURE.md        ← plugin anatomy + frontmatter field reference
│   └── INVENTORY.md        ← all 99 mirrored skills' frontmatter, verbatim
├── plugins/                ← the 9 cowork category plugins (full verbatim mirror)
│   └── <category>/
│       ├── .claude-plugin/plugin.json
│       ├── .mcp.json                  ← MCP servers this plugin pre-wires (most plugins)
│       ├── README.md  CONNECTORS.md  LICENSE
│       ├── commands/*.md              ← slash commands (some plugins, e.g. product-management)
│       ├── _source.txt                ← original plugin_id + absolute source path
│       └── skills/<name>/
│           ├── SKILL.md               ← FULL: frontmatter + body
│           ├── scripts/  references/  examples/   ← bundled (where present)
│           └── …                       (productivity also ships skills/dashboard.html)
└── anthropic-skills/       ← the built-in plugin (full verbatim mirror)
    ├── .claude-plugin/plugin.json
    ├── manifest.json                  ← per-skill enabled flag + updatedAt
    ├── _source.txt
    └── skills/<name>/
        ├── SKILL.md
        ├── LICENSE.txt
        └── scripts/ references/ assets/ agents/ canvas-fonts/  ← bundled (varies by skill)
```

### What the bundled assets are (highlights)
- **`anthropic-skills/canvas-design/canvas-fonts/`** — ~40 OFL fonts (`.ttf` + license `.txt`).
- **`skill-creator/`** — `agents/` (analyzer, comparator, grader), `eval-viewer/`, `scripts/` (run_eval, benchmark, improve_description, package_skill), `references/schemas.md`.
- **`web-artifacts-builder/scripts/`** — `init-artifact.sh`, `bundle-artifact.sh`, `shadcn-components.tar.gz`.
- **`theme-factory/themes/`** — 10 preset artifact themes (colors/fonts).
- **Category plugins** — e.g. `data/.../data-context-extractor/{scripts,references}`, `small-business/.../<skill>/reference/examples`, `cowork-plugin-management/.../{examples,references}`, `product-management/commands/brainstorm.md`.
- **Omitted (proprietary):** the `docx` / `pptx` / `xlsx` OOXML toolchains + XSD schema set and the `pdf` form scripts are **not** in this mirror — see the licensing note above.

## The 10 plugins and their skills

Claude Desktop ships 103 skills; the 4 proprietary office skills (`docx`, `pdf`, `pptx`, `xlsx`) are omitted here, so this mirror lists **99**.

### Category plugins (cowork, `rpm/` tree)

| Plugin | Ver | Skills |
|---|---|---|
| **productivity** | 1.3.0 | memory-management, start, task-management, update *(+`dashboard.html`)* |
| **design** | 1.2.0 | accessibility-review, design-critique, design-handoff, design-system, research-synthesis, user-research, ux-copy |
| **data** | 1.1.0 | analyze, build-dashboard, create-viz, data-context-extractor, data-visualization, explore-data, sql-queries, statistical-analysis, validate-data, write-query |
| **engineering** | 1.2.0 | architecture, code-review, debug, deploy-checklist, documentation, incident-response, standup, system-design, tech-debt, testing-strategy |
| **finance** | 1.3.0 | audit-support, close-management, financial-statements, journal-entry, journal-entry-prep, reconciliation, sox-testing, variance-analysis |
| **product-management** | 1.2.0 | competitive-brief, metrics-review, product-brainstorming, roadmap-update, sprint-planning, stakeholder-update, synthesize-research, write-spec |
| **operations** | 1.3.0 | capacity-plan, change-request, compliance-tracking, process-doc, process-optimization, risk-assessment, runbook, status-report, vendor-review |
| **small-business** | 0.3.0 | business-pulse, call-list, canva-creator, cash-flow-snapshot, close-month, content-strategy, contract-review, crm-cleanup, crm-maintenance, customer-pulse, customer-pulse-check, friday-brief, handle-complaint, invoice-chase, job-post-builder, lead-triage, margin-analyzer, monday-brief, month-end-prep, month-heads-up, plan-payroll, price-check, quarterly-review, review-contract, run-campaign, sales-brief, smb-onboard, smb-router, tax-prep, tax-season-organizer, ticket-deflector |
| **cowork-plugin-management** | 0.2.2 | cowork-plugin-customizer, create-cowork-plugin |

### Built-in plugin (`skills-plugin/` tree)

| Plugin | Ver | Skills |
|---|---|---|
| **anthropic-skills** | 1.0.0 | canvas-design, consolidate-memory, doc-coauthoring, internal-comms, learn, schedule, setup-cowork, skill-creator, theme-factory, web-artifacts-builder *(+`docx`, `pdf`, `pptx`, `xlsx` omitted — proprietary)* |

## Regenerate / verify against live source

These plugins are re‑materialized per cowork session, so the UUIDs in the paths change. Re‑locate them with:

```sh
find ~/Library/Application\ Support/Claude/local-agent-mode-sessions -name SKILL.md
```

Resolve each `plugin_<id>` to its category:

```sh
RPM=$(find ~/Library/Application\ Support/Claude/local-agent-mode-sessions -type d -name rpm | head -1)
for p in "$RPM"/plugin_*; do
  python3 -c "import json;m=json.load(open('$p/.claude-plugin/plugin.json'));print('$(basename "$p")', m['name'], m['version'])"
done
```

## Caveats
- **Snapshot, not live.** Captured 2026‑06‑20 (re‑captured 2026‑07‑01) from one machine; versions/skill lists may differ in later app builds. `plugin_<id>` values are unstable per install — resolve via `plugin.json` (originals recorded in each `_source.txt`).
- Includes **binary assets** (TTF fonts, `shadcn-components.tar.gz`) copied byte‑for‑byte.
- `anthropic-skills` has **no `.mcp.json`/`CONNECTORS.md`** at its root — its registry/enable state lives in `manifest.json`. Note `manifest.json` still lists all 14 built‑ins including the 4 omitted proprietary skills; only 10 skill directories are present here.
- Some skills are internal (`user-invocable: false`) — see [docs/STRUCTURE.md](docs/STRUCTURE.md).
