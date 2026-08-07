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

只用在你有權限存取的網站。工具預設對每個步驟加入節流間隔，並且不會嘗試繞過任何存取控制。登入類流程由你自己提供帳密（見 §10 安全性）。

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
| `goBack` / `goForward` | — | 瀏覽器上一頁／下一頁（重複執行時常用，見 §5.4） |
| `sleep` | `ms` | 固定等待，最後手段 |

所有步驟另外支援 `runOnce: true`（批次執行時整批只跑一次，例如登入 —— 見 §5.2）。

### 4.2 第二階段（M2）

| type | 說明 |
|---|---|
| `loop` | 對一個清單重複執行一組子步驟，清單可從頁面上抓（見 §5.3） |
| `extract` | 抓取文字／屬性／整個表格，存進變數（供 `loop` 迭代）或輸出成 CSV |
| `setVariable` | 設變數（常數或從前一步結果） |
| `assert` | 斷言（元素可見／文字包含／數量等於），失敗就停或跳過該輪 |
| `hover` | 滑鼠移過去（給下拉選單） |
| `upload` | 上傳檔案到 `<input type=file>` |
| `switchTab` | 切換分頁（`index` 或 `urlMatch`），處理「點了開新視窗」 |

### 4.3 第三階段（M3）

| type | 說明 |
|---|---|
| `if` | 條件分支（元素存在與否） |
| `callFlow` | 呼叫另一條流程當子程序（共用登入流程之類） |

### 4.4 變數插值

任何字串欄位都可以寫 `{{變數名}}`：

```jsonc
{ "type": "fill",     "target": {...}, "value": "{{state}}" }
{ "type": "printPdf", "saveAs": "{{state}}_薪資報表.pdf" }
{ "type": "goto",     "url": "https://example.com/report?state={{state}}" }
```

內建變數：`{{run.id}}`、`{{run.startedAt}}`、`{{loop.index}}`、`{{loop.item}}`、`{{flow.name}}`。

---

## 5. 重複執行與參數化

「同樣的步驟跑很多次，但每次搜尋的文字不一樣」有**兩種**做法。它們解決的不是同一個問題，兩個都要做。

### 5.1 兩者的分工

| | **A. 批次執行**（Run Matrix） | **B. 迴圈步驟**（`loop`） |
|---|---|---|
| 概念 | 整條流程餵不同變數，跑 N 遍 | 流程**中間某一段**重複 N 遍 |
| 清單哪來 | 執行前給（貼清單／CSV） | 執行前給，**或執行中從頁面上抓** |
| 隔離性 | 每輪是獨立的 run，互不影響 | 同一個 run 之內 |
| 平行加速 | 支援（多個瀏覽器同時跑） | 不支援（同一個瀏覽器循序） |
| 單獨重跑失敗那幾筆 | 支援 | 不支援（要整個 run 重來） |
| 巢狀（州 × 年份） | CSV 預先展開成 N×M 列 | 原生支援巢狀 |
| 里程碑 | **M1** | **M2** |

一句話判斷：

> **清單你事先就知道 → 用批次。清單要當場從網頁上撈 → 用迴圈。**

以你的情境（50 個州名，事先知道）→ **批次執行**就夠了，而且比迴圈好用：可以平行跑、可以只重跑失敗的那幾州。

---

### 5.2 A. 批次執行（M1）

流程本身**完全不用改**，`fill` 步驟的值寫 `{{state}}` 就好：

```jsonc
{ "type": "fill", "target": {...}, "value": "{{state}}" }
{ "type": "printPdf", "saveAs": "{{state}}_薪資報表.pdf" }
```

執行時選「批次執行」，用三種方式之一給清單：

**① 貼一串文字**（最常用，一行一個值）
```
California
Texas
New York
```

**② 上傳 CSV**（多個變數時用，欄名 = 變數名）
```csv
state,year
California,2025
California,2026
Texas,2025
```

