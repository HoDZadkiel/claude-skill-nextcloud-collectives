# Nextcloud Collectives 已知問題與解法

## 1. `parent_id: 0` 導致 404

**問題**：`collectives_create_page` 用 `parent_id=0` 建立頂層頁面會回傳 404。  
**解法**：改用**根頁面的實際 ID**（通常 `fileName` 為 `Readme.md`、`filePath` 為空字串的那個頁面）。

```python
# 取得根頁面 ID
pages = collectives_get_pages(collective_id=12)
root = next(p for p in pages if p.filePath == "" and p.fileName == "Readme.md")
# → 用 root.id 當 parent_id
```

## 2. 頁面重複建立（例如「香菜種植 (2)」）

**原因 A**：第一次 API 呼叫雖回傳 404，但伺服器端可能已部分建立頁面，導致重試時出現重複。

**原因 B（更常見）**：先用 `nc_webdav_create_directory` 建立目錄，再用 `collectives_create_page` 建立同名頁面，系統因目錄名稱衝突自動將頁面重命名為「標題 (2)」。

**解法**：
1. `collectives_trash_page` 刪除空白的重複頁面及其子頁（先刪子頁，再刪父頁）
2. 用 `collectives_move_page(title="正確名稱")` 重命名保留的那個（如需要）

**根本預防**：永遠不要用 `nc_webdav_create_directory` 建立 Collectives 的頁面目錄，只用 `collectives_create_page`，讓系統自動管理目錄。

## 3. Nextcloud API 速率限制

**症狀**：短時間大量平行呼叫後，Nextcloud 伺服器端拒絕請求（HTTP 429 或連線逾時）。  
**解法**：
- 分批處理，不要一次 spawn 太多 parallel agent
- 遇到拒絕就等待片刻再繼續，不要立即重試
- 批次大小建議：每批 ≤ 10 個 WebDAV 寫入

## 4. 找不到頁面的 WebDAV 路徑

**方法**：用 `collectives_get_page` 取得頁面詳細資訊，直接讀 `collectivePath`、`filePath`、`fileName` 三欄位自行組合。

## 5. 確認頁面是否已有內容

`collectives_get_pages` 回傳的 `size` 欄位代表頁面內容大小（bytes）。`size: 0` = 空頁面，尚未寫入內容。

---

## 6. 網頁顯示 ProseMirror 亂碼（`<paragraph>`、`<bulletlist>` 等 XML 標記）

**原因**：Collectives 同時維護兩份資料：
- WebDAV `.md` 檔（我們寫入的 Markdown）
- 內部 ProseMirror 資料庫快取（網頁編輯器使用）

多次用不同大小的內容覆寫同一個 WebDAV 檔案後，快取可能殘留舊的富文字格式，混入 WebDAV 的新內容一起顯示。清除瀏覽器 cookie / 快取**無效**，因為這是伺服器端資料庫問題。

**症狀識別**：
```
## 某個標題
正常文字...<paragraph dir="ltr"><strong>6. 某節</strong></paragraph><bulletlist bullet="-" isList="true">...
```

**修復方式 A：一般頁面（非根頁面）→ 刪除重建**

這是最可靠的方法，能完全清除 ProseMirror 資料庫記錄：

```python
# 1. 記下舊頁面的 parent_id（從 collectives_get_pages 取得）
# 2. 刪除舊頁面
collectives_trash_page(collective_id=11, page_id=6036305)
# 3. 重建同名頁面
new = collectives_create_page(collective_id=11, parent_id=4671536, title="頁面標題")
# 4. 寫入正確內容
nc_webdav_write_file(path="{collectivePath}/{fileName}", content="...")
# 5. 補設 emoji
collectives_set_page_emoji(collective_id=11, page_id=new.id, emoji="🔌")
```

**修復方式 B：根頁面（知識庫首頁 Readme.md）→ 空白 + 重寫 + OCC 掃描**

根頁面（`parentId` 指向知識庫本身、`fileName == "Readme.md"`）無法透過 API trash，需改用：

```python
# 步驟 1：寫入空白以清除快取
nc_webdav_write_file(path=".知識庫/知識庫名/Readme.md", content=" ")
# 步驟 2：寫入正確內容
nc_webdav_write_file(path=".知識庫/知識庫名/Readme.md", content="正確的 Markdown 內容")
```

若網頁仍顯示亂碼，需在 Nextcloud 伺服器端執行 OCC 掃描（見下方「伺服器端修復」）。

---

## 7. 根頁面無法透過 API 刪除

**問題**：對知識庫根頁面（`fileName == "Readme.md"`、`filePath == ""`）執行 `collectives_trash_page` 會回傳 404。  
**原因**：Collectives API 不允許刪除知識庫的首頁。  
**替代方案**：見上方問題 6 的「修復方式 B」，改用 WebDAV 覆寫 + OCC 掃描。

---

## 8. Nextcloud AIO：伺服器端修復指令

當 WebDAV 寫入後網頁仍顯示異常，需透過 Docker 執行 OCC 指令。

**容器名稱**：`nextcloud-aio-nextcloud`

```bash
# 掃描特定使用者的檔案，強制 Nextcloud 重新索引
docker exec --user www-data nextcloud-aio-nextcloud php occ files:scan {username}

# 若掃描失敗（SQLSTATE[22021] UTF-8 編碼錯誤），先清空垃圾桶再掃描
docker exec --user www-data nextcloud-aio-nextcloud php occ trashbin:cleanup {username}
docker exec --user www-data nextcloud-aio-nextcloud php occ files:scan {username}

# 列出 Collectives 所有可用 OCC 指令
docker exec --user www-data nextcloud-aio-nextcloud php occ list collectives
```

**UTF-8 掃描錯誤說明**：
```
SQLSTATE[22021]: Character not in repertoire: ERROR: invalid byte sequence for encoding "UTF8": 0x81
```
發生在垃圾桶內有無效 UTF-8 字元的檔案時。先執行 `trashbin:cleanup` 清除垃圾桶，再重新掃描即可解決。

---

## 10. Trash 後頁面內容無法取回

**症狀**：`collectives_get_page(page_id)` 對已刪頁面回傳 404。  
**`collectives_get_trashed_pages`** 可列出垃圾桶清單，但只有元資料（id、title、emoji、filePath），**無 content 欄位**。  
**解法**：在執行 `collectives_trash_page` 前，務必先用 `nc_webdav_read_file` 讀取並保存內容。若已刪除，只能從 session transcript 或其他備份還原。

---

## 9. 新建分層頁面後原葉頁面被自動轉換

**現象**：在一個葉頁面（`{title}.md`）下建立子頁面後，原頁面自動變成分層頁面：
- 原來的 `{title}.md` 消失
- 出現 `{title}/Readme.md`（內容可能為空）
- 子頁面放在 `{title}/` 目錄下

**處理方式**：建立子頁面後，務必確認原葉頁面的 `fileName` 是否已變成 `Readme.md`，並重新寫入其內容：

```python
pages = collectives_get_pages(collective_id=11)
parent = next(p for p in pages if p.title == "原頁面標題")
# 確認 fileName 已變成 Readme.md
nc_webdav_write_file(
    path=f"{parent.collectivePath}/{parent.filePath}/{parent.fileName}",
    content="原來的內容"
)
```
