# Core Rules

本 Vault 為 **LLM Wiki 知識管理系統**：AI 提煉原始筆記（剪藏、學習、工作）進 `wiki/` 知識層，原始資料保持唯讀。

## 🛠 工具與協作
- **筆記操作優先序**：`obsidian-cli` (Skill) ➔ `mcpvault` (Obsidian MCP 備選) ➔ 檔案直接讀寫。
- **Wiki 操作**：觸發關鍵字時**優先調用** `/llm-wiki` skill（詳見 `.claude/skills/llm-wiki/SKILL.md`）。
- **Git**：禁止主動執行 commit/push/reset 等破壞性操作，除非明確要求。
- **Skills**：新增功能前先檢查 `.claude/skills/` 避免重複。
- **跨助理同步**：MUSE / DEUT / ORCA 共用的現況板不放本 vault（public repo），放在 private repo `hsjinde/agent-sync` 的 `STATE.md`，規則見同 repo 的 `PROTOCOL.md`。

## 📁 目錄與知識架構
- `wiki/`：AI 維護的知識層（concepts/、entities/、queries/）。操作前必讀 `wiki/index.md`，操作後記錄至 `wiki/log.md`。
- **唯讀原始區**：`Clippings/`（網頁剪藏、對話紀錄）、`工作專案/`、`個人學習/`、`好工具推薦/`、`日常/` 等。AI 應提煉這些內容進 `wiki/`，而非直接大改原始檔。
- `學習紀錄/`：由學伴（Orca bot）維護的學習進度月檔（`YYYY-MM 學習紀錄.md`），記錄每日進度與週回顧。學伴可直接編輯；其他 AI 不要改動。
- **`個人學習/多益/` 是 TOEIC-Flow 題庫來源**：題目 id 由檔案路徑產生，改名或搬移會讓網站的錯題本與 SRS 紀錄失效，任何 AI 都不得改名或搬移其中檔案與資料夾。

## 🔑 LLM Wiki 觸發關鍵字
當使用者提及以下關鍵字時，**立即調用 `/llm-wiki` skill**：
- **Ingest / 消化 / 整理進 wiki**：將原始筆記提煉進知識庫
- **查詢 / query / 搜尋知識**：從 wiki 知識庫檢索、回答問題
- **健康檢查 / lint wiki**：檢查 wiki 結構問題
- **存對話 / 保存討論**：將 AI 對話存為 Clippings/Conversations/

## ⚙️ Wiki 運作紀律（源自 LLM Wiki 社群實踐）
- **Lint 節奏**：每 ingest 約 10 次或每月至少一次健康檢查（孤立頁／斷鏈／矛盾／過時）。
- **Query 歸檔**：有價值的查詢答案，依 `/llm-wiki` Query 工作流歸檔到 `wiki/queries/`，避免知識流失。
- **模型選擇**：wiki 查詢優先用長上下文模型（餵完整 wiki context），而非 chunked RAG——切塊會破壞跨頁推理。

## ✍️ 寫作與格式規範
- **極致精簡**：繁體中文回覆。短段落、精簡條列，不講廢話、不主動補充未要求的背景說明。
- **語法**：相容 Obsidian 格式。內部連結用 `[[Wikilinks]]`，外部用標準 `[Link](URL)`。
- **內容提煉**：重點在於「提煉、重組、連結知識」，而非單純美化排版或翻譯。
- **檔案操作**：優先編輯既有檔案，不建立無意義的 README 或臨時檔。

## 🛡️ 互動與安全
- **防呆確認**：需求不明確時，**先問 1 個關鍵問題**，絕不自行大量假設。
- **隱私安全**：不保存、不上傳、不擴散敏感個資與憑證。