**③ 重跑上次失敗的**（從上次 batch.json 撈出失敗的列）

送出前 UI 會顯示**預覽表格**：會跑幾輪、每輪的變數值各是什麼。確認後才開跑。

#### 批次設定

```jsonc
{
  "concurrency": 1,                      // 同時開幾個瀏覽器。網站會擋就維持 1
  "browserReuse": "perBatch",            // perBatch(共用,保留登入,快) | perRun(每輪新開,乾淨)
  "continueOnRowError": true,            // 一列壞掉不擋其他列
  "delayBetweenRowsMs": 2000,            // 節流，避免被當成攻擊
  "stopAfterConsecutiveFailures": 3,     // 連續失敗就整批停下來
  "rowLabel": "{{state}}"                // 決定輸出子資料夾名與 UI 上的列名
}
```

`stopAfterConsecutiveFailures` 是個容易被忽略但很重要的設計：如果網站改版或你被鎖了，你不會想無腦跑完 50 輪失敗，也不想被對方 IP ban。

#### 輸出結構

每輪各自一個資料夾，不會互相覆蓋：

```
output/下載各州薪資報表/2026-08-07_112034/
├─ batch.json                     ← 每列的狀態總表
├─ California/
│  ├─ California_薪資報表.pdf
│  └─ run.json
├─ Texas/                         ← 這輪失敗了
│  ├─ run.json
│  └─ screenshots/step_4.png      ← 失敗當下的畫面，方便查為什麼
└─ New York/
   └─ New York_薪資報表.pdf
```

（`rowLabel` 會做檔名淨化：去掉 `/ \ : * ? " < > |`、去頭尾空白、超長截斷、空值退回 `row_1`。）

#### 「登入不想跑 50 次」

步驟多一個 `runOnce: true` 旗標，配合 `browserReuse: "perBatch"`：

```jsonc
{ "type": "goto",  "url": "https://example.com/login", "runOnce": true },
{ "type": "fill",  "value": "{{username}}",            "runOnce": true },
{ "type": "fill",  "value": "{{password}}",            "runOnce": true },
{ "type": "click", "label": "登入",                     "runOnce": true },
// ↑ 以上整批只跑一次

{ "type": "goto",  "url": "https://example.com/search" },   // ↓ 每輪都跑
{ "type": "fill",  "value": "{{state}}" },
{ "type": "click", "label": "搜尋" },
{ "type": "printPdf", "saveAs": "{{state}}_報表.pdf" }
```

UI 上就是步驟左側一個「① 只跑第一輪」的小標記。這比另外設計一個 setup/teardown 區段簡單，而且拖曳排序時行為直覺。

#### 批次執行畫面

一列一個狀態燈，可以個別點「重跑這一列」，或底部「重跑全部失敗的（3）」：

```
批次：下載各州薪資報表          17/50 完成 · 2 失敗 · 進行中
─────────────────────────────────────────────────────
✅ California      12.4s   1 個 PDF                    [看紀錄]
❌ Texas            8.1s   步驟 4「點搜尋」逾時         [重跑] [看紀錄]
✅ New York        11.9s   1 個 PDF                    [看紀錄]
⏳ Florida         執行中…
⚪ Illinois        等待中
─────────────────────────────────────────────────────
                                        [重跑全部失敗的 (2)]
```

---

### 5.3 B. 迴圈步驟（M2）

當**清單事先不知道**時用它 —— 例如「把下拉選單裡的每個選項都跑一遍」「搜尋結果有幾筆事先不知道，每筆都要下載」。

```jsonc
{
  "id": "step_5",
  "type": "loop",
  "label": "逐州下載",
  "over": {
    "source": "list",                     // list | variable | csv | extract
    "values": ["California", "Texas", "New York"]
  },
  "as": "state",                          // 迴圈變數名 → 子步驟用 {{state}}
  "maxIterations": 200,                   // 安全閥，防止抓到爆炸的清單
  "delayMs": 1000,
  "onIterationError": "continue",         // continue | stop | retry
  "steps": [ /* 子步驟，可再巢狀 loop */ ]
}
```

