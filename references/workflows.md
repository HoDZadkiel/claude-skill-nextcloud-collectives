# Nextcloud Collectives 常用工作流

## 1. ProseMirror 修復流程（非根頁面）

**觸發條件**：網頁顯示 `<paragraph>`、`<bulletlist>` 等 XML 標記，或 emoji 顯示為 `??` 亂碼。

> ⚠️ **操作前必須備份內容**：`collectives_get_page` 對已刪頁面回 404；`collectives_get_trashed_pages` 只有元資料，無 content。Trash 後內容不可取回。

```
步驟 1：備份
  - 記錄：page_id、parentId、emoji
  - nc_webdav_read_file 讀取現有內容並保存

步驟 2：清除快取
  - collectives_trash_page(page_id)

步驟 3：重建
  - collectives_create_page(parent_id, title)  → 取得新 page_id

步驟 4：寫入
  - nc_webdav_write_file(path, content)

步驟 5：補設 emoji
  - collectives_set_page_emoji(new_page_id, emoji)
  （重建後 emoji 會消失，必須重設）
```

根頁面無法 trash，改用空白覆寫法，詳見 `references/issues.md` #6、#7。

---

## 2. 「新」前綴安全更新工作流

**適用情境**：格式大改版、從舊結構遷移、不確定新內容是否正確、希望使用者先比對再確認。

```
步驟 1：建草稿
  - collectives_create_page(parent_id, title="新XXX")

步驟 2：寫入新內容
  - nc_webdav_write_file(新頁路徑, 新內容)

步驟 3：（可選）設定 emoji 預覽用
  - collectives_set_page_emoji(新頁 id, emoji)

步驟 4：使用者確認後，重命名取代舊頁
  - collectives_move_page(新頁 id, title="XXX")  ← 去掉「新」字

步驟 5：刪除舊頁
  - collectives_trash_page(舊頁 id)
```

> **注意**：`collectives_move_page` 只改標題，不改 emoji；rename 後 emoji 仍保留，不需重設。

---

## 3. 批次頁面建立（> 5 頁）

詳見 `references/bulk-import.md`。

---

## 4. 頁面關聯（跨頁連結）

Nextcloud Collectives **不支援** 一般 Markdown 的相對路徑連結（`[文字](./相對路徑.md)`）。唯一有效的站內跨頁連結方式是使用**帶 `(preview)` 的完整 Collectives URL**。

### URL 格式

Collectives 頁面連結有兩種 URL 格式：

**格式 A：路徑全段無空格**

```
{base_url}/apps/collectives/{collective_name}/{filePath}/{title}?fileId={page_id}
```

- `filePath` 為空時省略（根層級頁面）
- `collective_name` 和路徑段落保留原始字元（中文不用 slug 化）
- 必須附加 `?fileId={page_id}` 查詢參數

範例（目標頁 title="目標知識庫"，filePath="飲食建議"，id=6121711）：
```
https://nextcloud.tseng-network.com/apps/collectives/健康人生/飲食建議/目標知識庫?fileId=6121711
```

**格式 B：路徑任一段含空格，或標題含特殊字元（`:`、`→`、`、`、`-` 等）**

```
{base_url}/apps/collectives/{collective_name}/{slug}-{page_id}
```

- 標題中的特殊字元（`→`、`:`、空格等）轉為 `-`，連續符號合併為單一 `-`
- **不帶** filePath 路徑段落，直接在 collective 名稱後接 slug
- slug 規則：小寫化、特殊字元轉 `-`、首尾 `-` 去除

範例（title="階段一：150→135 kg"，id=6120398）：
```
https://nextcloud.tseng-network.com/apps/collectives/健康人生/150-135-kg-6120398
```

> ⚠️ **空格是格式 B 的主要觸發條件**：Collectives URL routing 對路徑中的空格處理有缺陷，只要 filePath 的任一目錄名（如 `SQL Server`、`Nginx Proxy Manager`）或頁面標題本身（如 `JSON 與進階 SQL`）含有空格，格式 A 就會渲染失敗，必須改用格式 B。即使頁面標題是純中文無空格，只要其祖先目錄名有空格，也必須用格式 B。

### Markdown 寫法

```markdown
[顯示文字](URL (preview))
```

- 顯示文字可以是任意文字（不必是 URL）
- href 必須在 URL 後面加上空格和 `(preview)` 字串
- `(preview)` 觸發 Collectives 的內嵌預覽渲染

實際範例：
```markdown
[目標知識庫](https://nextcloud.tseng-network.com/apps/collectives/健康人生/飲食建議/目標知識庫?fileId=6121711 (preview))

[階段一：150→135 kg](https://nextcloud.tseng-network.com/apps/collectives/健康人生/150-135-kg-6120398 (preview))
```

### 如何取得連結所需資訊

1. 呼叫 `collectives_get_pages` 取得目標頁的 `id`、`filePath`、`fileName`、`title`
2. 判斷格式（滿足任一條件 → 格式 B）：
   - title 含特殊字元（`:` `→` `—` `、` `-` 等）
   - title 含空格（如 `JSON 與進階 SQL`、`與 MySQL 的差異`）
   - filePath 的任一目錄段含空格（如 `SQL Server`、`Nginx Proxy Manager`）
   - 以上皆無 → 格式 A
3. Slug 轉換規則（格式 B）：
   - 全部轉小寫
   - 所有非字母數字字元（包含中文以外）轉為 `-`
   - 合併連續 `-`，去除首尾 `-`

### ⚠️ 注意事項

- 一般 Markdown 相對路徑（如 `[文字](../其他頁面.md)`）在 Collectives 中**無法點擊跳轉**，請勿使用
- URL 中的中文字在 WebDAV 寫入時可直接使用 UTF-8，不需手動 URL encode

### ⚠️ Preview 卡片是 block 元素，會佔整行

Collectives 渲染 preview 連結時，卡片會獨佔一整行。若在連結後面緊接文字，該文字會被推到**下一行**顯示，造成排版錯位。

```markdown
❌ 錯誤：說明文字會跑到卡片下一行
[不愛吃菜族的飲食攻略](https://...?fileId=6121709 (preview))：專為不愛吃蔬菜的人設計的替代方案

✅ 正確：說明文字放在連結前面，卡片單獨一行
專為不愛吃蔬菜的人設計的替代方案：

[不愛吃菜族的飲食攻略](https://...?fileId=6121709 (preview))
```
