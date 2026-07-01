# Where Claude Desktop stores its skills

Snapshot machine: macOS, captured **2026‑06‑20**. Claude Desktop app bundle at `/Applications/Claude.app`.

## Key finding

Skills are **not bundled in the app**. A search of `/Applications/Claude.app` for `SKILL.md` returns nothing. Instead, Claude Desktop's **local agent mode ("cowork")** materializes skills to disk as **Claude‑Code‑style plugins**, under the per‑session store:

```
~/Library/Application Support/Claude/local-agent-mode-sessions/
```

Local agent mode runs in a lightweight VM (note the sibling `~/Library/Application Support/Claude/vm_bundles/` and `claude-code-vm/`), and the plugins are written to the host session store that the VM mounts.

## The two trees

### 1. Category plugins — the `rpm/` tree

```
local-agent-mode-sessions/<accountId>/<sessionId>/rpm/plugin_<id>/
```

On this machine:

| Token | Value | Source of truth |
|---|---|---|
| `<accountId>` | `6ac84910-b0da-46a0-9fc1-71052c659a1f` | `…/Claude/cowork-enabled-cli-ops.json` → `ownerAccountId` |
| `<sessionId>` | `01e9cf4f-2493-4669-a30f-3fb9cb41cf87` | the cowork session directory |

Full path that the dump was taken from:

```
~/Library/Application Support/Claude/local-agent-mode-sessions/6ac84910-b0da-46a0-9fc1-71052c659a1f/01e9cf4f-2493-4669-a30f-3fb9cb41cf87/rpm/
```

`plugin_<id>` → category mapping observed:

| Plugin dir | `plugin.json` name | Version |
|---|---|---|
| `plugin_014WxCYbLf7f3uw2isHFR9US` | productivity | 1.3.0 |
| `plugin_01XXJmxLXPEhPMmnxmrgntNw` | design | 1.2.0 |
| `plugin_01VTbvGZYaCVU2CNSvhDCnkg` | data | 1.1.0 |
| `plugin_01FTLa86dhbVJ3HB1LdHdhN7` | engineering | 1.2.0 |
| `plugin_01KmRfL8EXGF3PeqMRzef1TR` | finance | 1.3.0 |
| `plugin_01AYHYqVLaZRH2Vi6aHgDwEw` | product-management | 1.2.0 |
| `plugin_019TBdWa5NQJJuDFmEc4k6BJ` | operations | 1.3.0 |
| `plugin_017zncz89kmhdPgdpZQZm5Dj` | small-business | 0.3.0 |
| `plugin_0155zZVATbJU3jHUmPP9NvMC` | cowork-plugin-management | 0.2.2 |

The plugin IDs are KSUID/ULID‑style identifiers and are **not stable across installs**; resolve them by reading each `plugin.json`, not by hard‑coding the ID. (Per‑plugin `_source.txt` files in this dump record the original ID + path.)

### 2. Built-in skills — the `skills-plugin/` tree

```
local-agent-mode-sessions/skills-plugin/<sessionId>/<accountId>/
```

Note the two UUIDs appear in the **opposite order** from the `rpm/` tree. Full path here:

```
~/Library/Application Support/Claude/local-agent-mode-sessions/skills-plugin/01e9cf4f-2493-4669-a30f-3fb9cb41cf87/6ac84910-b0da-46a0-9fc1-71052c659a1f/
```

This is the `anthropic-skills` plugin (`plugin.json` name `anthropic-skills`, v1.0.0, ~9.5 MB) holding the claude.ai‑style built‑ins. On disk it ships 14: `canvas-design, consolidate-memory, doc-coauthoring, docx, internal-comms, learn, pdf, pptx, schedule, setup-cowork, skill-creator, theme-factory, web-artifacts-builder, xlsx` — but the 4 proprietary ones (`docx, pdf, pptx, xlsx`) are **omitted from this public mirror**, leaving 10 here. Its `manifest.json` lists each skill with an `enabled` flag (all `true` at capture), a `creatorType: anthropic`, and an `updatedAt` timestamp; the manifest's own `lastUpdated` was epoch‑ms `1781993253722`.

## Related files in `…/Claude/` worth knowing

| File / dir | Role |
|---|---|
| `cowork-enabled-cli-ops.json` | holds `ownerAccountId` (the `<accountId>` above) |
| `claude_desktop_config.json` | desktop MCP server config |
| `config.json` | app config (had `lastSeenRequireCoworkFullVmSandbox`) |
| `vm_bundles/claudevm.bundle/` | the cowork VM disk images (`rootfs.img`, `sessiondata.img`, `.cowork-adopted`) |
| `claude-code-vm/2.1.85/` | the Claude Code SDK build the VM runs |

## Re-find on any machine

```sh
# every skill, wherever the session UUIDs landed
find ~/Library/Application\ Support/Claude/local-agent-mode-sessions -name SKILL.md

# resolve plugin_<id> -> category
RPM=$(find ~/Library/Application\ Support/Claude/local-agent-mode-sessions -type d -name rpm | head -1)
for p in "$RPM"/plugin_*; do
  python3 -c "import json;m=json.load(open('$p/.claude-plugin/plugin.json'));print('$(basename "$p")', m['name'], m['version'])"
done
```