#### `over.source` 四種來源

| source | 用途 |
|---|---|
| `list` | 直接在 UI 上一行一個打進去 |
| `variable` | 用前面 `setVariable` / `extract` 得到的陣列 |
| `csv` | 讀本機 CSV，子步驟用 `{{row.欄名}}` |
| `extract` | **從頁面上抓** ← 這是批次做不到的 |

`extract` 來源的樣子 —— 把下拉選單所有選項抓出來當迭代清單：

```jsonc
"over": {
  "source": "extract",
  "target": { "primary": { "kind": "css", "value": "#state-select option" } },
  "field": "text",              // text | value | href | attr:data-id
  "skip": 1                     // 跳過第一個「請選擇…」
}
```

#### 迴圈內可用的變數

`{{state}}`（你在 `as` 命名的值）、`{{loop.index}}`（0 起算）、`{{loop.number}}`（1 起算）、`{{loop.total}}`、`{{loop.isFirst}}`、`{{loop.isLast}}`。巢狀時各層用自己的 `as` 名稱區分，`{{loop.*}}` 指最內層。

---

### 5.4 兩種做法都會踩到的三個坑

這三個是實務上最常出問題的地方，設計時直接處理掉：

#### ① 檔名沒帶變數 → 後面的蓋掉前面的

`saveAs: "報表.pdf"` 跑 50 輪，你只會拿到 1 個檔案。對策有三層：

1. **編輯器 lint**：`saveAs` 在迴圈／批次中若不含任何變數，欄位旁顯示黃色警告「這個檔名每輪都一樣，後面的會覆蓋前面的」，並提供一鍵改成 `{{state}}_報表.pdf`。
2. **引擎預設不覆寫**：`onFileExists` 預設 `"suffix"`（自動變 `報表_2.pdf`），而不是 `"overwrite"`。寧可多檔案，不要默默丟資料。
3. 批次模式下每輪本來就在**各自的子資料夾**，天然隔離。

#### ② 第二輪從哪裡開始

跑完第一輪，瀏覽器停在「結果頁」，不是「搜尋頁」。第二輪直接填搜尋框會失敗。

- **批次模式**：`browserReuse: "perRun"` 每輪重開最乾淨；用 `perBatch` 的話，讓流程第一個非 `runOnce` 的步驟是 `goto` 搜尋頁。
- **迴圈模式**：迴圈的**第一個子步驟**放 `goto` 回搜尋頁，或用新增的 `goBack` 步驟（`history.back()`）。

錄製器產出迴圈時會自動在開頭補這一步，並在 UI 提示原因。

#### ③ 有的值查得到、有的查不到

搜尋某個州沒有結果，`waitFor` 會逾時，整批停掉。對策：

- 該步驟設 `continueOnError: true`，或
- 加一個 `assert` 步驟（M2）檢查「結果數量 > 0」，失敗就跳過這輪 —— 批次模式下這一列標記為「跳過」而非「失敗」，不會觸發 `stopAfterConsecutiveFailures`。

---

## 6. 錄製器

### 6.1 運作方式

1. 你按「開始錄製」，填起始網址。
2. 後端用 Playwright 開一個**有頭**的 Chromium（persistent context，登入狀態會留著，下次錄製不用重登）。
3. 用 `addInitScript` 在每個 frame 注入錄製腳本，用 capture phase 攔 `click` / `input` / `change` / `keydown`。
4. 每次事件在瀏覽器端就地計算**候選選擇器**（role+名稱 → testid → label/placeholder → 文字 → 穩定 CSS 路徑 → XPath），透過 `exposeBinding` 回傳後端。
5. 頁面上浮一條錄製工具列，按鈕：`⏸ 暫停` `⬇ 這裡要下載` `🖨 這裡存 PDF` `⏱ 插入等待` `📸 截圖` `⏹ 結束`。
6. 結束後產生步驟清單，直接載入編輯器。

