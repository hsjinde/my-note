---
title: Go LeetCode Roadmap
date: 2026-12-30
tags:
  - leetcode
  - golang
  - roadmap
status: active
description: "[source](https://neetcode.io/roadmap)"
---

用 Go 刷 NeetCode 的進度表。

- 寫完一題：`Go 筆記` 填 `[[1. Two Sum (Go)]]` 這類連結，`Progress` 填日期。
- Go 筆記放在這個資料夾，檔名結尾加 ` (Go)`，避免和 Python 筆記同名。
- `Python 參考` 是舊解法，建議自己寫完再看。

---

## Roadmap Diagram

![[Go LeetCode Roadmap.canvas]]

## Arrays & Hashing

| Problem                      | LeetCode                                                   | Difficulty | Key Points                     | Python 參考                             | Go 筆記                            | Progress   |
| ---------------------------- | ---------------------------------------------------------- | ---------- | ------------------------------ | ------------------------------------- | -------------------------------- | ---------- |
| Contains Duplicate           | https://leetcode.com/problems/contains-duplicate           | Easy       | HashSet duplicate check        | [[217. Contains Duplicate]]           | [[217. Contains Duplicate (Go)]] | 2026.12.30 |
| Valid Anagram                | https://leetcode.com/problems/valid-anagram                | Easy       | Frequency count                | [[242. Valid Anagram]]                | [[242. Valid Anagram (Go)]]      | 2026.12.31 |
| Two Sum                      | https://leetcode.com/problems/two-sum                      | Easy       | Hash map complement            | [[1. Two Sum]]                        | [[1. Two Sum (Go)]]              |            |
| Group Anagrams               | https://leetcode.com/problems/group-anagrams               | Medium     | Sorted key / count signature   | [[49. Group Anagrams]]                | [[49. Group Anagrams (Go)]]      |            |
| Top K Frequent Elements      | https://leetcode.com/problems/top-k-frequent-elements      | Medium     | Bucket / heap                  | [[347. Top K Frequent Elements]]      | [[347. Top K Frequent Elements (Go)]] |            |
| Encode and Decode Strings    | https://leetcode.com/problems/encode-and-decode-strings    | Medium     | Custom delimiter length-prefix |                                       | [[271. Encode and Decode Strings (Go)]] |            |
| Product of Array Except Self | https://leetcode.com/problems/product-of-array-except-self | Medium     | Prefix & suffix pass           | [[238. Product of Array Except Self]] | [[238. Product of Array Except Self (Go)]] |            |
| Valid Sudoku                 | https://leetcode.com/problems/valid-sudoku                 | Medium     | Set constraints (row/col/box)  | [[36. Valid Sudoku]]                  | [[36. Valid Sudoku (Go)]]        |            |
| Longest Consecutive Sequence | https://leetcode.com/problems/longest-consecutive-sequence | Medium     | Hash set starts                | [[128. Longest Consecutive Sequence]] | [[128. Longest Consecutive Sequence (Go)]] |            |

## Two Pointers

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Valid Palindrome | https://leetcode.com/problems/valid-palindrome | Easy | Filter + inward scan |  | [[125. Valid Palindrome (Go)]] |  |
| Two Sum II - Input Array Is Sorted | https://leetcode.com/problems/two-sum-ii-input-array-is-sorted | Medium | Opposite pointers | [[167. Two Sum II - Input Array Is Sorted]] | [[167. Two Sum II - Input Array Is Sorted (Go)]] |  |
| 3Sum | https://leetcode.com/problems/3sum | Medium | Sort + skip duplicates | [[15. 3Sum]] | [[15. 3Sum (Go)]] |  |
| Container With Most Water | https://leetcode.com/problems/container-with-most-water | Medium | Move smaller pointer | [[11. Container With Most Water]] | [[11. Container With Most Water (Go)]] |  |
| Trapping Rain Water | https://leetcode.com/problems/trapping-rain-water | Hard | Two pointer / prefix maxima | [[42. Trapping Rain Water (接雨水)]] | [[42. Trapping Rain Water (Go)]] |  |

