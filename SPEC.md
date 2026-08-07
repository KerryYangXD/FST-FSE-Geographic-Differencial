# WebFlow — 網頁自動化流程工具 規格書 v0.1

> 狀態：草案，待確認後開始實作
> 最後更新：2026-08-07

---

## 1. 這個東西是什麼

一個跑在**你自己電腦上**的工具。你用瀏覽器打開它的介面，把一連串動作**照順序排好**（開網頁 → 點按鈕 → 輸入文字 → 等待 → 下載檔案 → 把頁面存成 PDF），按下執行，它就會開一個瀏覽器照著做，並把產出的檔案存到你指定的資料夾。

不想手打選擇器的時候，可以按「錄製」：它會開一個瀏覽器視窗，你實際操作一遍，它自動把你的動作轉成步驟，之後再回編輯器微調。

### 1.1 已確認的三個決定

| 項目 | 決定 |
|---|---|
| 形式 | **本機 Web App**（Node 服務 + 瀏覽器 UI，綁 `127.0.0.1`） |
| 目標元素怎麼指定 | **錄製 + 手動微調**（錄製器產生候選選擇器，編輯器可改） |
| 主要輸出 | **頁面另存 PDF**；同時保留「點連結下載原始檔」（這是你原始需求的核心，一併列為第一階段功能） |

### 1.2 明確不做的事（Non-goals）

- 不做驗證碼繞過、不做反偵測／瀏覽器指紋偽裝。
- 不做雲端多人協作、不做帳號系統（就是單機單人）。
- 不做通用爬蟲框架（不自動全站爬取），只做**你明確寫下的步驟**。
- 第一階段不做手機瀏覽器模擬、不做行動 App 自動化。

### 1.3 合規前提

只用在你有權限存取的網站。工具預設對每個步驟加入節流間隔，並且不會嘗試繞過任何存取控制。登入類流程由你自己提供帳密（見 §9 密碼處理）。

---

## 2. 使用者流程

```
┌─ 建立流程 ───────────────────────────────────────────────┐
│  A. 按「錄製」→ 輸入起始網址 → 開瀏覽器 → 你實際操作一遍   │
│     → 按「結束錄製」→ 自動產生步驟清單                     │
│                          或                               │
│  B. 直接在編輯器手動新增步驟                              │
└──────────────────────────────────────────────────────────┘
                          ↓
┌─ 編輯 ───────────────────────────────────────────────────┐
│  拖曳排序 / 停用某步驟 / 改選擇器 / 加等待 / 設變數        │
└──────────────────────────────────────────────────────────┘
                          ↓
┌─ 執行 ───────────────────────────────────────────────────┐
│  即時看到：目前跑到第幾步、瀏覽器畫面、日誌               │
│  可以：暫停 / 單步執行 / 中止                             │
└──────────────────────────────────────────────────────────┘
                          ↓
┌─ 產出 ───────────────────────────────────────────────────┐
│  output/<流程名>/<執行時間>/  下載檔、PDF、截圖、run.json  │
└──────────────────────────────────────────────────────────┘
```

---

## 3. 資料模型

流程存成一個 JSON 檔（`data/flows/<id>.json`），純文字、好備份、好進 git。

### 3.1 Flow

```jsonc
{
  "id": "flow_bls_state_wage",
  "name": "下載各州薪資報表",
  "description": "從 XXX 網站抓取指定州別的薪資 PDF",
  "version": 3,
  "createdAt": "2026-08-07T10:00:00Z",
  "updatedAt": "2026-08-07T11:20:00Z",

  "variables": [
    { "name": "state",    "default": "California", "secret": false },
    { "name": "username", "default": "",           "secret": false },
    { "name": "password", "default": "",           "secret": true  }
  ],

  "config": {
    "headless": false,              // 預設開視窗，看得到在做什麼
    "defaultTimeoutMs": 15000,
    "stepDelayMs": 300,             // 每步之間的節流
    "viewport": { "width": 1440, "height": 900 },
    "outputDir": "output/{{flow.name}}/{{run.startedAt}}",
    "onError": "pause",             // pause | stop | continue
    "keepBrowserOpenOnError": true
  },

  "steps": [ /* 見 §4 */ ]
}
```

### 3.2 Step（共同欄位）

每個步驟都有這些欄位：

```jsonc
{
  "id": "step_7",
  "type": "click",
  "label": "點『下載 PDF』按鈕",   // 顯示在 UI 上的名字
  "enabled": true,
  "timeoutMs": 15000,              // 覆寫預設
  "retry": { "count": 2, "delayMs": 1000 },
  "continueOnError": false,
  "notes": ""
}
```

### 3.3 Target（怎麼指到畫面上的元素）

這是整個工具最關鍵的資料結構。**一個目標帶一組候選選擇器**，執行時依序嘗試：