### 6.2 錄製時的自動處理

- 連續打字合併成**一個** `fill` 步驟（debounce 500ms），不會變成一堆 keypress。
- 導航（換頁）自動插入 `waitFor: navigation`。
- 偵測到瀏覽器 download 事件，自動變成 `download` 步驟。
- 密碼欄位（`type=password`）的值**不寫進 JSON**，改成 `{{password}}` 並自動建立一個 secret 變數。

---

## 7. 執行引擎

### 7.1 流程

```
建立 run → 開瀏覽器 → for 每個 enabled 步驟：
    解析變數插值
    解析 target（primary → fallbacks 依序）
    執行動作（含 retry）
    記錄：耗時、用了哪個選擇器、成功/失敗、步驟後截圖
    推送事件到 UI (WebSocket)
→ 收尾：寫 run.json、關瀏覽器（失敗時可留著）
```

### 7.2 執行控制

- **暫停 / 續跑 / 中止 / 單步**。
- `onError: pause` 時，失敗會停在原地並保留瀏覽器，你可以手動在瀏覽器裡處理（例如過一次登入），再按續跑。這對第一次除錯非常實用。
- 「從第 N 步開始執行」——除錯時不用每次從頭跑。

### 7.3 即時畫面

- **M1**：每步結束後截圖，UI 顯示縮圖時間軸。
- **M2**：CDP `Page.startScreencast`，JPEG 影格經 WebSocket 串到 UI，接近即時畫面。

### 7.4 執行紀錄（`run.json`）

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

## 8. 技術選型

| 層 | 選擇 | 理由 |
|---|---|---|
| 語言 | TypeScript (Node.js 20+) | 前後端共用型別與 zod schema |
| 瀏覽器控制 | **Playwright**（Chromium） | 內建 role/text selector、auto-waiting、download 事件、`page.pdf()`；比 Puppeteer 更適合這個題目 |
| 後端 | Fastify + `ws` | 輕、快、WebSocket 整合單純 |
| 前端 | React 18 + Vite + Tailwind + dnd-kit | dnd-kit 做步驟拖曳排序 |
| 驗證 | zod | flow JSON 存檔前、API 進入點都驗一次 |
| 儲存 | 檔案系統（JSON） | 不需要資料庫；好備份、好進 git、好手改 |
| 密碼 | `keytar`（OS keychain），fallback 為 AES-256 加密檔 | 見 §10 |
| 打包 | `npm run dev` / `npm start`；日後可包 Electron | M4 再說 |

### 8.1 專案結構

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

## 9. API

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

## 10. 安全性

- 服務只綁 `127.0.0.1`，預設不對區網開放。
- 標記 `secret: true` 的變數：值存 OS keychain（`keytar`），**不寫進 flow JSON**、不寫進 `run.json`、不進日誌。
- 截圖／PDF 前，把 `type=password` 欄位的內容遮罩（`-webkit-text-security` 已是預設，但額外確保 value 不外洩到 DOM dump）。
- 錄製器產生的步驟若含密碼欄位，一律轉成 `{{變數}}`。
- 執行的網址不做限制，但 UI 在流程首次執行前顯示一次提醒：確認你有權限操作該網站。

---

## 11. 里程碑

### M1 — 能跑通一條真實流程，而且能跑很多遍（先做這個）
- Flow / Step / Target 資料模型與 zod schema
- 執行引擎 + §4.1 全部步驟類型（含 `download`、`printPdf`）
- 變數插值 + **批次執行**（貼清單／CSV／重跑失敗的、`runOnce`、每輪獨立輸出資料夾）
- 手動編輯 UI：新增／刪除／拖曳排序／停用步驟、步驟表單、檔名 lint
- 執行畫面：步驟狀態、日誌、每步截圖、產出檔案清單與下載；批次進度列表
- 暫停／續跑／中止／從第 N 步開始
- **驗收**：手寫一條「開網頁 → 填欄位 → 點搜尋 → 等結果 → 下載檔案 → 頁面存 PDF」的流程，貼上 5 個不同搜尋詞一鍵跑完，5 份檔案分別落在自己的資料夾裡；故意讓其中一個查不到，確認其他 4 個不受影響且能單獨重跑那 1 個