## Sliding Window

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Best Time to Buy and Sell Stock | https://leetcode.com/problems/best-time-to-buy-and-sell-stock | Easy | Track min so far | [[121. Best Time to Buy and Sell Stock (買賣股票的最佳時機)]] | [[121. Best Time to Buy and Sell Stock (Go)]] |  |
| Longest Substring Without Repeating Characters | https://leetcode.com/problems/longest-substring-without-repeating-characters | Medium | Window + index map | [[3. Longest Substring Without Repeating Characters]] | [[3. Longest Substring Without Repeating Characters (Go)]] |  |
| Longest Repeating Character Replacement | https://leetcode.com/problems/longest-repeating-character-replacement | Medium | Window + max count | [[424. Longest Repeating Character Replacement]] | [[424. Longest Repeating Character Replacement (Go)]] |  |
| Minimum Window Substring | https://leetcode.com/problems/minimum-window-substring | Hard | Expand/contract counts | [[76. Minimum Window Substring]] | [[76. Minimum Window Substring (Go)]] |  |
| Sliding Window Maximum | https://leetcode.com/problems/sliding-window-maximum | Hard | Monotonic deque |  | [[239. Sliding Window Maximum (Go)]] |  |

## Stack

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Valid Parentheses | https://leetcode.com/problems/valid-parentheses | Easy | Stack matching | [[20. Valid Parentheses]] | [[20. Valid Parentheses (Go)]] |  |
| Min Stack | https://leetcode.com/problems/min-stack | Medium | Track min per node |  | [[155. Min Stack (Go)]] |  |
| Evaluate Reverse Polish Notation | https://leetcode.com/problems/evaluate-reverse-polish-notation | Medium | Stack ops |  | [[150. Evaluate Reverse Polish Notation (Go)]] |  |
| Generate Parentheses | https://leetcode.com/problems/generate-parentheses | Medium | Backtrack counts | [[22. Generate Parentheses]] | [[22. Generate Parentheses (Go)]] |  |
| Daily Temperatures | https://leetcode.com/problems/daily-temperatures | Medium | Monotonic stack | [[739. Daily Temperatures]] | [[739. Daily Temperatures (Go)]] |  |
| Car Fleet | https://leetcode.com/problems/car-fleet | Medium | Sort by position / stack times | [[853. Car Fleet]] | [[853. Car Fleet (Go)]] |  |
| Largest Rectangle in Histogram | https://leetcode.com/problems/largest-rectangle-in-histogram | Hard | Monotonic stack sentinel | [[84. Largest Rectangle in Histogram]] | [[84. Largest Rectangle in Histogram (Go)]] |  |

## Binary Search

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Binary Search | https://leetcode.com/problems/binary-search | Easy | Classic template |  | [[704. Binary Search (Go)]] |  |
| Search a 2D Matrix | https://leetcode.com/problems/search-a-2d-matrix | Medium | Flatten / 2-phase | [[74. Search a 2D Matrix]] | [[74. Search a 2D Matrix (Go)]] |  |
| Koko Eating Bananas | https://leetcode.com/problems/koko-eating-bananas | Medium | Search speed | [[875. Koko Eating Bananas]] | [[875. Koko Eating Bananas (Go)]] |  |
| Find Minimum in Rotated Sorted Array | https://leetcode.com/problems/find-minimum-in-rotated-sorted-array | Medium | Compare mid vs right | [[153. Find Minimum in Rotated Sorted Array - 二分法邊界差異]] | [[153. Find Minimum in Rotated Sorted Array (Go)]] |  |
| Search in Rotated Sorted Array | https://leetcode.com/problems/search-in-rotated-sorted-array | Medium | Determine sorted half | [[33. Search in Rotated Sorted Array]] | [[33. Search in Rotated Sorted Array (Go)]] |  |
| Time Based Key-Value Store | https://leetcode.com/problems/time-based-key-value-store | Medium | Store list + bs |  | [[981. Time Based Key-Value Store (Go)]] |  |
| Median of Two Sorted Arrays | https://leetcode.com/problems/median-of-two-sorted-arrays | Hard | Partition halves |  | [[4. Median of Two Sorted Arrays (Go)]] |  |

