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

**與本網站無關**：`personal_` 開頭的 8 張表（`personal_expenses`、`personal_recurring_bills` 等）和 Storage `personal-attachments`，屬於另一個個人工具，只是放在同一個 Supabase 專案，搬移或備份時要一起帶走。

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

## 已知缺失與待處理（2026/12/19 盤點）

### 第一級：資安，要最先處理

1. **薪資資料開放公開金鑰讀寫**：`employees`、`salary_records`、`dependents`、`employee_allowances`、`insurance_history`、`employer_monthly_totals`、`salary_reports` 的 RLS policy 允許 `anon` 做 SELECT／INSERT／UPDATE／DELETE；`salary_record_history`、`salary_period_lock_log` 允許 `anon` SELECT／INSERT。前端公開金鑰寫在網頁原始碼裡、repo 又是公開的，等於任何人都能讀取、修改全部薪資。只有 `employee_pii`（生日、身分證字號）限定登入後讀寫。
   - 修法方向：這些表改成只有 `authenticated` 能讀寫；不登入的頁面（`report.html` 老師回報、`payslip.html` 簽名頁）一律只走 Edge Function（`employee-portal`、`payslip-view`、`payslip-sign`）
2. **老師回報表密碼是明文**：`employees.account`／`employees.password` 存明文，而且受第 1 點影響，公開金鑰就讀得到。要改成雜湊或改用 LINE 身分（老師平台已有 LINE 綁定）
3. **個人工具的資料表完全公開**：`personal_` 開頭的 8 張表裡，`personal_expenses`、`personal_items`、`personal_recurring_bills` 等是 `public: ALL`（任何人可讀寫），`personal_google_oauth_tokens` 也放在同一個專案。這是與薪資無關的另一個個人工具，建議搬到獨立專案並收緊權限
4. **已簽名的薪資單可以被改**：簽名頁每次即時讀資料庫，直接改資料庫（例如 2026/12/11 補特休數字）不會留下任何紀錄；`salary_record_history` 只記錄計算器存檔時的覆蓋。建議簽名時存一份不可修改的快照

### 第二級：資料或功能缺漏

5. **雇主負擔 10、11 月沒有存**：`salary_records` 115 年 10、11 月全部 11 筆的 `employer_labor`、`employer_health` 是空值、`employer_pension` 是 0（7～9 月正常）；`employer_monthly_totals` 也只有到 9 月。疑似 10 月起存檔流程漏寫，要查 `index.html` 存檔邏輯並補資料
6. **發薪日從來沒有記錄**：`salary_records.payment_date` 全部空白，開給薪證明時無法寫發薪日
7. **Edge Functions 沒有版本控管**：部署方式是到 Supabase Dashboard 貼程式碼；`payslip-view`、`payslip-sign`、`payslip-for-teacher` 本機和 repo 都沒有原始碼，要先從 Dashboard 下載保存
8. **跨專案靠姓名對應**：薪資 `employees.name` 必須和老師平台 `teachers.name` 一字不差，改名或同名就會找錯人
9. **計算器只在打開時讀一次員工資料**：員工資料改過之後，已開著的計算頁要重新整理才會用新資料。2026/12/05 因此漏掉月中調薪拆算
10. **`index.html` 難以維護**：主要計算函式 `calc()` 是混淆過的一整行程式碼（`_0x…` 變數），另外寫死陳旎詩的勞保、健保金額特例
11. **本機資料夾不是 git、經常比網站舊**：2026/12/19 比對時，`daily.html`、`report.html`、`deposit.html`、`deposit-track.html`、`consent-track.html` 本機都比 repo 舊；改程式一律以 repo 為準
12. **repo 裡的 `.md` 會被公開在網站上**：Cloudflare Pages 會把 repo 所有檔案都放上網，例如這份 README 就在 `smithapple-tools.pages.dev/README.md`
13. **管理頁共用一個登入帳號**：Supabase Auth 只有 1 個帳號，summary、employees、各 track 頁都用它，無法分辨是誰改的

### 第三級：清理與一致性

14. 沒在用的表：`daily_reports`、`teachers`（老師名單以老師平台為準）
15. 已停用的 Edge Function `temp-reset-password`（只回傳 410）可刪除
16. 介面仍有大量 emoji（`index.html` 約 54 處 ⚠️／✅），與園方「介面不用 emoji」的規範不符
17. `index.html` 沒有右下角版本戳記（其他頁有），比對版本只能看 commit
18. 沒有定期備份機制；Supabase 方案與備份保留天數要確認

## 統合到 smithapple.tw：交接資訊（2026/12/19 整理）

目標：把目前分散的系統統一到 **smithapple.tw** 一個網站。以下是現況與搬移時一定要處理的項目。