```jsonc
{
  "primary":   { "kind": "role", "role": "button", "name": "下載 PDF" },
  "fallbacks": [
    { "kind": "text",  "value": "下載 PDF" },
    { "kind": "css",   "value": "#report-actions > button.download" },
    { "kind": "xpath", "value": "//div[@id='report']//button[2]" }
  ],
  "frame": { "kind": "css", "value": "iframe#report" },   // 選填，元素在 iframe 內
  "nth": 0                                                // 多個相符時取第幾個
}
```

支援的 `kind`：`role`(ARIA role + 可存取名稱，最穩)、`text`、`label`、`placeholder`、`testid`、`altText`、`title`、`css`、`xpath`。

**選擇器漂移提示**：如果 `primary` 失敗但某個 `fallback` 成功，執行紀錄會標記這一步「選擇器已漂移」，UI 上顯示黃色警告並建議把成功的那個提升為 primary。這是網站改版後最常見的壞掉原因，早點看到比較好修。

---

## 4. 步驟類型

### 4.1 第一階段（M1，必做）

| type | 參數 | 說明 |
|---|---|---|
| `goto` | `url`, `waitUntil` (`load`\|`domcontentloaded`\|`networkidle`) | 開網址。`url` 支援變數插值 |
| `click` | `target`, `button`, `clickCount`, `modifiers[]` | 點按鈕／連結 |
| `fill` | `target`, `value`, `clear` | 一次性填入文字（一般輸入框） |
| `type` | `target`, `text`, `delayMs` | 逐字輸入（給有自動完成／即時搜尋的欄位） |
| `press` | `target?`, `key` | 按鍵，例如 `Enter`、`Tab` |
| `select` | `target`, `values[]` | 下拉選單 |
| `check` / `uncheck` | `target` | 勾選框 |
| `waitFor` | `mode` (`selector`\|`hidden`\|`navigation`\|`networkIdle`\|`urlMatch`\|`timeout`), `target?`, `ms?`, `pattern?` | 等待 |
| `download` | `trigger`(`target` 或 `url`), `saveAs`, `timeoutMs` | **點連結／按鈕觸發下載，存到輸出資料夾**。`saveAs` 留空則沿用網站原檔名 |
| `printPdf` | `saveAs`, `format`, `landscape`, `margin`, `printBackground`, `scale`, `pageRanges`, `headerTemplate`, `footerTemplate` | **把目前頁面存成 PDF** |
| `screenshot` | `saveAs`, `fullPage`, `target?` | 截圖（整頁或指定區塊） |
| `scroll` | `to` (`top`\|`bottom`\|`element`\|`pixels`), `target?`, `y?` | 捲動（很多網站要捲到才會載入內容） |
| `sleep` | `ms` | 固定等待，最後手段 |

### 4.2 第二階段（M2）

| type | 說明 |
|---|---|
| `hover` | 滑鼠移過去（給下拉選單） |
| `upload` | 上傳檔案到 `<input type=file>` |
| `switchTab` | 切換分頁（`index` 或 `urlMatch`），處理「點了開新視窗」 |
| `assert` | 斷言（元素可見／文字包含／數量等於），失敗就停 |

### 4.3 第三階段（M3）

| type | 說明 |
|---|---|
| `extract` | 抓取文字／屬性／整個表格，存進變數或輸出成 CSV |
| `setVariable` | 設變數（常數或從前一步結果） |
| `loop` | 對一個清單（變數陣列或 CSV 檔）重複執行一組子步驟 |
| `if` | 條件分支（元素存在與否） |

### 4.4 變數插值

任何字串欄位都可以寫 `{{變數名}}`：

```jsonc
{ "type": "fill",     "target": {...}, "value": "{{state}}" }
{ "type": "printPdf", "saveAs": "{{state}}_薪資報表.pdf" }
{ "type": "goto",     "url": "https://example.com/report?state={{state}}" }
```

內建變數：`{{run.id}}`、`{{run.startedAt}}`、`{{loop.index}}`、`{{loop.item}}`、`{{flow.name}}`。

---

## 5. 錄製器

### 5.1 運作方式

1. 你按「開始錄製」，填起始網址。
2. 後端用 Playwright 開一個**有頭**的 Chromium（persistent context，登入狀態會留著，下次錄製不用重登）。
3. 用 `addInitScript` 在每個 frame 注入錄製腳本，用 capture phase 攔 `click` / `input` / `change` / `keydown`。
4. 每次事件在瀏覽器端就地計算**候選選擇器**（role+名稱 → testid → label/placeholder → 文字 → 穩定 CSS 路徑 → XPath），透過 `exposeBinding` 回傳後端。
5. 頁面上浮一條錄製工具列，按鈕：`⏸ 暫停` `⬇ 這裡要下載` `🖨 這裡存 PDF` `⏱ 插入等待` `📸 截圖` `⏹ 結束`。
6. 結束後產生步驟清單，直接載入編輯器。