### M2 — 錄製器與迴圈
- 錄製視窗 + 注入腳本 + 候選選擇器產生
- 頁內錄製工具列（下載／存 PDF／等待／截圖 標記）
- 錄製結果匯入編輯器
- 選擇器 fallback 與漂移提示 UI
- 即時畫面串流（screencast）
- **`loop` 步驟**（含 `extract` 來源、巢狀、子步驟縮排 UI）+ §4.2 其餘步驟類型

### M3 — 進階流程控制
- `if` 條件分支、`callFlow` 子流程
- 表格擷取輸出 CSV
- 排程（cron）與執行後通知

### M4 — 打磨
- 密碼保險庫（keychain）
- 流程匯入／匯出／版本比對
- 執行報告頁
- 打包成桌面 App（Electron 或 Tauri）

---

## 12. 主要風險

| 風險 | 對策 |
|---|---|
| 網站改版導致選擇器失效 | 多候選 fallback + 漂移警告 + 優先用 role/text 這類語意選擇器 |
| SPA 動態載入，元素還沒出現就點 | Playwright auto-waiting + 明確 `waitFor` 步驟 + 自動重試 |
| 內容在 iframe 裡 | Target 支援 `frame` 欄位；錄製器自動記錄 frame 路徑 |
| 需要登入且有 MFA | persistent context 保留登入狀態；`onError: pause` 讓你手動過一次驗證再續跑 |
| 下載是 JS/blob 觸發，沒有真的連結 | 用 Playwright 的 `download` 事件攔截，不依賴 `href` |
| 列印版面跟畫面不一樣 | `printPdf` 支援 `printBackground` 與 `@media print` 覆寫；必要時提供「先注入 CSS」選項 |
| 目標網站有速率限制 | `stepDelayMs` 節流；批次 `delayBetweenRowsMs` 與 `concurrency: 1` 預設保守 |
| 重複執行時檔名相同互相覆蓋 | 編輯器 lint 警告 + `onFileExists: "suffix"` 預設不覆寫 + 批次每輪獨立資料夾（§5.4） |
| 跑到一半整批壞掉（網站改版／被鎖） | `stopAfterConsecutiveFailures` 連續失敗即停；失敗的列可事後單獨重跑 |

---

## 13. 待你確認

1. **第一條要跑通的流程是哪個網站？** M1 驗收需要一個真實案例。看 repo 名稱（FST-FSE-Geographic-Differencial／全美各州薪酬狀況），猜是 BLS 或某個薪資調查網站 —— 請給我確切網址與要做的操作，我照著它設計並驗證。
2. **輸出資料夾**預設 `<專案>/output/...`，還是要固定到你電腦上某個路徑（例如 `~/Downloads/webflow`）？
3. **UI 語言**：繁體中文介面，還是中英混排（技術欄位保留英文）？
4. **抓取表格存 CSV** 這個功能，你這次沒勾 —— 確定 M3 再做就好嗎？如果薪資資料最終是要進 Excel 分析，可能值得提前到 M1。
5. **批次的清單大概多長？** 幾十筆（50 州）跟幾千筆的 UI 與執行策略不太一樣：前者一次跑完、進度列表全部展開就好；後者需要分頁、斷點續跑、把 `concurrency` 調高。
6. **要不要平行？** 預設 `concurrency: 1`（最安全，也最不容易被目標網站擋）。如果 50 州要跑很久而該網站不介意，可以開到 3～4。建議先用 1 跑通再說。
