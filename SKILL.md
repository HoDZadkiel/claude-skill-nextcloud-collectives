---
name: nextcloud-collectives
description: >
  Manage Nextcloud Collectives (knowledge bases): create, navigate, and populate pages and
  hierarchies using the nextcloud-mcp-server tools. Use this skill whenever the user wants to
  organize notes, research, or documentation into a Nextcloud knowledge base — including
  bulk imports from file directories, multi-level page structures, reading or writing page
  content, renaming pages, or fixing layout issues. Also use it when the user asks about
  how Collectives pages, paths, or the Readme.md folder pattern work.
compatibility:
  tools:
    - mcp__nextcloud__collectives_get_collectives
    - mcp__nextcloud__collectives_get_pages
    - mcp__nextcloud__collectives_get_page
    - mcp__nextcloud__collectives_create_page
    - mcp__nextcloud__collectives_move_page
    - mcp__nextcloud__collectives_trash_page
    - mcp__nextcloud__collectives_restore_page
    - mcp__nextcloud__collectives_set_page_emoji
    - mcp__nextcloud__nc_webdav_read_file
    - mcp__nextcloud__nc_webdav_write_file
    - mcp__nextcloud__nc_webdav_list_directory
  mcp_server: https://github.com/cbcoutinho/nextcloud-mcp-server
---

# Nextcloud Collectives 操作指南

> **按需載入**：
> - 遇到錯誤、意外行為、重複頁面、頁面亂碼 → 讀 `references/issues.md`
> - 批量匯入或建立多層結構（> 5 頁）→ 讀 `references/bulk-import.md`
> - ProseMirror 修復 / 「新」前綴安全更新工作流 / **跨頁連結（關聯）** → 讀 `references/workflows.md`

---

## 核心概念：頁面路徑結構

每個頁面的 WebDAV 寫入路徑由三個欄位組合：

```
WebDAV 路徑 = collectivePath / filePath / fileName
```

範例：`collectivePath=.知識庫/學無止盡`、`filePath=研究調查/功能安全SIL研究`、`fileName=Readme.md`
→ `.知識庫/學無止盡/研究調查/功能安全SIL研究/Readme.md`

**根層級頁面**（`filePath` 為空字串）省略中間段：`collectivePath / fileName`

---

## 兩種頁面類型

**葉頁面**（無子頁面）：`fileName = {頁面標題}.md`

**分層頁面**（有子頁面）— Readme.md 模式：
- `fileName = Readme.md`
- `filePath = {父目錄}/{頁面標題}`（系統自動建立子目錄）
- 自身內容寫入 `Readme.md`；子頁面放在同一目錄下
- 分層頁面可同時有自己的內容與子頁面，兩者不衝突

### ⚠️ 不要用 `nc_webdav_create_directory` 建立 Collectives 目錄

Collectives 會在 `collectives_create_page` 時**自動**建立所需目錄。若事先手動用 WebDAV 建立同名目錄，再用 API 建頁面，系統會命名衝突，把頁面重新命名為「標題 (2)」產生重複。

```
❌ 錯誤流程（會產生「香菜種植 (2)」重複頁面）：
   nc_webdav_create_directory("香菜種植")   ← 先建目錄
   collectives_create_page(title="香菜種植") ← 衝突！變成 "香菜種植 (2)"

✅ 正確流程：
   collectives_create_page(title="香菜種植") ← 只用 API，系統自動建目錄
   collectives_get_pages(...)               ← 確認實際 filePath
   nc_webdav_write_file("香菜種植/Readme.md") ← 用確認後的路徑寫入
```

### ⚠️ 建立分層頁面後，務必用 `collectives_get_pages` 確認實際 `filePath`

`collectives_create_page` 回傳的資料不含 `filePath`。寫入 `Readme.md` 前必須先呼叫 `collectives_get_pages` 取得頁面的實際 `filePath`（命名衝突時系統可能自動加後綴），否則會寫到錯誤路徑（404）。

### ⚠️ 不要為「單一總覽」額外建子頁

若一個分層頁面**只有一個子頁面**，且該子頁的用途是整體說明（如「總覽」），
**不應**建立子頁；應將內容直接寫入該分層頁面的 `Readme.md`，保持結構扁平。

```
✅ 正確：內容寫在 Readme.md，無子頁
   台灣/Readme.md   ← 包含台灣完整說明

❌ 錯誤：只有一個總覽子頁
   台灣/Readme.md   ← 空洞的佔位索引
   台灣/總覽.md     ← 實際內容放在這裡
```

若已建立單一總覽子頁，修正步驟：
1. 讀取子頁內容（`nc_webdav_read_file`）
2. 將內容寫入父頁的 `Readme.md`（`nc_webdav_write_file`）
3. 用 `collectives_trash_page` 刪除多餘的子頁

---

## 寫入頁面內容

Collectives API 沒有原生「更新內容」端點，內容一律透過 WebDAV 寫入：

```python
nc_webdav_write_file(
    path="{collectivePath}/{filePath}/{fileName}",
    content="markdown 內容"
)
```

### ⚠️ 建立頁面後立即設定 emoji

每建立一個頁面，應在寫完內容後**立即**呼叫 `collectives_set_page_emoji` 設定 emoji，不要等到全部頁面建完後才統一補設。這樣即使中途出錯，已建好的頁面也有完整的 emoji。

### ⚠️ 不要在內容開頭加描述頁面本身的標題

Collectives 以**檔名**作為頁面標題，若內容第一行有 `# 標題` 或 `## 標題`（即使是 H2），UI 會顯示兩個標題。內容應直接從第一段文字或第一個**段落小節**開始，不要在最頂端放描述整頁主題的標題行。