### 5.2 錄製時的自動處理

- 連續打字合併成**一個** `fill` 步驟（debounce 500ms），不會變成一堆 keypress。
- 導航（換頁）自動插入 `waitFor: navigation`。
- 偵測到瀏覽器 download 事件，自動變成 `download` 步驟。
- 密碼欄位（`type=password`）的值**不寫進 JSON**，改成 `{{password}}` 並自動建立一個 secret 變數。

---

## 6. 執行引擎

### 6.1 流程

```
建立 run → 開瀏覽器 → for 每個 enabled 步驟：
    解析變數插值
    解析 target（primary → fallbacks 依序）
    執行動作（含 retry）
    記錄：耗時、用了哪個選擇器、成功/失敗、步驟後截圖
    推送事件到 UI (WebSocket)
→ 收尾：寫 run.json、關瀏覽器（失敗時可留著）
```

### 6.2 執行控制

- **暫停 / 續跑 / 中止 / 單步**。
- `onError: pause` 時，失敗會停在原地並保留瀏覽器，你可以手動在瀏覽器裡處理（例如過一次登入），再按續跑。這對第一次除錯非常實用。
- 「從第 N 步開始執行」——除錯時不用每次從頭跑。

### 6.3 即時畫面

- **M1**：每步結束後截圖，UI 顯示縮圖時間軸。
- **M2**：CDP `Page.startScreencast`，JPEG 影格經 WebSocket 串到 UI，接近即時畫面。

### 6.4 執行紀錄（`run.json`）

```jsonc
{
  "runId": "run_20260807_112034",
  "flowId": "flow_bls_state_wage",
  "flowVersion": 3,
  "variables": { "state": "California" },       // secret 變數以 "***" 記錄
  "status": "success",                          // success | failed | aborted
  "startedAt": "...", "finishedAt": "...", "durationMs": 18420,
  "steps": [
    {
      "stepId": "step_7", "type": "click", "status": "ok",
      "durationMs": 812,
      "selectorUsed": { "kind": "css", "value": "#report-actions > button.download" },
      "selectorDrifted": true,
      "screenshot": "screenshots/step_7.png"
    }
  ],
  "artifacts": [
    { "type": "pdf",      "path": "California_薪資報表.pdf", "bytes": 284117 },
    { "type": "download", "path": "raw_data.xlsx",           "bytes": 91233 }
  ],
  "errors": []
}
```

---

## 7. 技術選型

| 層 | 選擇 | 理由 |
|---|---|---|
| 語言 | TypeScript (Node.js 20+) | 前後端共用型別與 zod schema |
| 瀏覽器控制 | **Playwright**（Chromium） | 內建 role/text selector、auto-waiting、download 事件、`page.pdf()`；比 Puppeteer 更適合這個題目 |
| 後端 | Fastify + `ws` | 輕、快、WebSocket 整合單純 |
| 前端 | React 18 + Vite + Tailwind + dnd-kit | dnd-kit 做步驟拖曳排序 |
| 驗證 | zod | flow JSON 存檔前、API 進入點都驗一次 |
| 儲存 | 檔案系統（JSON） | 不需要資料庫；好備份、好進 git、好手改 |
| 密碼 | `keytar`（OS keychain），fallback 為 AES-256 加密檔 | 見 §9 |
| 打包 | `npm run dev` / `npm start`；日後可包 Electron | M4 再說 |

### 7.1 專案結構

```
/
├─ apps/
│  ├─ server/          Fastify + Playwright 執行引擎、錄製器
│  │  └─ src/
│  │     ├─ engine/    步驟執行器（每個 step type 一個 handler）
│  │     ├─ recorder/  錄製器（含注入腳本）
│  │     ├─ routes/    HTTP + WebSocket
│  │     └─ storage/   flow / run 讀寫
│  └─ web/             React UI
│     └─ src/
│        ├─ editor/    步驟清單、拖曳、步驟表單
│        ├─ runner/    執行畫面、日誌、即時畫面
│        └─ recorder/  錄製控制面板
├─ packages/
│  └─ shared/          型別 + zod schema（前後端共用）
├─ data/flows/         流程 JSON
└─ output/             產出檔案
```

---

## 8. API

### HTTP