## Linked List

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Reverse Linked List | https://leetcode.com/problems/reverse-linked-list | Easy | Iterative pointer flip | [[206. Reverse a Linked List]] | [[206. Reverse Linked List (Go)]] |  |
| Merge Two Sorted Lists | https://leetcode.com/problems/merge-two-sorted-lists | Easy | Dummy head merge |  | [[21. Merge Two Sorted Lists (Go)]] |  |
| Reorder List | https://leetcode.com/problems/reorder-list | Medium | Split + reverse + weave |  | [[143. Reorder List (Go)]] |  |
| Remove Nth Node From End of List | https://leetcode.com/problems/remove-nth-node-from-end-of-list | Medium | Two pointers gap | [[19. Remove Nth Node From End Of List]] | [[19. Remove Nth Node From End of List (Go)]] |  |
| Copy List with Random Pointer | https://leetcode.com/problems/copy-list-with-random-pointer | Medium | Interweave clone nodes | [[138. Copy List with Random Pointer]] | [[138. Copy List with Random Pointer (Go)]] |  |
| Add Two Numbers | https://leetcode.com/problems/add-two-numbers | Medium | Carry addition | [[2. Add Two Numbers]] | [[2. Add Two Numbers (Go)]] |  |
| Linked List Cycle | https://leetcode.com/problems/linked-list-cycle | Easy | Floyd detect | [[141. Linked List Cycle]] | [[141. Linked List Cycle (Go)]] |  |
| Find the Duplicate Number | https://leetcode.com/problems/find-the-duplicate-number | Medium | Cycle detection / binary search | [[287. Find the Duplicate Number]] | [[287. Find the Duplicate Number (Go)]] |  |
| LRU Cache | https://leetcode.com/problems/lru-cache | Medium | Hash map + DLL |  | [[146. LRU Cache (Go)]] |  |
| Merge k Sorted Lists | https://leetcode.com/problems/merge-k-sorted-lists | Hard | Heap or divide | [[23. Merge K Sorted Lists]] | [[23. Merge k Sorted Lists (Go)]] |  |
| Reverse Nodes in k-Group | https://leetcode.com/problems/reverse-nodes-in-k-group | Hard | Segment reversal |  | [[25. Reverse Nodes in k-Group (Go)]] |  |

## Trees

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Invert Binary Tree | https://leetcode.com/problems/invert-binary-tree | Easy | Swap children | [[226. Invert Binary Tree]] | [[226. Invert Binary Tree (Go)]] |  |
| Maximum Depth of Binary Tree | https://leetcode.com/problems/maximum-depth-of-binary-tree | Easy | DFS depth |  | [[104. Maximum Depth of Binary Tree (Go)]] |  |
| Diameter of Binary Tree | https://leetcode.com/problems/diameter-of-binary-tree | Easy | Track max path at node | [[543. Diameter of Binary Tree (二元樹的直徑)]] | [[543. Diameter of Binary Tree (Go)]] |  |
| Balanced Binary Tree | https://leetcode.com/problems/balanced-binary-tree | Easy | Height = -1 signals unbalanced | [[110. Balanced Binary Tree]] | [[110. Balanced Binary Tree (Go)]] |  |
| Same Tree | https://leetcode.com/problems/same-tree | Easy | DFS compare | [[100. Same Tree]] | [[100. Same Tree (Go)]] |  |
| Subtree of Another Tree | https://leetcode.com/problems/subtree-of-another-tree | Easy | Same tree check at matches | [[572. Subtree of Another Tree]] | [[572. Subtree of Another Tree (Go)]] |  |
| Lowest Common Ancestor of a BST | https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree | Medium | BST path compare | [[235. Lowest Common Ancestor of BST]] | [[235. Lowest Common Ancestor of a Binary Search Tree (Go)]] |  |
| Binary Tree Level Order Traversal | https://leetcode.com/problems/binary-tree-level-order-traversal | Medium | BFS queue |  | [[102. Binary Tree Level Order Traversal (Go)]] |  |
| Binary Tree Right Side View | https://leetcode.com/problems/binary-tree-right-side-view | Medium | BFS last or DFS depth first right |  | [[199. Binary Tree Right Side View (Go)]] |  |
| Count Good Nodes in Binary Tree | https://leetcode.com/problems/count-good-nodes-in-binary-tree | Medium | Carry max so far |  | [[1448. Count Good Nodes in Binary Tree (Go)]] |  |
| Validate Binary Search Tree | https://leetcode.com/problems/validate-binary-search-tree | Medium | Min/max bounds | [[98. Validate Binary Search Tree]] | [[98. Validate Binary Search Tree (Go)]] |  |
| Kth Smallest Element in a BST | https://leetcode.com/problems/kth-smallest-element-in-a-bst | Medium | Inorder count | [[230. Kth Smallest Element in a BST]] | [[230. Kth Smallest Element in a BST (Go)]] |  |
| Construct Binary Tree from Preorder and Inorder Traversal | https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal | Medium | Recursion splitting | [[105. Construct Binary Tree from Preorder and Inorder Traversal]] | [[105. Construct Binary Tree from Preorder and Inorder Traversal (Go)]] |  |
| Binary Tree Maximum Path Sum | https://leetcode.com/problems/binary-tree-maximum-path-sum | Hard | Max gain from children |  | [[124. Binary Tree Maximum Path Sum (Go)]] |  |
| Serialize and Deserialize Binary Tree | https://leetcode.com/problems/serialize-and-deserialize-binary-tree | Hard | BFS or DFS format |  | [[297. Serialize and Deserialize Binary Tree (Go)]] |  |

