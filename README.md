# claude-skill-nextcloud-collectives

A Claude Code skill for managing [Nextcloud Collectives](https://apps.nextcloud.com/apps/collectives) — create, navigate, and populate knowledge base pages and hierarchies via the [nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server).

## What this skill does

When invoked, this skill guides Claude to correctly use the Nextcloud Collectives MCP tools, including:

- Creating page hierarchies (the Readme.md folder pattern)
- Bulk-importing files from a directory tree into a Collective
- Writing and updating page content via WebDAV
- Setting page emojis
- Renaming and moving pages
- Fixing ProseMirror cache corruption
- Generating cross-page links with `(preview)` syntax

The skill includes reference documents for common issues, bulk-import strategies, and safe update workflows.

## Requirements

- [Claude Code](https://claude.ai/code) with the Agent SDK / skills support
- [nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server) configured and connected

### Required MCP tools

| Tool | Purpose |
|------|---------|
| `collectives_get_collectives` | List knowledge bases |
| `collectives_get_pages` | List all pages |
| `collectives_get_page` | Get single page metadata + content |
| `collectives_create_page` | Create a new page |
| `collectives_move_page` | Move or rename a page |
| `collectives_trash_page` | Soft-delete a page |
| `collectives_set_page_emoji` | Set page emoji |
| `nc_webdav_write_file` | Write/update page content |
| `nc_webdav_read_file` | Read page content |
| `nc_webdav_list_directory` | List directory structure |

## Installation

1. Copy this repository into your Claude Code skills directory:

   ```bash
   # macOS / Linux
   git clone https://github.com/HoDZadkiel/claude-skill-nextcloud-collectives \
     ~/.claude/skills/nextcloud-collectives

   # Windows
   git clone https://github.com/HoDZadkiel/claude-skill-nextcloud-collectives \
     %USERPROFILE%\.claude\skills\nextcloud-collectives
   ```

2. Ensure `nextcloud-mcp-server` is configured in your Claude Code MCP settings.

3. Claude will automatically detect the skill from `SKILL.md` and invoke it when you ask to manage Nextcloud Collectives.

## File structure

```
nextcloud-collectives/
├── SKILL.md                  # Skill definition + core operation guide
└── references/
    ├── issues.md             # Known issues and fixes
    ├── bulk-import.md        # Large-scale import strategy
    └── workflows.md          # ProseMirror repair, safe-update, cross-page links
```

## Key concepts

**Page path structure** — every page's WebDAV write path is composed of three fields:

```
WebDAV path = collectivePath / filePath / fileName
```

**Two page types:**
- *Leaf page* — no children: `fileName = {title}.md`
- *Section page* — has children: `fileName = Readme.md`, `filePath = {parent}/{title}`

**Critical rule** — never use `nc_webdav_create_directory` to create Collectives directories. Always use `collectives_create_page` and let the system manage directories automatically.

## License

MIT
