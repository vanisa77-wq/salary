# smithapple-tools 網站原始碼

每次打開這個資料夾，請先看這份 README，再去動裡面的檔案或資料夾。

這個 repo 裡的檔案，全部一起部署到同一個網站：**smithapple-tools.pages.dev**（Cloudflare Pages，推送到 `main` 後約 1～2 分鐘自動上線）。

## 裡面放了什麼

**薪資系統**
- `index.html` — 月薪計算器（薪資計算主頁）
- `daily.html` — 時薪計算器
- `summary.html` — 薪資彙總表（整月總表、轉帳清單、產生簽名連結，需登入）
- `employees.html` — 員工資料管理（`/employees`）
- `report.html` — 老師請假加班回報表
- `payslip.html` — 老師薪資單簽名頁（靠網址 `?token=` 開啟，不需登入）
- `payslip-track.html` — 薪資單簽收追蹤（需登入）

**定位金繳款收據**（跟薪資無關，但共用同一個網站部署）
- `deposit.html` — 老師填寫、產生連結給家長簽名
- `deposit-track.html` — 管理後台，查看/下載所有已簽名的收據

**肖像使用同意書**（跟薪資無關，但共用同一個網站部署）
- `consent.html` — 家長簽名頁面
- `consent-track.html` — 管理後台，查看回收狀況與統計

## 為什麼薪資、定位金、肖像同意書會放在同一個資料夾？

因為這三套系統共用同一個 GitHub repo 跟同一個 Cloudflare Pages 部署設定，所以本機資料夾也需要放在一起、結構要跟 repo 一致。它們的**功能彼此獨立**，只是**部署方式共用**。

## Supabase 架構（2026/12/19 依實際資料庫整理）

```
瀏覽器（各 html 頁面，Cloudflare Pages）
   │ supabase-js（前端公開金鑰）
   ▼
Supabase 專案「Smithapple」
   ├─ Postgres 資料庫（public schema，22 張表）
   ├─ Auth：管理員 Email／密碼登入（summary、employees、各 track 頁）
   ├─ Edge Functions：簽名連結等需要保密的讀寫
   └─ Storage：personal-attachments（私人儲存區，與薪資無關）
        │
        └─ 跨專案呼叫：老師行政平台專案的 notify-teacher-line（LINE 私訊老師）
```

| 項目 | 內容 |
|---|---|
| 專案名稱 | Smithapple |
| 專案代號 | `vicbgttehkqeqhyvtlet` |
| 主機位置 | 東京（ap-northeast-1），Postgres 17 |
| 資料量 | 約 23 MB（2026/12） |
| 排程（pg_cron） | 沒有使用 |

### 資料表

**薪資系統**

| 資料表 | 用途 | 主要使用頁面 |
|---|---|---|
| `employees` | 員工主檔：本薪、全勤、投保級距、到離職日、月中調薪、投保級距調整、特休（`al_*`）、育嬰留停紀錄、回報表帳密 | 全部薪資頁面 |
| `employee_pii` | 員工生日、身分證字號（只開放登入後讀寫） | employees、index |
| `dependents` | 健保眷屬 | employees、index |
| `employee_allowances` | 固定津貼項目 | employees、index |
| `salary_records` | 每人每月正式存檔薪資：應領／應扣明細、總計、雇主負擔、特休快照（`annual_leave`）、簽名連結與簽名（`sign_token`、`signature`、`signed_at`）、計算器狀態（`manual_state`） | index、daily、summary、payslip |
| `salary_record_history` | 已存檔薪資被訂正前的舊值快照＋原因（只能新增） | index |
| `salary_period_lock_log` | 整月月結鎖定／解鎖紀錄（只能新增） | index |
| `salary_reports` | 老師從回報表送出的請假加班（report 經由 `employee-portal` 寫入） | report、index |
| `insurance_history` | 勞健保投保紀錄（1～6 月建檔資料） | index |
| `employer_monthly_totals` | 雇主每月勞健退負擔合計 | summary |
| `daily_reports` | 舊表，目前沒有頁面使用 | — |
| `teachers` | 舊表，目前薪資頁面未使用（老師名單以老師行政平台專案為準） | — |

**表單系統**

| 資料表 | 用途 |
|---|---|
| `deposit_receipts` | 定位金繳款收據與家長簽名 |
| `consent_receipts` | 肖像使用同意書回條 |

**與本網站無關**：`personal_` 開頭的 9 張表（`personal_expenses`、`personal_recurring_bills` 等）和 Storage `personal-attachments`，屬於另一個個人工具，只是放在同一個 Supabase 專案，搬移或備份時要一起帶走。

### Edge Functions

原始碼只有一部分在本機 `supabase-edge-functions/`（未放進這個 repo）；部署方式是到 Supabase Dashboard 貼上程式碼，不是自動部署。

| 函式 | 用途 | 本機有原始碼 |
|---|---|---|
| `payslip-view` | 老師開簽名連結時讀取單筆薪資單（含特休快照） | 否 |
| `payslip-sign` | 寫入老師簽名 | 否 |
| `payslip-for-teacher` | 給老師行政平台查「有沒有待簽名的薪資單」 | 否 |
| `deposit-view` / `deposit-sign` | 定位金收據的查看與家長簽名 | 是 |
| `employee-portal` | 回報表（report.html）讀寫 employees、salary_reports | 是 |
| `temp-reset-password` | 已停用（只回傳 410），可刪除 | — |

### 跨專案整合

- 薪資彙總表「傳送LINE」會呼叫**老師行政平台**專案（`pispcttvyadsdcfhrjon`）的 `notify-teacher-line`，依**員工姓名**找到老師綁定的 LINE 帳號私訊簽名連結。
- 老師行政平台的「薪資單」頁會呼叫本專案的 `payslip-for-teacher` 查待簽名的單。
- 兩邊都靠**姓名**對應：`employees.name` 與老師行政平台的 `teachers.name` 要完全一致，改名時兩邊一起改。

### 搬移或備份時要帶走的東西

| 項目 | 怎麼處理 |
|---|---|
| 資料表、函式、權限規則 | `pg_dump` 匯出整個資料庫（連線字串在 Dashboard → Connect） |
| Storage 檔案 | 另外下載，`pg_dump` 不含檔案本身 |
| Auth 帳號 | 搬到另一個 Supabase 可一起匯出；搬到別家要重建，密碼無法帶走 |
| Edge Functions | 原始碼要先從 Dashboard 下載保存，再到新環境重新部署 |
| Secrets | 無法匯出，要在新環境重新設定 |

## 要查詳細操作方法，看規格文件資料夾

- `規格文件/薪資系統說明書.md` — 薪資系統怎麼用、怎麼部署、歷次修改紀錄（本機）
- `規格文件/表單系統說明書定位金肖像新表單.md` — 定位金收據、肖像同意書怎麼用、資料存哪裡、以後怎麼發新表單（本機）