```markdown
✅ 正確：直接從說明文字開始
   香菜（學名：Coriandrum sativum）是繖形科植物...

   ## 主要章節一
   ...

❌ 錯誤：第一行是描述頁面本身的大標題
   ## 香菜品種介紹

   香菜（學名：Coriandrum sativum）是繖形科植物...
```

### ⚠️ 建立頂層頁面時不要用 `parent_id=0`

`parent_id=0` 會導致 404。應先用 `collectives_get_pages` 找出根頁面（`filePath==""` 且 `fileName=="Readme.md"`）的實際 ID，再用它當 `parent_id`。

---

## Markdown 格式規範

寫入頁面內容時應遵守以下格式，確保知識庫的可讀性與一鍵操作體驗。

### 網址（URL）

使用可點擊的 Markdown 連結，**顯示名稱應為有意義的文字**，而非原始 URL：

```markdown
✅ [桃捷雲平台](https://cloud.tymetro.com.tw)
✅ [Portainer 容器管理](https://docker.tymetro.com.tw)
❌ [https://nextcloud.tseng-network.com/apps/collectives/...%E9%95%B7URL...](https://...)
```

Collectives 站內 cross-page 連結尤其容易產生 URL-encoded 亂碼顯示名稱，務必替換為正常文字標籤。

### IP 位址、單行指令值

使用 inline backtick 包覆，方便在 UI 中一鍵複製：

```markdown
✅ **IP 位址**：`192.168.12.148`
✅ **帳號**：`ubuntu`
✅ 執行 `sudo systemctl restart kafka.service`
❌ IP 位址：192.168.12.148（裸值，無法一鍵複製）
```

### 帳號 / 密碼（需一鍵複製）

> ⚠️ Collectives 表格儲存格內的 inline backtick **沒有複製按鈕**。帳號密碼需要獨立 code block 才能一鍵複製。

```markdown
✅ 獨立 code block：

**帳號：**
```
root
```

**密碼：**
```
testtest
```

❌ 表格 backtick（顯示正確，但無複製按鈕）：
| **帳號** | `root` |
| **密碼** | `testtest` |
```

### 多行指令

使用 ` ```bash ` 代碼區塊，不要用純文字列表：

```markdown
✅  →  ```bash
       sudo systemctl stop kafka.service
       sudo systemctl start kafka.service
       ```
❌  →  1. 執行 sudo systemctl stop kafka.service
       2. 執行 sudo systemctl start kafka.service
```

### ⚠️ 步驟說明禁止用 code block 包裝

code block（` ``` `）只應用於：真正的程式碼、終端機指令、帳號/密碼等需一鍵複製的單一值、以及需要特殊對齊顯示的數值（如化學濃度）。

**操作步驟、注意事項、設定清單等說明性內容一律使用 Markdown 有序或無序清單**，不可放進 code block，否則 Collectives 會渲染為等寬字型且編號功能失效。

```markdown
✅ 正確：一般步驟用有序清單
   1. 取下冠芽，切口朝上風乾 3–5 天
   2. 剝除底部 3–4 圈葉片
   3. 插入砂質培養土，深度 3–5 cm

❌ 錯誤：步驟放進 code block（編號失效、格式異常）
   ```
   1. 取下冠芽，切口朝上風乾 3–5 天
   2. 剝除底部 3–4 圈葉片
   3. 插入砂質培養土，深度 3–5 cm
   ```

✅ 正確：化學濃度等單值保留 inline backtick
   乙烯利 `250–500 ppm` 水溶液，每株灌入葉心 `50–100 ml`
```

---

## 常用工具速查

| 工具 | 用途 |
|------|------|
| `collectives_get_collectives` | 列出所有知識庫（取得 collective_id）|
| `collectives_get_pages` | 列出所有頁面（含 id、parentId、fileName、filePath、size）|
| `collectives_get_page` | 取得單一頁面 metadata + 內容 |
| `collectives_create_page` | 建立新頁面（空白；需再用 WebDAV 寫入內容）|
| `collectives_move_page` | 移動頁面或改標題（傳 `title` 參數可重命名）|
| `collectives_trash_page` | 軟刪除頁面（可還原；**根頁面無法刪除**）|
| `collectives_get_trashed_pages` | 列出垃圾桶中的頁面（只有元資料，無 content）|
| `collectives_set_page_emoji` | 設定頁面 emoji 圖示 |
| `nc_webdav_write_file` | 寫入 / 更新頁面內容 |
| `nc_webdav_read_file` | 讀取頁面內容 |
| `nc_webdav_list_directory` | 列出目錄結構 |

---

## ProseMirror 雙重快取機制（重要）

Collectives 對每個頁面同時維護兩份資料：

1. **WebDAV 檔案**（`.md`）：透過 `nc_webdav_write_file` 讀寫的原始 Markdown
2. **ProseMirror 資料庫快取**：Collectives 內部的富文字格式，用於網頁編輯器顯示

兩者可能不同步。若網頁顯示出現 `<paragraph>`、`<bulletlist>` 等 XML 標記或 emoji 亂碼，即為快取損壞。

修復需 **trash → 重建 → 重寫 → 重設 emoji**；**操作前務必備份內容**，已刪頁面無法從 API 取回。詳見 `references/workflows.md`。

---

## 安全更新工作流

對已有內容的頁面進行大改版時，建議先建「新XXX」草稿供使用者確認後再替換舊頁，避免直接覆寫出錯。詳見 `references/workflows.md`。