## Tries

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Implement Trie (Prefix Tree) | https://leetcode.com/problems/implement-trie-prefix-tree | Medium | Node dict children | [[208. Implement Trie (Prefix Tree)]] | [[208. Implement Trie (Prefix Tree) (Go)]] |  |
| Design Add and Search Words Data Structure | https://leetcode.com/problems/design-add-and-search-words-data-structure | Medium | '.' wildcard DFS | [[211. Design Add and Search Words Data Structure]] | [[211. Design Add and Search Words Data Structure (Go)]] |  |
| Word Search II | https://leetcode.com/problems/word-search-ii | Hard | Board backtrack + trie prune |  | [[212. Word Search II (Go)]] |  |

## Heap / Priority Queue

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Kth Largest Element in a Stream | https://leetcode.com/problems/kth-largest-element-in-a-stream | Easy | Min-heap size k |  | [[703. Kth Largest Element in a Stream (Go)]] |  |
| Last Stone Weight | https://leetcode.com/problems/last-stone-weight | Easy | Max-heap combine |  | [[1046. Last Stone Weight (Go)]] |  |
| K Closest Points to Origin | https://leetcode.com/problems/k-closest-points-to-origin | Medium | Heap / quickselect |  | [[973. K Closest Points to Origin (Go)]] |  |
| Kth Largest Element in an Array | https://leetcode.com/problems/kth-largest-element-in-an-array | Medium | Quickselect or heap |  | [[215. Kth Largest Element in an Array (Go)]] |  |
| Task Scheduler | https://leetcode.com/problems/task-scheduler | Medium | Greedy counts + idle calc |  | [[621. Task Scheduler (Go)]] |  |
| Design Twitter | https://leetcode.com/problems/design-twitter | Medium | Min-heap merge streams |  | [[355. Design Twitter (Go)]] |  |
| Find Median from Data Stream | https://leetcode.com/problems/find-median-from-data-stream | Hard | Two heaps balance |  | [[295. Find Median from Data Stream (Go)]] |  |

