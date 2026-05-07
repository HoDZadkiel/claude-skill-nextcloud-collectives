# 大規模頁面遷移策略（從目錄批量匯入）

當需要把目錄樹（例如幾十個 `.md` 檔案、多層子目錄）搬入 Collectives 時，依序分層建立：

## 第一步：勘查來源目錄
```python
nc_webdav_list_directory(path="Project/research_研究調查/...")
```
記錄目錄結構、檔名、層級關係。

## 第二步：建立分層（section）頁面
由外層到內層，逐層 `collectives_create_page`，每層確認 ID 再往下建。

## 第三步：建立葉頁面
所有葉頁面（`.md` 檔）在所屬父頁面建好後再建立。

## 第四步：批次寫入內容
並行讀取來源檔案 + 並行寫入目標頁面，但控制批次大小避免速率限制（每批 ≤ 10 個 WebDAV 寫入）。

## 來源 → 目標路徑對應模式

| | 路徑 |
|---|---|
| 來源 | `Project/research/.../notes/quality-audit.md` |
| 目標 | `.知識庫/知識庫名/研究調查/.../筆記/品質審查清單.md` |

目錄名可含中英文對照（`notes_筆記`→`筆記`），需自行映射。

## 斷點續傳

如果中途中斷，用 `collectives_get_pages` 的 `size` 欄位找出 `size: 0` 的頁面，只補寫那些空頁面。

## 典型工作流程

### 建立新知識庫結構

1. `collectives_get_collectives` → 取得 collective_id
2. `collectives_get_pages` → 找根頁面 ID
3. 逐層 `collectives_create_page`（外層到內層）；**不要**另外用 `nc_webdav_create_directory` 建目錄
4. 每建一個分層頁面，立刻再呼叫 `collectives_get_pages` 確認實際 `filePath`（命名衝突時系統會自動加後綴）
5. 用確認後的路徑對每個頁面 `nc_webdav_write_file` 寫入內容（分層頁面寫 `Readme.md`）
6. 每個頁面寫入後立刻呼叫 `collectives_set_page_emoji` 設定 emoji

### 修改現有頁面標題

```python
collectives_move_page(
    collective_id=12,
    page_id=5479827,
    title="新標題"   # 只改標題，不移動位置
)
```

### 確認頁面內容是否正確

```python
result = collectives_get_page(collective_id=12, page_id=5479830)
# result.content 即 markdown 內容
# result.page.size 即內容大小
```
