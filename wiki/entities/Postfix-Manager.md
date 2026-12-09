---
title: Postfix Manager
tags: [專案, mail-server, postfix, django, self-hosted]
updated: 2026-12-02
source_count: 4
---

# Postfix Manager

[[Ethan]] 的自架郵件伺服器管理系統：以 **Django + Docker** 把繁瑣的郵件服務配置封裝成 Web UI，管理 Postfix（SMTP）、Dovecot（IMAP/POP3）、OpenDKIM（DKIM 簽章），並整合 Certbot 憑證與 Nginx 反向代理。

> [!note] 本頁刻意不記具體座標
> 實際埠映射、內網位址、封鎖網段、主機商與 OS 版本一律以概括描述帶過——`hsjinde/my-note` 是 public repo，`wiki/` 對 GitHub 沒有遮蔽效果。（注意：從 HEAD 移除不等於從 git 歷史移除。）

## 為什麼做：三次撞牆

起點只是想要自己網域的信箱，裝了 Postfix 之後接連撞牆，這套系統是一次一次補出來的：

1. **主機商封了郵件埠**：信寄得出去、收不進來。為了防垃圾郵件，多數 VPS 預設封鎖或嚴格審查郵件埠，這是業界常態。
2. **新增第二個網域**：TLS 憑證、DKIM 金鑰對、`main.cf`、`10-ssl.conf`、`KeyTable`、`SigningTable`、三筆 DNS 記錄，手動走一遍要二十幾分鐘。第一次就漏了 `SigningTable`，信全部沒簽章、進了 Gmail 垃圾桶——**漏掉任何一步都不會立刻報錯**，是寄出去之後才發現的那種錯。這種事不該靠記憶力，所以寫了 Django 管理層。
3. **Fail2ban 看起來有在擋，實際上完全沒作用**：見下方〈兩個「有在跑卻看不到」的真實漏洞〉。

## 核心設計

- 把 Postfix / Dovecot / OpenDKIM 配置封裝成 Web 操作，信箱帳號直接對應 Linux 系統使用者。
- 透過 **Nginx 四層 SSL Stream Proxy** 統一對外的加密郵件接入點（對外埠取未被主機商封鎖的高位埠，此處刻意不記具體數字）。
- 自動整合 Let's Encrypt 憑證簽發（Certbot webroot 驗證）、自動產生 DKIM 金鑰與 SPF/DMARC 記錄。
- 一鍵部署腳本 `deploy.sh`。（附有預設 admin 帳密，部署後須立即修改。）

### 為什麼用四層 stream，而不是換主機商或用七層代理

- **不換主機商**：多數業者都有類似政策，換了只是把問題往後推，審核通不通過也不在自己控制範圍內。
- **不用七層**：SMTP、POP3 不是 HTTP，Nginx 的 `http` 區塊處理不了；`stream` 模組只搬 TCP 位元組，協定交握與 TLS 驗證都照舊，客戶端只需改一個埠號。
- **代價**：多一層 hop、多一個要維護的設定檔。所以 Django 新增網域時會順手產出對應的 stream 設定並 `nginx -s reload`，不然遲早會有一個網域漏設。

### 其他自動化

- **DNS 記錄直接產出**：SPF 依對外 IP 產生、DMARC 預設 reject 並設 postmaster 回報、DKIM 公鑰格式化成可直接貼上的 TXT 記錄。手動貼 DKIM 公鑰最容易出錯（換行、引號、長度限制，各家 DNS 供應商處理方式還不一樣）。
- **帳號自我修復**：Django 增刪改帳號時，同步把**雜湊後**的密碼寫進 volume 備份檔；容器的 `entrypoint.sh` 開機時發現帳號遺失就自動還原。Django 這層從頭到尾拿不到明文密碼。
- **介面上鎖帳號**：可疑帳號直接在 Web 介面停用，不必 SSH 進去改 `shadow`——半夜收到告警時用手機就能處理。

### 要不要自架

作者的結論是：自架讓人真正摸熟 SMTP／POP3／IMAP、DKIM 簽署與 Linux 網路層，這是用現成 SaaS 得不到的；但不建議每個團隊都自架，憑證、黑名單、備份的維運責任都是真的。

## 容器架構