### 現況：兩個網站、兩個 Supabase 專案

| 系統 | 網址 | 託管 | GitHub repo | Supabase 專案 |
|---|---|---|---|---|
| 薪資系統＋定位金收據＋肖像同意書 | smithapple-tools.pages.dev | Cloudflare Pages | `vanisa77-wq/salary` | Smithapple（`vicbgttehkqeqhyvtlet`） |
| 老師行政平台＋家長聯絡簿 | xiaopingguo-teacher-platform.vercel.app | Vercel | `vanisa77-wq/-xiaopingguo-teacher-platform` | smithapple-teacher-platform（`pispcttvyadsdcfhrjon`） |

- 兩個 repo 都是**公開**的；都是純靜態 html，沒有建置流程，推送 `main` 後 1～2 分鐘自動上線
- 兩個 Supabase 專案在同一個組織（vanisa77-wq's Org），主機都在東京
- 兩邊互相呼叫：薪資 → `notify-teacher-line`（私訊老師）；老師平台 → `payslip-for-teacher`（查待簽名薪資單），靠**老師姓名**對應
- 帳號：GitHub `vanisa77-wq`；Cloudflare、Supabase、Vercel、LINE Developers 的登入帳號由園方提供（不寫在公開 README）
- 本機才有的完整文件（不在 repo，交接時要另外給）：`10smithapple-tools網站原始碼/規格文件/薪資系統說明書.md`、`11老師行政平台/05_操作說明/小蘋果老師行政平台_完整說明.md`

### LINE 設定（換網域時一定要改）

| 項目 | 目前的值 | 換網域時 |
|---|---|---|
| LINE Login channel ID | `2010502859` | — |
| LIFF ID | `2010502859-Lw8Btj2R`（寫死在老師平台 `index.html`） | LINE Developers 把 LIFF Endpoint URL 改成新網址，否則老師無法登入 |
| Messaging API 官方帳號 | 小蘋果托嬰中心｜老師行政平台 | — |
| Webhook URL | `https://pispcttvyadsdcfhrjon.supabase.co/functions/v1/line-webhook` | Supabase 專案不變就不用改；換專案要改 |
| 通知群組 | 「小蘋果smithapple」，群組 ID 存在 `app_settings` | 換專案要讓官方帳號在群組觸發一次事件重新記錄 |
| 推播額度 | 每月 200 則免費 | 新功能一律改用 `liff.sendMessages()` 或 reply |
| 家長官方帳號／LIFF | 尚未申請 | 統合時一併規劃 |

### 寫死在程式裡、換網域要改的網址

| 位置 | 內容 |
|---|---|
| 老師平台 `index.html`（薪資單頁） | `https://smithapple-tools.pages.dev/payslip?token=…` |
| 薪資 `summary.html`（產生簽名連結） | 用 `location.origin` 組網址，不用改，但產生連結的頁面放在哪個網域，連結就是哪個網域 |
| 老師平台 `teacher-self-api` | `https://vicbgttehkqeqhyvtlet.supabase.co/functions/v1/payslip-for-teacher` |
| 薪資 `summary.html` | 呼叫 `https://pispcttvyadsdcfhrjon.supabase.co/functions/v1/notify-teacher-line` |
| 各頁面 | Supabase 網址與前端公開金鑰（兩個專案各自寫在 html 裡） |

### 搬移步驟建議

1. **先修資安**（見「已知缺失」第一級），再搬家，避免把漏洞一起搬過去
2. 決定 Supabase 要不要合併成一個專案。合併的話，老師名單統一一張表，用 id 取代「姓名對應」
3. 決定網址結構（例如 `/salary/`、`/teacher/`、`/forms/`、`/parent/`），一個 repo、一個託管
4. 改寫死的網址、LIFF Endpoint URL、Supabase Auth 的 Site URL／Redirect URLs
5. **舊網址保留轉址**：老師手上已經收到的簽名連結是 `smithapple-tools.pages.dev/payslip?token=…`，家長收到的定位金、同意書連結也是舊網址，關掉會全部失效
6. Edge Functions 的 `Access-Control-Allow-Origin` 目前全是 `*`，搬完改成只允許 smithapple.tw
7. 搬之前先用 `pg_dump` 備份兩個資料庫＋薪資專案 Storage 的 46 個檔案

## 要查詳細操作方法，看規格文件資料夾

- `規格文件/薪資系統說明書.md` — 薪資系統怎麼用、怎麼部署、歷次修改紀錄（本機）
- `規格文件/表單系統說明書定位金肖像新表單.md` — 定位金收據、肖像同意書怎麼用、資料存哪裡、以後怎麼發新表單（本機）
