# claude-skill-nextcloud-collectives

A Claude Code skill for managing [Nextcloud Collectives](https://apps.nextcloud.com/apps/collectives) — create, navigate, and populate knowledge base pages and hierarchies via the [nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server).

一個用於管理 [Nextcloud Collectives](https://apps.nextcloud.com/apps/collectives) 的 Claude Code Skill，透過 [nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server) 建立、瀏覽並填充知識庫頁面與層級結構。

---

## What this skill does / 功能說明

When invoked, this skill guides Claude to correctly use the Nextcloud Collectives MCP tools, including:

啟用後，此 Skill 引導 Claude 正確使用 Nextcloud Collectives MCP 工具，包含：

- Creating page hierarchies (the Readme.md folder pattern)／建立頁面層級（Readme.md 資料夾模式）
- Bulk-importing files from a directory tree into a Collective／從目錄樹批量匯入檔案至知識庫
- Writing and updating page content via WebDAV／透過 WebDAV 寫入與更新頁面內容
- Setting page emojis／設定頁面 emoji
- Renaming and moving pages／重命名與移動頁面
- Fixing ProseMirror cache corruption／修復 ProseMirror 快取損壞
- Generating cross-page links with `(preview)` syntax／產生帶 `(preview)` 的跨頁連結

The skill includes reference documents for common issues, bulk-import strategies, and safe update workflows.

Skill 內含常見問題解法、批量匯入策略與安全更新工作流的參考文件。

---

## Requirements / 環境需求

- [Claude Code](https://claude.ai/code) with the Agent SDK / skills support
- [nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server) configured and connected

### Required MCP tools / 必要 MCP 工具

| Tool | Purpose／用途 |
|------|--------------|
| `collectives_get_collectives` | List knowledge bases／列出所有知識庫 |
| `collectives_get_pages` | List all pages／列出所有頁面 |
| `collectives_get_page` | Get single page metadata + content／取得單一頁面資訊 |
| `collectives_create_page` | Create a new page／建立新頁面 |
| `collectives_move_page` | Move or rename a page／移動或重命名頁面 |
| `collectives_trash_page` | Soft-delete a page／軟刪除頁面 |
| `collectives_set_page_emoji` | Set page emoji／設定頁面 emoji |
| `nc_webdav_write_file` | Write/update page content／寫入頁面內容 |
| `nc_webdav_read_file` | Read page content／讀取頁面內容 |
| `nc_webdav_list_directory` | List directory structure／列出目錄結構 |

---

## Installation / 安裝方式

1. Clone this repository into your Claude Code skills directory:

   將此 repo clone 至 Claude Code skills 目錄：

   ```bash
   # macOS / Linux
   git clone https://github.com/HoDZadkiel/claude-skill-nextcloud-collectives \
     ~/.claude/skills/nextcloud-collectives

   # Windows
   git clone https://github.com/HoDZadkiel/claude-skill-nextcloud-collectives \
     %USERPROFILE%\.claude\skills\nextcloud-collectives
   ```

2. Ensure `nextcloud-mcp-server` is configured in your Claude Code MCP settings.

   確認 `nextcloud-mcp-server` 已設定於 Claude Code 的 MCP 設定中。

3. Claude will automatically detect the skill from `SKILL.md` and invoke it when you ask to manage Nextcloud Collectives.

   Claude 會自動從 `SKILL.md` 偵測並在你要求管理 Nextcloud Collectives 時啟用此 Skill。

---

## File structure / 檔案結構

```
nextcloud-collectives/
├── SKILL.md                  # Skill definition + core operation guide／Skill 定義與核心操作指南
└── references/
    ├── issues.md             # Known issues and fixes／已知問題與解法
    ├── bulk-import.md        # Large-scale import strategy／大規模匯入策略
    └── workflows.md          # ProseMirror repair, safe-update, cross-page links／常用工作流
```

---

## Key concepts / 核心概念

**Page path structure** — every page's WebDAV write path is composed of three fields:

**頁面路徑結構** — 每個頁面的 WebDAV 寫入路徑由三個欄位組合：

```
WebDAV path = collectivePath / filePath / fileName
```

**Two page types／兩種頁面類型：**
- *Leaf page* — no children: `fileName = {title}.md`／葉頁面（無子頁面）
- *Section page* — has children: `fileName = Readme.md`, `filePath = {parent}/{title}`／分層頁面（有子頁面）

**Critical rule／重要規則** — Never use `nc_webdav_create_directory` to create Collectives directories. Always use `collectives_create_page` and let the system manage directories automatically.

永遠不要用 `nc_webdav_create_directory` 建立 Collectives 目錄，只用 `collectives_create_page`，讓系統自動管理目錄。

---

## License

MIT