## Backtracking

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Subsets | https://leetcode.com/problems/subsets | Medium | Decision include/exclude |  | [[78. Subsets (Go)]] |  |
| Combination Sum | https://leetcode.com/problems/combination-sum | Medium | Reuse candidates |  | [[39. Combination Sum (Go)]] |  |
| Permutations | https://leetcode.com/problems/permutations | Medium | Swap / used array |  | [[46. Permutations (Go)]] |  |
| Subsets II | https://leetcode.com/problems/subsets-ii | Medium | Skip duplicates |  | [[90. Subsets II (Go)]] |  |
| Combination Sum II | https://leetcode.com/problems/combination-sum-ii | Medium | Single use candidates | [[40. Combination Sum II]] | [[40. Combination Sum II (Go)]] |  |
| Word Search | https://leetcode.com/problems/word-search | Medium | DFS board marking |  | [[79. Word Search (Go)]] |  |
| Palindrome Partitioning | https://leetcode.com/problems/palindrome-partitioning | Medium | Expand check prefix |  | [[131. Palindrome Partitioning (Go)]] |  |
| Letter Combinations of a Phone Number | https://leetcode.com/problems/letter-combinations-of-a-phone-number | Medium | Digit mapping recursion |  | [[17. Letter Combinations of a Phone Number (Go)]] |  |
| N-Queens | https://leetcode.com/problems/n-queens | Hard | Columns/diag sets |  | [[51. N-Queens (Go)]] |  |
| Sudoku Solver | https://leetcode.com/problems/sudoku-solver | Hard | Constraint sets |  | [[37. Sudoku Solver (Go)]] |  |

## Graphs

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Number of Islands | https://leetcode.com/problems/number-of-islands | Medium | DFS/BFS flood | [[200. Number of Islands]] | [[200. Number of Islands (Go)]] |  |
| Clone Graph | https://leetcode.com/problems/clone-graph | Medium | Map old->new | [[133. Clone Graph]] | [[133. Clone Graph (Go)]] |  |
| Max Area of Island | https://leetcode.com/problems/max-area-of-island | Medium | DFS counting |  | [[695. Max Area of Island (Go)]] |  |
| Pacific Atlantic Water Flow | https://leetcode.com/problems/pacific-atlantic-water-flow | Medium | Reverse flow BFS/DFS |  | [[417. Pacific Atlantic Water Flow (Go)]] |  |
| Surrounded Regions | https://leetcode.com/problems/surrounded-regions | Medium | Border escape mark |  | [[130. Surrounded Regions (Go)]] |  |
| Rotting Oranges | https://leetcode.com/problems/rotting-oranges | Medium | Multi-source BFS |  | [[994. Rotting Oranges (Go)]] |  |
| Walls and Gates | https://leetcode.com/problems/walls-and-gates | Medium | Multi-source BFS distances |  | [[286. Walls and Gates (Go)]] |  |
| Course Schedule | https://leetcode.com/problems/course-schedule | Medium | Detect cycle (DFS / indegree) | [[207. Course Schedule]] | [[207. Course Schedule (Go)]] |  |
| Course Schedule II | https://leetcode.com/problems/course-schedule-ii | Medium | Topological order |  | [[210. Course Schedule II (Go)]] |  |
| Graph Valid Tree | https://leetcode.com/problems/graph-valid-tree | Medium | n-1 edges + no cycle |  | [[261. Graph Valid Tree (Go)]] |  |
| Number of Connected Components in an Undirected Graph | https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph | Medium | Union find / DFS |  | [[323. Number of Connected Components in an Undirected Graph (Go)]] |  |

## Advanced Graphs

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Reconstruct Itinerary | https://leetcode.com/problems/reconstruct-itinerary | Hard | Hierholzer Eulerian path |  | [[332. Reconstruct Itinerary (Go)]] |  |
| Min Cost to Connect All Points | https://leetcode.com/problems/min-cost-to-connect-all-points | Medium | Prim MST |  | [[1584. Min Cost to Connect All Points (Go)]] |  |
| Network Delay Time | https://leetcode.com/problems/network-delay-time | Medium | Dijkstra |  | [[743. Network Delay Time (Go)]] |  |
| Swim in Rising Water | https://leetcode.com/problems/swim-in-rising-water | Hard | Min-heap BFS |  | [[778. Swim in Rising Water (Go)]] |  |
| Alien Dictionary | https://leetcode.com/problems/alien-dictionary | Hard | Topo order from edges |  | [[269. Alien Dictionary (Go)]] |  |
| Cheapest Flights Within K Stops | https://leetcode.com/problems/cheapest-flights-within-k-stops | Medium | Bellman-Ford layering |  | [[787. Cheapest Flights Within K Stops (Go)]] |  |
| Redundant Connection | https://leetcode.com/problems/redundant-connection | Medium | Union find detect cycle |  | [[684. Redundant Connection (Go)]] |  |
| Course Schedule III | https://leetcode.com/problems/course-schedule-iii | Hard | Sort by end + max-heap durations |  | [[630. Course Schedule III (Go)]] |  |

