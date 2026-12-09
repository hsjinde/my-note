---
title: Ethan
tags: [人物, SRE, AI, 個人]
updated: 2026-12-02
source_count: 2
---

# Ethan

SRE 工程師與 AI 系統開發者。致力於 RNN 查詢優化研究與高可用架構設計。

## 技術棧

| 領域 | 技術 |
|---|---|
| 語言 | React, TypeScript, Python, Go |
| 容器與編排 | Docker, Kubernetes |
| IaC | Terraform |
| 觀測性 | Prometheus, Grafana |
| 資料庫 | PostgreSQL, Redis |
| Proxy/CDN | Nginx, Cloudflare |

> [!warning] 上表與 2026-08 的誠實聲明不一致
> 上表與下方〈專案〉、〈系統指標〉取自 2026-05 的自我介紹剪藏。2026-08-25 的 [[工作專案/作品集/作品集總覽|作品集總覽]] 明確寫了**沒碰過 Kubernetes、沒碰過 Prometheus／Grafana、沒有正式 on-call 經驗**——兩者衝突時以較新的誠實聲明為準。見下方〈能力邊界〉。

## 能力邊界（2026-08 誠實聲明）

作品集總覽把「簡報裡沒有的東西」也講清楚，避免面試時對不上：

- **容器編排只到 Docker Compose 等級**：單機多容器，不是叢集。
- **可觀測性是 health check、LCP 量測與 CI 測試防護網**，不是指標蒐集與告警系統。
- **自架服務出事是自己修**，但那跟輪班待命、有 SLO 與事故報告的責任結構不一樣。

這三項是下一階段想補的，也是想往 SRE 走的原因，正好對應 [[SRE-學習路徑]] 的核心維運與 SRE 核心實踐階段。實戰中已經累積的是另一種可觀測性經驗，整理在 [[靜默失效與對帳]]。

**作品集的寫作紀律**：每個數字寫進來之前都實跑或實數過一次，並標註確認日期；跑不出來、無法驗證的就不寫。bundle 大小不要讀舊的 `dist/`。不確定的寧可拿掉，也不要留一個舊快照假裝是現況。依職缺方向挑選：SRE／Platform 主推 [[Postfix-Manager]]、[[wiki/entities/CORE-PULSE|CORE-PULSE]]；Edge／Full-Stack 主推 [[my-note-web]]、[[Osaka-Web]]；AI Systems 主推 [[Osaka-Vault]]、[[my-note-web]]。

## 基礎設施

- 自建 LLM 推理後端（OpenClaw AI），Docker + Cloudflare Tunnel + Zero Trust
- Hosting：Cloudflare Pages
- Compute：VPS（主機商不記錄，與 [[Postfix-Manager]] 頁的座標脫敏約定一致）

## 專案

### RNN SPARQL Optimizer
IEEE 發表的研究論文。基於 RNN 的 SPARQL 查詢優化模型，查詢反應時間平均降低 **35%**。
- [IEEE Xplore](https://ieeexplore.ieee.org/document/10230082)

### OpenClaw
自建 LLM 推理後端，VPS 上 Docker 部署，Cloudflare Tunnel 安全暴露。
- 月費降低 **78%**，延遲小於 **200ms**

### SRE DevOps Lab
SRE 學習實驗室：Python 自動化、PyTest 測試、Prometheus/Grafana 監控。
- 完整 DevOps pipeline，MTTR 降低 **60%**，自動化覆蓋率 **90%**

## 系統指標

- Uptime（90 天）：**99.97%**
- LCP：**0.8s**，FID：**<1ms**，CLS：**0.01**

## 相關概念

- [[SRE-學習路徑]] — SRE 學習路線
- [[wiki/entities/CORE-PULSE|CORE-PULSE]] — 個人品牌與 SRE/AI 展示平台（`19980803.xyz`）
- [[my-note-web]] — 本 vault 的 Cloudflare 雲端閱讀平台（`note.19980803.xyz`）
- [[Osaka-Web]] — 和風手帳設計的離線旅遊儀表板（`osaka.19980803.xyz`）
- [[Osaka-Vault]] — AI 驅動的旅遊知識庫（MCP + R2）
- [[Postfix-Manager]] — 自架郵件伺服器管理系統（Django + Docker）
- [[Bubble-Beam]] — 寶可夢卡牌 Pocket 繁中粉絲站（Wilson 下界排行榜、行事曆、牌組 QR）
- [[靜默失效與對帳]] — 跨專案的可觀測性教訓
- [[設計系統實踐]] — 三套自建設計系統的共通方法論
- [[wiki/entities/PA440-FW-data-configurator|PA440-FW-data-configurator]] — Palo Alto PA-440 防火牆 CTI 威脅情資自動化工具
- [[wiki/entities/KeyLogger-Server|KeyLogger-Server]] — 個人 C++ Winsock 網路程式專案（完整路徑消歧義，避免撞名 `工作專案/KeyLogger-Server.md`）
- [[TCP-轉發與-portfwd]] — 4 種 TCP 轉發情境的 Python 工具庫重構
- [[Quartz-閱讀網站]] — 公開閱讀站的初期規劃（已被 [[my-note-web]] 取代）
- [[自製-Claude-Code-Skills]] — 開源的四個 Agent Skills

## 來源

- [[SRE Engineer & AI Systems Developer]]（Clippings，2026-05）
- [[工作專案/作品集/作品集總覽]]（作品集索引，2026-08-25：誠實聲明、依職缺挑選、數字要能重跑）
