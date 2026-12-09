---
title: my-note-web
tags: [專案, Cloudflare, Workers, RAG, Obsidian, Edge]
updated: 2026-12-02
source_count: 3
---

# my-note-web — Obsidian Vault 的 Edge 閱讀平台

[[Ethan]] 把本 vault 接上公開網頁的專案（`note.19980803.xyz`）：Cloudflare Workers + Hono 提供閱讀與檢索，GitHub Webhook 做增量同步，網頁編輯經 Contents API 樂觀鎖回寫。**這是 [[Quartz-閱讀網站]] 那份規劃的實際落地版本**——最後沒用 Quartz + GitHub Pages，改走 Workers 自建。

## 技術棧

| 層 | 技術 |
|---|---|
| 邊緣 | Cloudflare Workers、Hono、KV（分片）、Workers AI（`@cf/meta/llama-3-8b-instruct`） |
| 前端 | React 18 + Vite + TypeScript、Vanilla CSS（自建「書房紙頁」設計系統）、30 行自寫 Hash Router、markdown-it + 自訂 Wikilink plugin |
| 資料管線 | GitHub Webhook 增量同步、Cron Trigger 每小時 tree 對帳、Contents API 樂觀鎖回寫、Gzip Tarball 串流全量同步 |
| 品質 | Vitest 15 檔 83 測試、TypeScript strict |

## 四個關鍵設計決策

### 1. Sharded KV：把全站導覽壓成一次讀取

KV 按讀寫次數計費，一篇一 key 會讓「畫目錄樹」變成一次 `list()` 加數百次 `get()`。改成兩層：`shard:<頂層資料夾>` 把同一頂層目錄的所有筆記併成單一 JSON（`Record<path, {content, sha}>`），`meta:index` 只放標題／標籤／摘要／wikilink 引用關係。效果是首頁一次 KV 讀取拿到全站導航結構（2026-08-25：284 篇公開筆記，另有 45 篇私有 `wiki/`），邊緣 API `<50ms`。

作品集簡報當時就寫明了代價：單一 shard 會隨資料夾成長，總有一天要再切一層，「`個人學習/` 現在 261 篇，還撐得住」。**七週後，正是這一包先撞上資源上限。**

> **2026-10 修正**：讀單篇筆記原本也走 shard，要把整個資料夾全文 parse 一次；`個人學習` 那包大到撞上免費方案上限（10ms CPU／128MB），超過一半筆記回 503（`1102`）。導覽仍用 shard，單篇改讀新增的 `note:<path>` key，詳見下方〈維運演進〉。

### 2. 雙管線同步：Webhook 增量 + Tarball 災難復原

增量走 `X-Hub-Signature-256` HMAC 驗簽後只抓 push payload 的 `added`/`modified`/`removed`，push 到上線 3 秒內；全量（首次部署或索引遺失）不打上千次 File API，而是抓 repo gzip tarball 在 Worker 記憶體串流解壓後批次寫入。

> **2026-09 修正**：只信任 push payload 正是後來事故的根因——webhook 漏送一次就永久缺。現在 webhook 只是快速路徑，每小時再用 tree 對帳補回，詳見下方〈維運演進〉。

### 3. 零 Embedding 的 RAG

語料只有數百篇，養 Vector DB 不划算。改用全記憶體兩階段計分：中文 Bigram、英數 token 切分 → Stage 1 掃 `meta:index`（標題 ×3、標籤 ×2）取 Top 10 → Stage 2 載入 shard 全文計頻率與鄰近度取 Top 4 → 連同來源路徑注入 system prompt。**失效條件寫明了**：語料再大一個數量級，關鍵字計分就贏不了語意檢索，那時才該換 Vector DB。同一個「先判斷規模再決定要不要上向量庫」的立場見 [[RAG-vs-LLM-Wiki]]。

### 4. 公開／私有硬邊界

`PUBLIC_FOLDERS` 白名單（`個人學習/`、`好工具推薦/`、`工作專案/`、`靈感/`）之外的頂層目錄不進 `publicIndex()`；`wiki/` 照樣同步進 KV 但標記 `NoteMeta.private = true` 被硬性過濾，只有通過 HMAC session 驗證的登入者呼叫 `/api/ask` 時 RAG 才能檢索到它。白名單而非黑名單的理由與 [[Quartz-閱讀網站]] 當初的決策一致。這條邊界由 `tests/routes-public.test.ts` 盯著，而不是靠作者記得「不要放錯資料夾」。

