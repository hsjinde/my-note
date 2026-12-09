---
title: CORE PULSE
tags: [專案, SRE, AI, 前端, Cloudflare, LLM-Wiki]
updated: 2026-12-02
source_count: 4
---

# CORE PULSE — SRE / AI 系統個人品牌平台

[[Ethan]] 的個人品牌與技術展示網站（`19980803.xyz`，備援 `core-pulse.pages.dev`）。網站本身即作品：架構、測試紀律與設計選擇都攤在生產環境上。以站內一份 LLM Wiki 為知識來源提供 AI 問答，是 [[LLM-Wiki]] 概念的一個對外應用。

> **狀態演進**：早期版本是「右下角 SVG 企鵝浮動 widget」形式的吉祥物聊天窗；該浮動 widget 已於 2026-07-18 移除，現況是獨立的 `/ask` 全頁問答。網址也由 `core-pulse.19980803.xyz` 收斂為主網域 `19980803.xyz`。（見 [[2026-08 工作紀錄]]）

## 站點結構

- **首頁 Hero**：Terminal Editorial 灰階深色畫布，髮絲線框 + JetBrains Mono。
- **滾動專案看板**：近三個月工作紀錄（自 vault 日誌手動精選並脫敏），每專案有 CSS 色標、可過濾，對比通過 WCAG 3:1。資料在 `src/content/worklog.ts`，**刻意手工摘錄、不自動同步**：AI CRS 依看板規定不收錄，尚未修好的問題也不上站；最新三個月各一欄，更早的收進 archive。
- **`/telemetry` WebGL 訊號分析器**：Three.js GPU shader 干涉場加上示波器 HUD。**它不是監控儀表板**——沒有接監控後端、沒有真實服務指標，詳見下方〈`/telemetry` 的定位〉。
- **`/ask` AI 職涯知識庫**：Edge Function 串 OpenAI 相容端點、SSE 打字機輸出；知識來源 `src/content/wiki/*.md` 建置時打包進邊緣端，非 `public` 標籤會被過濾。

## 為什麼做

[[Ethan]] 想往 SRE 走，但「我懂可觀測性、我在意工程紀律」用說的跟證明出來是兩回事，所以這個站的定位是作品本身，而不只是作品集頁面。作者給自己定了三個約束：不用罐頭模板；每加一個依賴都要講得出理由；規範要能被機器擋下來——README 裡寫「重視無障礙」沒有效力，寫成 CI 測試才有。

## 技術棧

| 層 | 技術 |
|---|---|
| 前端 | React 19 + Vite 5 + TypeScript、React Router v7 |
| 邊緣 | Cloudflare Pages Functions（`functions/api/`）+ D1（限流表） |
| LLM | OpenAI 相容端點、SSE 串流 |
| 測試 | Vitest 單元 + Playwright E2E（`@axe-core/playwright`） |

## 關鍵設計決策

- **雙運行時、單一儲存庫**：前端編譯成靜態資產走 CDN，動態 API 限縮在 Pages Functions。
- **建置期預編譯 Wiki**（`scripts/gen-wiki.cjs`）：Wrangler（esbuild）不支援 Vite 的 `?raw` 匯入，故把 `src/content/wiki/*.md` 轉成 `_wiki-gen.ts` 字串常量，Edge 端載入知識庫的運行時開銷為零。
- **不記 IP 的限流**：`/api/chat` 取 `IP + RATE_LIMIT_SALT` 的 SHA-256，只把雜湊寫進 D1 做每日計數 + CORS 白名單。防濫用但不記錄訪客真實 IP。
- **測試即契約**：無障礙焦點環（全站 `2px :focus-visible` outline，axe 掃描）、SEO sitemap 同步（`App.tsx` 每個 `<Route>` 都必須在 `sitemap.xml` 找到對應 `<url>`，否則 build fail）、CSP 主題載入。2026-08-25 實跑：16 個 Vitest 測試檔、80 個測試，另有 6 支 Playwright E2E。測試名稱刻意寫成完整的中文句子，因為半年後回來看，測試名稱是唯一還沒過期的文件。

## `/telemetry` 的定位：訊號分析器，不是監控儀表板

這頁最容易被誤讀，作品集簡報在 2026-08-25 改版時特別把它講清楚：

- **讀數的真假**：FPS 是瀏覽器真實的 rAF 幀率；相位與頻率是同一支時鐘算出的合成訊號；左下 syslog 是照真實基礎設施寫的**模擬**事件流。把裝飾動畫寫成 live production metrics，開 DevTools 就穿幫。
- **它證明的是前端效能工程**：整包 WebGL 封在 lazy route（`Telemetry` chunk 550KB／gzip 142KB），首頁 chunk 459KB 完全不會載到；元件卸載時主動釋放 Geometry、Material 與 WebGLRenderer；`prefers-reduced-motion` 會停掉高頻渲染；用 `data-theme="dark"` 釘死深色，因為磷光綠在白底只有 1.9:1 對比。
- **知情的取捨**：`Telemetry` chunk 超過 Vite 500KB 警告線。它是 lazy route、不影響首頁，再切一刀只是把同一包 Three.js 拆成兩次請求；真要改，該換更輕的 WebGL 封裝。
- **站上真正在量的可觀測性**：Footer 的健康燈打 `/api/health`、`PerformanceObserver` 即時量 LCP、Build Time 由 Vite `define` 在打包時注入。

## 維運紀錄：`/ask` 被上游改壞（2026-10-12）

- **症狀**：`/ask` 回 `upstream_error:400`，上游實際回的是 `model_not_found`——代理端下架了原本寫死的模型。**我方沒有任何變動。**
- **修法**：換成可用的預設模型，config endpoint 改引用同一個常數，不再兩處各寫一份。
- **補觀測**：上游回非 2xx 時把 response body 寫進 Workers log，回給 client 的錯誤仍只帶狀態碼，不洩漏上游內容（附 1 個測試案例）。這次是在 400 之後靠猜才找到 body。
- **連工具一起修**：`scripts/` 裡修環境用的腳本若還留著舊模型名，下次跑一遍就會把壞值寫回 prod。

同類問題的整理見 [[靜默失效與對帳]]。

## Terminal Editorial 設計系統

近黑灰階畫布 + JetBrains Mono 等寬字體，「色彩即訊號」——只有實時數據、狀態燈或錯誤回饋才用得上顏色（SRE 看儀表板的習慣）。刻意不用漸層與玻璃擬態模板。與 [[Ethan]] 另一套設計系統（[[Osaka-Web]] 的和風御朱印帳）形成對照。

## 相關

- [[Ethan]] — 網站主人
- [[LLM-Wiki]] — `/ask` 回答的知識來源模式
- [[設計系統實踐]] — Terminal Editorial 是其中一套
- [[靜默失效與對帳]] — `/ask` 上游下架模型是案例之一
- [[my-note-web]]、[[Osaka-Web]]、[[Osaka-Vault]]、[[Postfix-Manager]] — [[Ethan]] 的其他專案

## 來源

- [[工作專案/CORE-PULSE-AI吉祥物對話系統]]（早期系統架構與部署）
- [[工作專案/作品集/CORE_PULSE_Portfolio_Presentation|CORE PULSE 作品集簡報]]（2026-08-25 改版：`/telemetry` 重新定位、為什麼做、實跑數字與 bundle 大小）
- [[2026-10 工作紀錄]]（`/ask` 上游下架模型的修復）
- [[2026-11 工作紀錄]]（看板回寫與手工摘錄的取捨）