## 1-D Dynamic Programming

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Climbing Stairs | https://leetcode.com/problems/climbing-stairs | Easy | Fib style |  | [[70. Climbing Stairs (Go)]] |  |
| Min Cost Climbing Stairs | https://leetcode.com/problems/min-cost-climbing-stairs | Easy | dp[i] cost to reach |  | [[746. Min Cost Climbing Stairs (Go)]] |  |
| House Robber | https://leetcode.com/problems/house-robber | Medium | Rolling include/exclude |  | [[198. House Robber (Go)]] |  |
| House Robber II | https://leetcode.com/problems/house-robber-ii | Medium | Circle split two runs |  | [[213. House Robber II (Go)]] |  |
| Longest Palindromic Substring | https://leetcode.com/problems/longest-palindromic-substring | Medium | Expand centers |  | [[5. Longest Palindromic Substring (Go)]] |  |
| Palindromic Substrings | https://leetcode.com/problems/palindromic-substrings | Medium | Expand centers count | [[647. Palindromic Substrings]] | [[647. Palindromic Substrings (Go)]] |  |
| Decode Ways | https://leetcode.com/problems/decode-ways | Medium | dp[i] from last one/two |  | [[91. Decode Ways (Go)]] |  |
| Coin Change | https://leetcode.com/problems/coin-change | Medium | Min coins dp |  | [[322. Coin Change (Go)]] |  |
| Maximum Product Subarray | https://leetcode.com/problems/maximum-product-subarray | Medium | Track max & min |  | [[152. Maximum Product Subarray (Go)]] |  |
| Word Break | https://leetcode.com/problems/word-break | Medium | dp cut points |  | [[139. Word Break (Go)]] |  |
| Longest Increasing Subsequence | https://leetcode.com/problems/longest-increasing-subsequence | Medium | Patience piles |  | [[300. Longest Increasing Subsequence (Go)]] |  |
| Partition Equal Subset Sum | https://leetcode.com/problems/partition-equal-subset-sum | Medium | 1-D knap boolean |  | [[416. Partition Equal Subset Sum (Go)]] |  |
| Maximum Subarray | https://leetcode.com/problems/maximum-subarray | Easy | Kadane | [[53. Maximum Subarray]] | [[53. Maximum Subarray (Go)]] |  |
| Jump Game | https://leetcode.com/problems/jump-game | Medium | Greedy reachable |  | [[55. Jump Game (Go)]] |  |
| Jump Game II | https://leetcode.com/problems/jump-game-ii | Medium | Layer greedy jumps |  | [[45. Jump Game II (Go)]] |  |