## 另外兩個取捨

- **讓使用者看到衝突，不自動 merge**：網頁編輯時帶回 blob SHA，提交時附上；SHA 對不上 GitHub 回 `409`，前端提示衝突、不硬蓋。自動 merge 出錯的話，往往三天後才發現筆記被吃掉。寫入成功後 Worker 立刻更新 shard 與索引，不等下一次 webhook。
- **前端不裝 React Router、Tailwind**：路由只有三種形態，30 行 hash router 就解決，型別也更好控；樣式用 CSS 變數做亮暗切換，裝 Tailwind 反而要跟它的預設值打架。不是反對這些工具，是這個專案的規模剛好落在「自己寫比較划算」的那一側。

測試用 `mockKV()` 模擬 KV、不依賴 Wrangler，15 檔 83 個測試 1.2 秒跑完——「跑一次要三分鐘的測試，我自己也不會跑」。

## 維運演進（2026-09～10）

### 同步事故：webhook 在跑，內容卻凍結三個月（9/9）

發現時 284 篇公開筆記只有 112 篇正確：117 篇缺漏、55 篇停在 6 月、1 篇已刪未清。根因有兩層：`incrementalSync` 只信任 push payload，漏送一次就永久漏掉；而 webhook 失效（設定被刪、secret 改掉）不會有任何警訊。修法：

- **`reconcileSync` 以 tree 對帳**：用 tree API 的完整 blob sha 清單比對，只抓有差異的、移除已不存在的。
- **護欄**：單次抓取上限 40 檔（Workers subrequest 限制），其餘回報 pending；tree 被截斷就拋錯，避免拿半套清單誤刪；webhook 只認目標分支；新增 `POST /api/reconcile` 分批補齊。
- **Cron Trigger 每小時對帳**：webhook 正常時幾秒更新，死掉時最多落後一小時且會自己恢復。

這次和 [[Postfix-Manager]] 的 fail2ban 盲區是同一類問題，抽象後的法則見 [[靜默失效與對帳]]。

### 「最近編輯」排序原本沒有作用（9/9）

排序用的是 frontmatter 的 `date`，但 284 篇只有 18 篇有寫。新增 `updatedAt`，和 `date`（建立日期）語意分開，由對帳（sha 變化時）與三條網頁寫入路徑維護。兩個細節：fullSync 整批重寫時要沿用 sha 沒變的筆記的 `updatedAt`，否則跑一次同步就會把全站時間重設成今天；舊筆記的真實時間只有 commits API 拿得到，交給排程分批回填（約 9 小時補完 329 筆）。

### 讀取路徑撞上 Worker 資源上限（10/16）

見上方 Sharded KV 的修正說明。修法刻意**用加法**：新增一篇一個的 `note:<path>` key，讀不到才退回 shard 並順手補寫，搬遷期間不會有讀不到的筆記；同步與索引邏輯不動，所有寫入路徑同步更新 `note:` key。舊資料由每小時排程分批搬遷（截至 11/3 抽樣 12 篇都回 200，搬遷是否跑完未確認）。

### 程式碼區塊可讀性（10/16）

highlight.js 只註冊 vault 用到的 15 種語言；沒標語言的區塊走自動偵測，門檻用站上 40 個真實區塊量過、定在 6 分——寧可不上色，也不把說明文字上色成程式碼。代價是 JS gzip 多 27 kB，之後可改成文章頁 lazy-load。

## 相關

- [[Ethan]] — 作者
- [[Quartz-閱讀網站]] — 本專案的前身規劃（Quartz + GitHub Pages，已被此專案取代）
- [[Obsidian]] — 內容來源平台
- [[LLM-Wiki]]、[[RAG-vs-LLM-Wiki]] — 站內問答的知識層與檢索取捨
- [[wiki/entities/CORE-PULSE|CORE-PULSE]]、[[Osaka-Web]]、[[Osaka-Vault]] — [[Ethan]] 的其他 Cloudflare 專案
- [[設計系統實踐]] — 「書房紙頁」是其中一套
- [[靜默失效與對帳]] — 9 月同步事故的抽象教訓

## 來源

- [[工作專案/作品集/My_Note_Web_Portfolio_Presentation|my-note-web 作品集簡報]]（2026-08-25 改版：為什麼做、實跑數字、面試問答）
- [[2026-09 工作紀錄]]（同步事故、tree 對帳、`updatedAt`）
- [[2026-10 工作紀錄]]（`note:` key 修 503、語法上色）
