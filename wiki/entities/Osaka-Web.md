---
title: 大阪旅券 OSAKA TRIP（Osaka-web）
tags: [專案, React, Cloudflare, Jamstack, 設計系統, 離線]
updated: 2026-12-02
source_count: 2
---

# 大阪旅券 OSAKA TRIP — 離線可用的和風旅遊儀表板

[[Ethan]] 的 Jamstack 旅遊儀表板（`osaka.19980803.xyz`，另有 GitHub Pages 備援雙部署）。以 [[Osaka-Vault]] 的 [[Obsidian]] Markdown 為單一資料來源，CI 建置成靜態站；收藏與待辦狀態走 Cloudflare D1，斷線退回 `localStorage`、連線後補送。

## 為什麼做

多人家族旅行的三個實際痛點：資訊散落在 LINE 群組與各自筆記、海外弱網環境要載入快甚至離線可看、跨裝置多人協同但不能讓隨手瀏覽的訪客改到主清單。

**為什麼選 SSG 而不是 SSR**：使用情境反過來決定了架構。這是站在街頭、單手拿手機、網路時好時壞時用的東西——SSR 每次都要等伺服器回應，弱網下就是白畫面；SSG 直接從 CDN 拿靜態檔。需要即時的只有「誰勾了哪個待辦」，那部分才走 Worker + D1。**內容靜態、狀態動態**，界線劃在這裡。

## 技術棧

React 18 + TypeScript + Vite + Tailwind CSS ｜ Cloudflare Worker（Hono）+ D1 ｜ Zod ｜ GitHub Actions ｜ Vitest + Playwright

## 四個工程決策

### 1. 「御朱印帳」設計系統

北極星意象落成四條可執行規則：字體雙軌（標題襯線 `Shippori Mincho`、正文 `Noto Sans TC`）；**One Seal Rule**——朱印紅 `#B23A1E` 是唯一主色，填色面積硬性 ≤10%，只給主行動、當前分頁與重要警示；**No-Grey Rule** 改用墨色 `#29231A` 與暖茶梯度配 1.8% 紙紋；狀態動畫（`stampIn`／`heartPop`／`sealPulse`）全部支援 `prefers-reduced-motion` 降級。

### 2. 離線韌性與讀寫分離

訪客免密碼即可讀 D1 的最新同步狀態，寫入需 Bearer Token。連線中斷時狀態先落 `localStorage`，恢復後自動補送。

### 3. Zod 當建置期守門員

資料源是人手寫的 Markdown，格式一定有人寫錯。`scripts/build-data.ts` 建置時解析 Frontmatter 與正文，不符 schema（日期非 `YYYY-MM-DD`、缺必填欄位）就讓 CI 拋錯並指出行號——格式錯誤進不到生產環境。

### 4. 行程結構的 GitHub API 回寫

前端調整每日行程結構時，Worker 透過 GitHub REST API 以 Base64 + SHA 防衝突機制置換 Markdown 區段（`spliceItinerary`）並 commit 回儲存庫，自動觸發重新部署。與 [[my-note-web]] 的 Contents API 樂觀鎖是同一套「網頁改動要安全寫回 Git」的思路。行程的真值永遠留在 Markdown 裡，網頁只是比較好用的編輯器——就算網站整個掛掉，行程在 Obsidian 裡還看得到。

## 實際使用後的補強（2026-09）

出發前排行程那幾天，這條回寫管線成了主要編輯路徑（約 20 筆 commit），也暴露出兩個缺口：

- **提交失敗時說得出原因**：原本只會看到 `Failed to fetch` 或 `502`，分不出是該重新登入、網路不通，還是 Worker 的 GitHub token 過期。改由 Worker 分類回傳（`github-auth`／`github-missing`／`github`），前端翻成中文並加上 20 秒逾時；驗證錯誤會指出是第幾天第幾個時段，並直接跳過去。
- **每列行程附 Google 地圖連結**：對得到 vault 實體的，就用實體名稱加區域搜尋，避免搜到同名的另一家分店；交通和只剩動作的住宿時段（退房、寄放行李）刻意不掛，因為沒有地點可搜。

## 品質

2026-08-25 實跑：36 個 Vitest 測試檔、188 個測試，涵蓋 Markdown 剖析、store 狀態轉換、Hono 路由、Bearer 權限與 D1 SQL。正文對比 ≥4.5:1（WCAG AA），觸控目標 ≥36–44px。設計與產品規範獨立寫在 `DESIGN.md` / `PRODUCT.md`。

## 相關

- [[Ethan]] — 作者
- [[Osaka-Vault]] — 本站的資料來源知識庫
- [[my-note-web]] — 同樣把 Obsidian 當資料來源、狀態走 Cloudflare 的姊妹專案
- [[wiki/entities/CORE-PULSE|CORE-PULSE]] — [[Ethan]] 的另一套自建設計系統（Terminal Editorial）
- [[設計系統實踐]] — 「和風手帳」是其中一套

## 來源

- [[工作專案/作品集/Osaka_Web_Portfolio_Presentation|大阪旅券 OSAKA TRIP 作品集簡報]]（2026-08-25 改版：SSG 取捨、實跑測試數）
- [[2026-09 工作紀錄]]（實際使用後的錯誤分類與地圖連結）