## 2-D Dynamic Programming

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Unique Paths | https://leetcode.com/problems/unique-paths | Medium | Combinatorial / dp grid |  | [[62. Unique Paths (Go)]] |  |
| Longest Common Subsequence | https://leetcode.com/problems/longest-common-subsequence | Medium | 2D dp match/skip |  | [[1143. Longest Common Subsequence (Go)]] |  |
| Best Time to Buy and Sell Stock with Cooldown | https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown | Medium | State machine |  | [[309. Best Time to Buy and Sell Stock with Cooldown (Go)]] |  |
| Coin Change II | https://leetcode.com/problems/coin-change-ii | Medium | Ways accumulation |  | [[518. Coin Change II (Go)]] |  |
| Target Sum | https://leetcode.com/problems/target-sum | Medium | Offset sum dp |  | [[494. Target Sum (Go)]] |  |
| Interleaving String | https://leetcode.com/problems/interleaving-string | Medium | dp[i][j] prefix | [[97. Interleaving String]] | [[97. Interleaving String (Go)]] |  |
| Longest Increasing Path in a Matrix | https://leetcode.com/problems/longest-increasing-path-in-a-matrix | Hard | DFS memo |  | [[329. Longest Increasing Path in a Matrix (Go)]] |  |
| Distinct Subsequences | https://leetcode.com/problems/distinct-subsequences | Hard | 2D dp transitions |  | [[115. Distinct Subsequences (Go)]] |  |
| Edit Distance | https://leetcode.com/problems/edit-distance | Medium | Insert/delete/replace |  | [[72. Edit Distance (Go)]] |  |
| Burst Balloons | https://leetcode.com/problems/burst-balloons | Hard | Interval DP |  | [[312. Burst Balloons (Go)]] |  |
| Regular Expression Matching | https://leetcode.com/problems/regular-expression-matching | Hard | dp with '*' '.' |  | [[10. Regular Expression Matching (Go)]] |  |
| Maximal Rectangle | https://leetcode.com/problems/maximal-rectangle | Hard | Histogram per row |  | [[85. Maximal Rectangle (Go)]] |  |

## Greedy

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Maximum Subarray | https://leetcode.com/problems/maximum-subarray | Easy | Kadane reuse | [[53. Maximum Subarray]] | [[53. Maximum Subarray (Go)]] |  |
| Jump Game | https://leetcode.com/problems/jump-game | Medium | Furthest reach |  | [[55. Jump Game (Go)]] |  |
| Jump Game II | https://leetcode.com/problems/jump-game-ii | Medium | BFS layer greedy |  | [[45. Jump Game II (Go)]] |  |
| Gas Station | https://leetcode.com/problems/gas-station | Medium | Single pass reset start |  | [[134. Gas Station (Go)]] |  |
| Hand of Straights | https://leetcode.com/problems/hand-of-straights | Medium | Ordered map counts |  | [[846. Hand of Straights (Go)]] |  |
| Merge Triplets to Form Target Triplet | https://leetcode.com/problems/merge-triplets-to-form-target-triplet | Medium | Track dominated triples |  | [[1899. Merge Triplets to Form Target Triplet (Go)]] |  |
| Partition Labels | https://leetcode.com/problems/partition-labels | Medium | Last occurrence boundaries |  | [[763. Partition Labels (Go)]] |  |
| Valid Parenthesis String | https://leetcode.com/problems/valid-parenthesis-string | Medium | Range of open count |  | [[678. Valid Parenthesis String (Go)]] |  |

## Intervals

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Insert Interval | https://leetcode.com/problems/insert-interval | Medium | Merge on insert |  | [[57. Insert Interval (Go)]] |  |
| Merge Intervals | https://leetcode.com/problems/merge-intervals | Medium | Sort + merge accumulate | [[56. Merge Intervals]] | [[56. Merge Intervals (Go)]] |  |
| Non-overlapping Intervals | https://leetcode.com/problems/non-overlapping-intervals | Medium | Greedy end keep | [[435. Non-overlapping Intervals]] | [[435. Non-overlapping Intervals (Go)]] |  |
| Meeting Rooms | https://leetcode.com/problems/meeting-rooms | Easy | Sort + check overlap |  | [[252. Meeting Rooms (Go)]] |  |
| Meeting Rooms II | https://leetcode.com/problems/meeting-rooms-ii | Medium | Min-heap end times |  | [[253. Meeting Rooms II (Go)]] |  |
| Minimum Interval to Include Each Query | https://leetcode.com/problems/minimum-interval-to-include-each-query | Hard | Sort queries + heap |  | [[1851. Minimum Interval to Include Each Query (Go)]] |  |
| Interval List Intersections | https://leetcode.com/problems/interval-list-intersections | Medium | Two pointers |  | [[986. Interval List Intersections (Go)]] |  |