模組化容器協同：Postfix（收送信）、Dovecot（存取 + 充當 Postfix 的 SASL 驗證後端）、OpenDKIM（外寄簽章提升信譽）、Certbot（自動簽發/更新 TLS）、Django（Web 管理後台 + SQLite）。

## 安全防禦（Fail2ban）

伺服器暴露公網、常遭 botnet 暴力破解，故部署 Fail2ban：

- **容器日誌整合**：容器 json 日誌軟連結到宿主機 `/var/log`（`postfix-docker.log`、`dovecot-docker.log`），讓宿主機 Fail2ban 讀得到。
- **指數增長封鎖**：10 分鐘內失敗 5 次即封；初始封 1 天，之後 `base × 2^ban_count` 遞增（1→2→4 天…），上限約 5 週避免誤判無限期封鎖。
- 維護指令：`docker exec -it postfix mailq`（查佇列，積壓過多可能被垃圾郵件利用）、`fail2ban-client status <jail>`（查封鎖）、`fail2ban-client set <jail> unbanip <IP>`（誤鎖解封）。

### 兩個「有在跑卻看不到」的真實漏洞

自架服務暴露公網，fail2ban 三個 jail 全綠、封鎖數字也在增加時，仍漏掉大量攻擊——兩個根因都不在儀表板上，得對照原始日誌實際筆數才抓得到：

1. **封鎖規則掛錯鏈（2026-07-05）**：規則掛在 `INPUT` 鏈，卻被 Docker DNAT 繞過——`fail2ban-client status` 有建黑名單，但 `iptables -L INPUT -v -n` 命中計數始終為 0。解法是把 action 強制注入 Docker 預留的 `DOCKER-USER` 鏈頂端（`chain="DOCKER-USER"`），攻擊封包在進入容器前就被 DROP；systemd 加 `After=docker.service` 避免開機順序造成該鏈遺失。同時把 `findtime` 拉到 86400s 對付慢速分散攻擊。
2. **jail regex 匹配不到多數監聽器（2026-08-01）**：filter 寫成 `postfix/\w+\[`，只匹配得到 25 埠的 `postfix/smtpd`。submission／smtps 監聽器叫 `postfix/submission/smtpd`、`postfix/smtps/smtpd`，中間那個 `/` 不是 `\w`——**587 與 465 埠上每一筆 SASL 認證失敗都被靜默漏掉**。陰險之處是封鎖歷史看不出破綻：攻擊者 7/22 打 25 埠時被正常封過，之後整批搬到 587，7/25–8/1 這週 96% 的攻擊 fail2ban 完全沒看到。修法 `postfix/(?:\w+/)?\w+\[`，`fail2ban-regex` 全日誌 13135 → 13972（+837，正好等於漏掉筆數），`reload` 即可不必重啟。

第一個漏洞最值得記下的不是解法，而是「**規則存在但計數為 0**」這個訊號——它把問題從「規則寫錯了嗎」轉向「流量根本沒走這條路」。之後對任何看起來有在跑的防禦都多問一句：它的計數器有在動嗎？

**教訓：「有在跑」不等於「看得到」**——這正是 [[自製-Claude-Code-Skills]] 的 `server-security-audit` skill 要例行對照日誌的原因。

## 相關

- [[Ethan]] — 作者
- [[自製-Claude-Code-Skills]] — `server-security-audit` skill 正源自類似的 mail server 安全巡檢經驗（失明的 fail2ban filter、缺登入日誌）
- [[wiki/entities/KeyLogger-Server|KeyLogger-Server]]、[[wiki/entities/CORE-PULSE|CORE-PULSE]]、[[Quartz-閱讀網站]] — Ethan 的其他專案
- [[靜默失效與對帳]] — fail2ban 漏掉 96% 攻擊是這類失效的第一個案例

## 來源

- [[工作專案/Postfix-Manager/Postfix-Manager-郵件伺服器管理系統]]（工作紀錄，系統總覽與部署）
- [[工作專案/Postfix-Manager/mail_server_guide]]（工作紀錄，架構與 Fail2ban 維護指南）
- [[工作專案/作品集/Postfix_Manager_Portfolio_Presentation|Postfix Manager 作品集簡報]]（2026-08-25 改版：三次撞牆、四層 stream 取捨、帳號自我修復；已脫敏）
- [[2026-08 工作紀錄]]（2026-08-01 VPS 安全巡檢：fail2ban jail regex 漏洞）
