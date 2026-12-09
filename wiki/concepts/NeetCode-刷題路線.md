---
title: NeetCode 刷題路線
tags: [LeetCode, 刷題, 面試]
updated: 2026-12-02
source_count: 21
---

# NeetCode 刷題路線

基於 [NeetCode Roadmap](https://neetcode.io/roadmap) 的系統化刷題計畫，18 個主題分類共 155 題。`個人學習/Leecode/Solution/` 目前有 61 個檔案：60 篇題解（59 題，141 有兩份）加 1 篇後端面試概念題。59 題裡有 52 題在路線圖上，另 7 題是路線圖以外的練習。

## 進度節奏

2026-08 底重新開始後，照路線圖順序一個分類一個分類往下推，大約一到兩週一個分類：

| 期間 | 分類 |
|---|---|
| 08-27 ～ 09-10 | Arrays & Hashing |
| 09-14 ～ 09-18 | Two Pointers |
| 09-18 ～ 09-29 | Sliding Window |
| 10-13 ～ 10-21 | Stack |
| 10-22 ～ 11-03 | Binary Search |

更早一批（2025-10 ～ 2026-03）集中在 Linked List 與 Trees。下一個依序是 Linked List 剩下的題目，之後是 Trees。

## 路線圖架構

```
Arrays & Hashing → Two Pointers → Sliding Window
    ↓                                    ↓
  Stack                          Binary Search
    ↓                                    ↓
Linked List → Trees → Tries → Heap/PQ → Backtracking
                                            ↓
                              Graphs → Advanced Graphs
                                            ↓
                              1D DP → 2D DP → Greedy
                                            ↓
                              Intervals → Math → Bit Manipulation
```

## 分類與覆蓋（2026-12-02 盤點）

| 分類 | 題目數 | 已解（路線圖有日期） | 有解題筆記 |
|---|---|---|---|
| Arrays & Hashing | 9 | 8 | 8 |
| Two Pointers | 5 | 5 | 4 |
| Sliding Window | 5 | 3 | 4 |
| Stack | 7 | 7 | 5 |
| Binary Search | 7 | 6 | 4 |
| Linked List | 11 | 8 | 7 |
| Trees | 15 | 5 | 9 |
| Tries | 3 | 0 | 2 |
| Heap/PQ | 7 | 0 | 0 |
| Backtracking | 10 | 0 | 1 |
| Graphs | 11 | 0 | 3 |
| Advanced Graphs | 8 | 0 | 0 |
| 1D DP | 15 | 0 | 2 |
| 2D DP | 12 | 0 | 1 |
| Greedy | 8 | 0 | 1 |
| Intervals | 7 | 0 | 2 |
| Math & Geometry | 8 | 0 | 0 |
| Bit Manipulation | 7 | 0 | 0 |
| **合計** | **155** | **42** | **52 題**（53 格，Maximum Subarray 同時算在 1D DP 與 Greedy） |

**兩欄不是包含關係**：日期欄從 2025-10 才開始填，Trees、Tries、Graphs 的早期題解沒有日期；反過來，有些題解了但沒寫筆記（Valid Palindrome、Min Stack、Evaluate RPN、Binary Search、LRU Cache 等）。前五個分類已接近完成；Heap/PQ、Advanced Graphs、Math & Geometry、Bit Manipulation 仍是零。

**路線圖以外的 7 題**：907（單調堆疊）、1079（回溯）、1122（計數排序）、1905、1992、2258、2596（網格 DFS／BFS）。

### 路線圖待修（原始筆記唯讀，僅列出）

- `[[21. Merge Two Sorted Lists]]`、`[[57. Insert Interval]]` 指向不存在的筆記。
- Combination Sum（39）那列連到的是 40. Combination Sum II 的筆記。
- 206. Reverse a Linked List、235. Lowest Common Ancestor of BST 有筆記，但路線圖那列沒連。
- 141 有兩份筆記：舊的 `Detect Cycle in a Linked List`（31 行）與新格式的 `Linked List Cycle`。

## 常用模式

| 模式 | 適用分類 | 關鍵技巧 |
|---|---|---|
| Hash Map/Set | Arrays, Sliding Window | O(1) 查找 |
| 雙指針 | Two Pointers, Sliding Window | 對向／同向掃描 |
| 單調堆疊 | Stack | 遞增／遞減序列，存 index 不存值 |
| 滑動窗口 | Sliding Window | 固定／可變窗口 |
| 二分搜尋 | Binary Search | 邊界條件；也可以對「答案」二分（Koko） |
| 虛擬頭節點 | Linked List | 簡化邊界處理 |
| DFS/BFS | Trees, Graphs | 遞迴／Queue |
| 前序+中序 | Trees | 重建二元樹 |
| Union-Find | Graphs | 連通分量 |
| 狀態機 | DP | include/exclude |

## 高頻陷阱（2026-09～11 新寫與改寫題解的「常見誤區」）

依 `leetcode-note` 規範，每篇題解結尾都有〈常見誤區〉。以下只留可以舉一反三的部分，先列新題，再列改寫成新模板的舊題：

- **對向雙指標要移動「瓶頸」那一側**（[[11. Container With Most Water]]）：容量由短邊決定，移動高的那條只會讓寬度變小、高度仍被短邊卡住。寬度是 `right - left`，不是元素個數 `+1`。
- **排序條件要用滿，而且一次只動一個指標**（[[167. Two Sum II - Input Array Is Sorted]]）：照搬第 1 題的 Hash Map 能 AC，但違反常數空間要求；兩邊同時縮會跳過答案；迴圈條件是 `left < right`，`<=` 會把同一個元素加兩次。
- **單調堆疊**（[[739. Daily Temperatures]]）：存 index 才算得出距離；彈出要用 `while` 不是 `if`，一天可能結算好幾天；`for` 包 `while` 仍是 O(N)，要看總操作次數，不是看每層最多幾次。比較條件 `>` 還是 `>=` 取決於「相等算不算」。
- **排序 + 堆疊合併群組**（[[853. Car Fleet]]）：從最靠近終點的車開始處理；比較的是**車隊**的抵達時間，不是正前方那台的原始時間；時間要用浮點除法，整數除法會把 3 和 3.5 當成同一隊。
- **彈出當下才結算，寬度看新頂端**（[[84. Largest Rectangle in Histogram]]）：寬度是 `i - left - 1`，`left` 是彈出後的新頂端，堆疊空了就是 `-1`；寫成 `i - 彈出的 index` 會漏掉往左延伸的部分，而範例 `[2,1,5,6,2,3]` 剛好測不出來。尾端補高度 0 的哨兵，否則遞增輸入整輪都不會彈出。`>` 與 `>=` 都對，重點是想清楚誰負責算到完整寬度。
- **可變窗口的計數器**（[[76. Minimum Window Substring]]）：`have` 以「不同字元」計，只在 `==` 時加一；`required = len(need)` 不是 `len(t)`；答案要在收縮迴圈裡、移出左端**之前**更新；只記起點和長度，最後才切字串。
- **回溯靠計數器保證合法**（[[22. Generate Parentheses]]）：放 `)` 的條件是 `close < open`；共用的路徑要 `pop` 還原；收集結果要 `"".join(path)`，直接 append list 只會存到參考。雖然歸在 Stack 分類，真正的工具是回溯。
- **二維索引換算**（[[74. Search a 2D Matrix]]）：`row = mid // n`、`col = mid % n`，`n` 是欄數；方陣測不出這個錯。真的建攤平陣列是 O(mn)，二分省下的時間全被吃掉。注意和 240 題（只保證列、欄各自排序）是不同題。
- **對答案二分要先確認單調，模板不能混用**（[[875. Koko Eating Bananas]]）：判斷式 `hours(k) <= h` 隨 `k` 呈 F…F T…T，找第一個 T；`lo < hi` 配 `hi = mid`、回傳 `lo`，和 `lo <= hi` 配 `hi = mid - 1` 是兩套，混用會無窮迴圈。下界是 1（0 會除以零）；每堆各自 `(p + k - 1) // k` 再加總，用總和除會誤判可行；`sum // h` 只能當下界。
- **多組約束要分開記**（[[36. Valid Sudoku]]）：宮格編號 `(r // 3) * 3 + c // 3`，少乘 3 會讓不同宮撞號；列、欄、宮三組集合分開；跳過 `'.'`；本題只驗證，不需要求解（那是 37 題）。
- **深拷貝的 key 是節點本身**（[[138. Copy List with Random Pointer]]）：題目允許重複值，用 `val` 當 key 會錯；`random` 可能往後指，要先建完所有節點再接。交織複製版省下字典，但會暫時改動輸入，最後必須還原原串列；面試時先講 HashMap 版，再提交織版當空間最佳化。

**舊題改寫後補充**（2026-08～10 改寫成新模板的 7 篇）：

- **括號配對要看順序，不能只計數**（[[20. Valid Parentheses]]）：三個計數器會把 `"([)]"` 判成有效，計數只適用單一種括號。`not S` 要寫在 `or` 左邊，靠短路保護 `pop`；迴圈結束還要檢查堆疊是否清空，否則 `"(("` 會過。對照表建成「右 → 左」或「左 → 右」，比較寫法要跟著改，不能混用。
- **雙指標的初始值與更新順序是配套的**（[[42. Trapping Rain Water (接雨水)]]）：「先移動再結算」的寫法，順序必須是移動 → 更新最大值 → 結算，最大值要用兩端柱子初始化；另一種「先結算再移動」的寫法才是初始化成 0。兩套不能混著抄。迴圈條件是 `left < right`，多跑一輪會重複結算。
- **起點判定是 O(N) 的支點**（[[128. Longest Consecutive Sequence]]）：`n - 1 not in num_set` 拿掉就退化成暴力解；要遍歷去重後的 `num_set` 而不是 `nums`，否則大量重複值會讓同一起點展開多次，實際變 O(N²)。用 list 做 `in` 查詢也是 O(N)。依賴 `set` 遍歷順序的寫法可能今天過、明天炸。
- **縮右界前要想清楚 `m` 會不會就是答案**（[[153. Find Minimum in Rotated Sorted Array - 二分法邊界差異]]）：`r = m - 1` 會把可能的最小值丟掉，要另外記錄；不記錄就用 `r = m`。只剩兩個元素時 `m == l`，要用 `>=` 讓它歸左段。跟 `nums[l]` 比的寫法需要先處理未旋轉的區間，改跟 `nums[r]` 比就不用。
- **空區間的乘積是 1，先取用、後累積**（[[238. Product of Array Except Self]]）：輔助陣列初始化成 0 會讓全部歸零；O(1) 空間版若先更新 `right` 再乘進答案，會把自己也乘進去。只交雙陣列版等於沒回答 follow-up。
- **Min-Heap 是淘汰制，留下的才是答案**（[[347. Top K Frequent Elements]]）：pop 出來的是被淘汰的；tuple 要 `(freq, num)`，順序反了就按數值排序。桶陣列要開 `len(nums) + 1`。`Counter.most_common(k)` 是 O(U log k)，不帶參數才是 O(U log U)。O(N log k) 只是比較式選擇的代價，頻率值域被 N 上界住，桶排序就能做到 O(N)。
- **視窗內最高頻次不必遞減**（[[424. Longest Repeating Character Replacement]]）：舊的較大值只會讓視窗「不縮」，不會讓答案變大，所以不更新不是 bug，每步重算反而多花 26 倍。判斷式 `maxlen - longestCount >= k` 是在長度加一之前檢查的，寫成 `> k` 會多放一個字元。結尾的視窗不一定合法，`maxlen` 只代表長度。

**跨題共通**：

- **Python 負索引不報錯**：`nums[-1]` 會靜默取到最後一個元素，迴圈起點寫錯（238）、指標越界（42）都不會炸，只會算錯，比 `IndexError` 更難抓。
- **兩套二分模板固定配對**：`l < r` + `r = m` + 回傳 `nums[l]`，或 `l <= r` + `r = m - 1` + 另存答案（153、875）。混用會無窮迴圈或越界。
- **雙層迴圈不等於 O(N²)**：單調堆疊（739、84）、桶排序（347）、起點判定（128）都要看內層的**總執行次數**，這叫聚合分析。

## 解題筆記規範

2026-09-02 新增 `leetcode-note` skill（含 `references/template.md`），把題解格式收斂成固定章節：題目描述、思路總覽（中文計畫 + English Interview Plan）、演算法詳解與狀態變化、程式碼、正確性說明、複雜度分析、常見誤區。兩條規則：

- **以 skill 與 template 為準，不要照抄既有筆記**：舊筆記是規範收斂之前的產物，彼此不一致（舊目錄結構、檔尾殘留對話式提問、code fence 整段縮排導致貼進 LeetCode 會壞、缺 English Interview Plan）。
- **檔名衝突一律停下來問，不自行加 `(1)`**：起因是曾有一份 `110. Balanced Binary Tree (1).md`，內容其實是 543 題的筆記（已改名為 `543. Diameter of Binary Tree`）。

## 補充資源

- **Best Practice Questions**：4 週學習計畫 + 台灣常考題清單
- **50 Backend Interview Questions**：後端面試概念題
- **Canvas 路線圖**：`[[NeetCode Roadmap (Full List Consolidated + Diagram).canvas]]`

## 相關概念

- [[資料結構總覽]] — 基礎知識
- [[排序演算法]] — 排序法
- [[搜尋演算法]] — 搜尋法
- [[演算法策略]] — DP、分治等

## 來源

- [[個人學習/Leecode/NeetCode Roadmap (Full List Consolidated + Diagram).md|NeetCode Roadmap（Full List 主體筆記）]]
- [[50 Popular Backend Developer Interview Questions and Answers]]
- 2026-09～11 新增題解 11 篇（學習筆記）：[[11. Container With Most Water]]、[[167. Two Sum II - Input Array Is Sorted]]、[[36. Valid Sudoku]]、[[76. Minimum Window Substring]]、[[22. Generate Parentheses]]、[[739. Daily Temperatures]]、[[853. Car Fleet]]、[[84. Largest Rectangle in Histogram]]、[[74. Search a 2D Matrix]]、[[875. Koko Eating Bananas]]、[[138. Copy List with Random Pointer]]
- 2026-08～10 改寫成新模板的舊題解 7 篇（學習筆記）：[[20. Valid Parentheses]]、[[42. Trapping Rain Water (接雨水)]]、[[128. Longest Consecutive Sequence]]、[[153. Find Minimum in Rotated Sorted Array - 二分法邊界差異]]、[[238. Product of Array Except Self]]、[[347. Top K Frequent Elements]]、[[424. Longest Repeating Character Replacement]]
- [[2026-09 工作紀錄]]（`leetcode-note` skill 的由來與規範）