## Math & Geometry

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Rotate Image | https://leetcode.com/problems/rotate-image | Medium | Transpose + reverse |  | [[48. Rotate Image (Go)]] |  |
| Spiral Matrix | https://leetcode.com/problems/spiral-matrix | Medium | Layer traversal |  | [[54. Spiral Matrix (Go)]] |  |
| Set Matrix Zeroes | https://leetcode.com/problems/set-matrix-zeroes | Medium | First row/col markers |  | [[73. Set Matrix Zeroes (Go)]] |  |
| Happy Number | https://leetcode.com/problems/happy-number | Easy | Cycle detection sum squares |  | [[202. Happy Number (Go)]] |  |
| Plus One | https://leetcode.com/problems/plus-one | Easy | Carry propagate |  | [[66. Plus One (Go)]] |  |
| Pow(x, n) | https://leetcode.com/problems/powx-n | Medium | Fast exponentiation |  | [[50. Pow(x, n) (Go)]] |  |
| Multiply Strings | https://leetcode.com/problems/multiply-strings | Medium | Grade-school multiply |  | [[43. Multiply Strings (Go)]] |  |
| Detect Squares (Optional extension) | https://leetcode.com/problems/detect-squares | Medium | Count points by x |  | [[2013. Detect Squares (Go)]] |  |

## Bit Manipulation

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Single Number | https://leetcode.com/problems/single-number | Easy | XOR pairs |  | [[136. Single Number (Go)]] |  |
| Number of 1 Bits | https://leetcode.com/problems/number-of-1-bits | Easy | n &= n-1 loop |  | [[191. Number of 1 Bits (Go)]] |  |
| Counting Bits | https://leetcode.com/problems/counting-bits | Easy | dp i&(i-1) +1 |  | [[338. Counting Bits (Go)]] |  |
| Reverse Bits | https://leetcode.com/problems/reverse-bits | Easy | Shift accumulate |  | [[190. Reverse Bits (Go)]] |  |
| Missing Number | https://leetcode.com/problems/missing-number | Easy | XOR indices+values |  | [[268. Missing Number (Go)]] |  |
| Sum of Two Integers | https://leetcode.com/problems/sum-of-two-integers | Medium | Bit add w/o + |  | [[371. Sum of Two Integers (Go)]] |  |
| Bitwise AND of Numbers Range | https://leetcode.com/problems/bitwise-and-of-numbers-range | Medium | Common prefix shift |  | [[201. Bitwise AND of Numbers Range (Go)]] |  |

## Extended / Additional (If Roadmap Expanded)

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Next Greater Element I | https://leetcode.com/problems/next-greater-element-i | Easy | Stack map |  | [[496. Next Greater Element I (Go)]] |  |
| Next Greater Element II | https://leetcode.com/problems/next-greater-element-ii | Medium | Circular stack |  | [[503. Next Greater Element II (Go)]] |  |
| 4Sum | https://leetcode.com/problems/4sum | Medium | k-sum reduction |  | [[18. 4Sum (Go)]] |  |
| Top K Frequent Words | https://leetcode.com/problems/top-k-frequent-words | Medium | Heap + lexical |  | [[692. Top K Frequent Words (Go)]] |  |
| Dijkstra Variants (Shortest Path to Get All Keys) | https://leetcode.com/problems/shortest-path-to-get-all-keys | Hard | BFS state bitmask |  | [[864. Shortest Path to Get All Keys (Go)]] |  |
| Word Break II | https://leetcode.com/problems/word-break-ii | Hard | DFS with memo |  | [[140. Word Break II (Go)]] |  |
| Longest Palindromic Subsequence | https://leetcode.com/problems/longest-palindromic-subsequence | Medium | Reverse LCS or dp[i][j] |  | [[516. Longest Palindromic Subsequence (Go)]] |  |
| Random Pick with Weight | https://leetcode.com/problems/random-pick-with-weight | Medium | Prefix + binary search |  | [[528. Random Pick with Weight (Go)]] |  |
| Advantage Shuffle | https://leetcode.com/problems/advantage-shuffle | Medium | Sort & assign |  | [[870. Advantage Shuffle (Go)]] |  |