| Method | Path | 說明 |
|---|---|---|
| `GET` | `/api/flows` | 列出流程 |
| `POST` | `/api/flows` | 建立 |
| `GET/PUT/DELETE` | `/api/flows/:id` | 讀取／更新／刪除 |
| `POST` | `/api/flows/:id/duplicate` | 複製 |
| `POST` | `/api/flows/:id/run` | 執行，body 可帶 `{ variables, startAtStep, headless }` → `{ runId }` |
| `GET` | `/api/runs?flowId=` | 執行歷史 |
| `GET` | `/api/runs/:runId` | 執行細節 |
| `POST` | `/api/runs/:runId/{pause,resume,stop,step}` | 執行控制 |
| `GET` | `/api/runs/:runId/artifacts` | 產出檔案清單 |
| `GET` | `/api/artifacts/*` | 下載產出檔案 |
| `POST` | `/api/recorder/start` | `{ startUrl }` → `{ sessionId }` |
| `POST` | `/api/recorder/:id/stop` | → `{ steps[] }` |

### WebSocket

- `/ws/runs/:runId` — 事件：`run:start` `step:start` `step:end` `log` `screenshot` `screencast:frame` `run:end` `run:paused`
- `/ws/recorder/:sessionId` — 事件：`step:recorded` `navigation` `download:detected`

---

## 9. 安全性

- 服務只綁 `127.0.0.1`，預設不對區網開放。
- 標記 `secret: true` 的變數：值存 OS keychain（`keytar`），**不寫進 flow JSON**、不寫進 `run.json`、不進日誌。
- 截圖／PDF 前，把 `type=password` 欄位的內容遮罩（`-webkit-text-security` 已是預設，但額外確保 value 不外洩到 DOM dump）。
- 錄製器產生的步驟若含密碼欄位，一律轉成 `{{變數}}`。
- 執行的網址不做限制，但 UI 在流程首次執行前顯示一次提醒：確認你有權限操作該網站。

---

## 10. 里程碑

### M1 — 能跑通一條真實流程（先做這個）
- Flow / Step / Target 資料模型與 zod schema
- 執行引擎 + §4.1 全部步驟類型（含 `download`、`printPdf`）
- 手動編輯 UI：新增／刪除／拖曳排序／停用步驟、步驟表單
- 執行畫面：步驟狀態、日誌、每步截圖、產出檔案清單與下載
- 暫停／續跑／中止／從第 N 步開始
- **驗收**：手寫一條「開網頁 → 填欄位 → 點搜尋 → 等結果 → 下載檔案 → 頁面存 PDF」的流程，一鍵跑完，檔案正確落地

### M2 — 錄製器
- 錄製視窗 + 注入腳本 + 候選選擇器產生
- 頁內錄製工具列（下載／存 PDF／等待／截圖 標記）
- 錄製結果匯入編輯器
- 選擇器 fallback 與漂移提示 UI
- 即時畫面串流（screencast）
- 新增 §4.2 步驟類型

### M3 — 參數化與批次
- `extract` / `setVariable` / `loop` / `if`
- CSV 批次執行（一個 CSV 一列跑一次）
- 排程（cron）與執行後通知

### M4 — 打磨
- 密碼保險庫（keychain）
- 流程匯入／匯出／版本比對
- 執行報告頁
- 打包成桌面 App（Electron 或 Tauri）

---

## 11. 主要風險

| 風險 | 對策 |
|---|---|
| 網站改版導致選擇器失效 | 多候選 fallback + 漂移警告 + 優先用 role/text 這類語意選擇器 |
| SPA 動態載入，元素還沒出現就點 | Playwright auto-waiting + 明確 `waitFor` 步驟 + 自動重試 |
| 內容在 iframe 裡 | Target 支援 `frame` 欄位；錄製器自動記錄 frame 路徑 |
| 需要登入且有 MFA | persistent context 保留登入狀態；`onError: pause` 讓你手動過一次驗證再續跑 |
| 下載是 JS/blob 觸發，沒有真的連結 | 用 Playwright 的 `download` 事件攔截，不依賴 `href` |
| 列印版面跟畫面不一樣 | `printPdf` 支援 `printBackground` 與 `@media print` 覆寫；必要時提供「先注入 CSS」選項 |
| 目標網站有速率限制 | `stepDelayMs` 節流；loop 支援每輪間隔 |

---

## 12. 待你確認

1. **第一條要跑通的流程是哪個網站？** M1 驗收需要一個真實案例。看 repo 名稱（FST-FSE-Geographic-Differencial／全美各州薪酬狀況），猜是 BLS 或某個薪資調查網站 —— 請給我確切網址與要做的操作，我照著它設計並驗證。
2. **輸出資料夾**預設 `<專案>/output/...`，還是要固定到你電腦上某個路徑（例如 `~/Downloads/webflow`）？
3. **UI 語言**：繁體中文介面，還是中英混排（技術欄位保留英文）？
4. **抓取表格存 CSV** 這個功能，你這次沒勾 —— 確定 M3 再做就好嗎？如果薪資資料最終是要進 Excel 分析，可能值得提前到 M1。
