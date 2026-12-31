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
| Valid Anagram                | https://leetcode.com/problems/valid-anagram                | Easy       | Frequency count                | [[242. Valid Anagram]]                |                                  | 2026.12.31 |
| Two Sum                      | https://leetcode.com/problems/two-sum                      | Easy       | Hash map complement            | [[1. Two Sum]]                        |                                  |            |
| Group Anagrams               | https://leetcode.com/problems/group-anagrams               | Medium     | Sorted key / count signature   | [[49. Group Anagrams]]                |                                  |            |
| Top K Frequent Elements      | https://leetcode.com/problems/top-k-frequent-elements      | Medium     | Bucket / heap                  | [[347. Top K Frequent Elements]]      |                                  |            |
| Encode and Decode Strings    | https://leetcode.com/problems/encode-and-decode-strings    | Medium     | Custom delimiter length-prefix |                                       |                                  |            |
| Product of Array Except Self | https://leetcode.com/problems/product-of-array-except-self | Medium     | Prefix & suffix pass           | [[238. Product of Array Except Self]] |                                  |            |
| Valid Sudoku                 | https://leetcode.com/problems/valid-sudoku                 | Medium     | Set constraints (row/col/box)  | [[36. Valid Sudoku]]                  |                                  |            |
| Longest Consecutive Sequence | https://leetcode.com/problems/longest-consecutive-sequence | Medium     | Hash set starts                | [[128. Longest Consecutive Sequence]] |                                  |            |

## Two Pointers

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Valid Palindrome | https://leetcode.com/problems/valid-palindrome | Easy | Filter + inward scan |  |  |  |
| Two Sum II - Input Array Is Sorted | https://leetcode.com/problems/two-sum-ii-input-array-is-sorted | Medium | Opposite pointers | [[167. Two Sum II - Input Array Is Sorted]] |  |  |
| 3Sum | https://leetcode.com/problems/3sum | Medium | Sort + skip duplicates | [[15. 3Sum]] |  |  |
| Container With Most Water | https://leetcode.com/problems/container-with-most-water | Medium | Move smaller pointer | [[11. Container With Most Water]] |  |  |
| Trapping Rain Water | https://leetcode.com/problems/trapping-rain-water | Hard | Two pointer / prefix maxima | [[42. Trapping Rain Water (接雨水)]] |  |  |

## Sliding Window

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Best Time to Buy and Sell Stock | https://leetcode.com/problems/best-time-to-buy-and-sell-stock | Easy | Track min so far | [[121. Best Time to Buy and Sell Stock (買賣股票的最佳時機)]] |  |  |
| Longest Substring Without Repeating Characters | https://leetcode.com/problems/longest-substring-without-repeating-characters | Medium | Window + index map | [[3. Longest Substring Without Repeating Characters]] |  |  |
| Longest Repeating Character Replacement | https://leetcode.com/problems/longest-repeating-character-replacement | Medium | Window + max count | [[424. Longest Repeating Character Replacement]] |  |  |
| Minimum Window Substring | https://leetcode.com/problems/minimum-window-substring | Hard | Expand/contract counts | [[76. Minimum Window Substring]] |  |  |
| Sliding Window Maximum | https://leetcode.com/problems/sliding-window-maximum | Hard | Monotonic deque |  |  |  |

## Stack

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Valid Parentheses | https://leetcode.com/problems/valid-parentheses | Easy | Stack matching | [[20. Valid Parentheses]] |  |  |
| Min Stack | https://leetcode.com/problems/min-stack | Medium | Track min per node |  |  |  |
| Evaluate Reverse Polish Notation | https://leetcode.com/problems/evaluate-reverse-polish-notation | Medium | Stack ops |  |  |  |
| Generate Parentheses | https://leetcode.com/problems/generate-parentheses | Medium | Backtrack counts | [[22. Generate Parentheses]] |  |  |
| Daily Temperatures | https://leetcode.com/problems/daily-temperatures | Medium | Monotonic stack | [[739. Daily Temperatures]] |  |  |
| Car Fleet | https://leetcode.com/problems/car-fleet | Medium | Sort by position / stack times | [[853. Car Fleet]] |  |  |
| Largest Rectangle in Histogram | https://leetcode.com/problems/largest-rectangle-in-histogram | Hard | Monotonic stack sentinel | [[84. Largest Rectangle in Histogram]] |  |  |

## Binary Search

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Binary Search | https://leetcode.com/problems/binary-search | Easy | Classic template |  |  |  |
| Search a 2D Matrix | https://leetcode.com/problems/search-a-2d-matrix | Medium | Flatten / 2-phase | [[74. Search a 2D Matrix]] |  |  |
| Koko Eating Bananas | https://leetcode.com/problems/koko-eating-bananas | Medium | Search speed | [[875. Koko Eating Bananas]] |  |  |
| Find Minimum in Rotated Sorted Array | https://leetcode.com/problems/find-minimum-in-rotated-sorted-array | Medium | Compare mid vs right | [[153. Find Minimum in Rotated Sorted Array - 二分法邊界差異]] |  |  |
| Search in Rotated Sorted Array | https://leetcode.com/problems/search-in-rotated-sorted-array | Medium | Determine sorted half | [[33. Search in Rotated Sorted Array]] |  |  |
| Time Based Key-Value Store | https://leetcode.com/problems/time-based-key-value-store | Medium | Store list + bs |  |  |  |
| Median of Two Sorted Arrays | https://leetcode.com/problems/median-of-two-sorted-arrays | Hard | Partition halves |  |  |  |

## Linked List

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Reverse Linked List | https://leetcode.com/problems/reverse-linked-list | Easy | Iterative pointer flip | [[206. Reverse a Linked List]] |  |  |
| Merge Two Sorted Lists | https://leetcode.com/problems/merge-two-sorted-lists | Easy | Dummy head merge |  |  |  |
| Reorder List | https://leetcode.com/problems/reorder-list | Medium | Split + reverse + weave |  |  |  |
| Remove Nth Node From End of List | https://leetcode.com/problems/remove-nth-node-from-end-of-list | Medium | Two pointers gap | [[19. Remove Nth Node From End Of List]] |  |  |
| Copy List with Random Pointer | https://leetcode.com/problems/copy-list-with-random-pointer | Medium | Interweave clone nodes | [[138. Copy List with Random Pointer]] |  |  |
| Add Two Numbers | https://leetcode.com/problems/add-two-numbers | Medium | Carry addition | [[2. Add Two Numbers]] |  |  |
| Linked List Cycle | https://leetcode.com/problems/linked-list-cycle | Easy | Floyd detect | [[141. Linked List Cycle]] |  |  |
| Find the Duplicate Number | https://leetcode.com/problems/find-the-duplicate-number | Medium | Cycle detection / binary search | [[287. Find the Duplicate Number]] |  |  |
| LRU Cache | https://leetcode.com/problems/lru-cache | Medium | Hash map + DLL |  |  |  |
| Merge k Sorted Lists | https://leetcode.com/problems/merge-k-sorted-lists | Hard | Heap or divide | [[23. Merge K Sorted Lists]] |  |  |
| Reverse Nodes in k-Group | https://leetcode.com/problems/reverse-nodes-in-k-group | Hard | Segment reversal |  |  |  |

## Trees

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Invert Binary Tree | https://leetcode.com/problems/invert-binary-tree | Easy | Swap children | [[226. Invert Binary Tree]] |  |  |
| Maximum Depth of Binary Tree | https://leetcode.com/problems/maximum-depth-of-binary-tree | Easy | DFS depth |  |  |  |
| Diameter of Binary Tree | https://leetcode.com/problems/diameter-of-binary-tree | Easy | Track max path at node | [[543. Diameter of Binary Tree (二元樹的直徑)]] |  |  |
| Balanced Binary Tree | https://leetcode.com/problems/balanced-binary-tree | Easy | Height = -1 signals unbalanced | [[110. Balanced Binary Tree]] |  |  |
| Same Tree | https://leetcode.com/problems/same-tree | Easy | DFS compare | [[100. Same Tree]] |  |  |
| Subtree of Another Tree | https://leetcode.com/problems/subtree-of-another-tree | Easy | Same tree check at matches | [[572. Subtree of Another Tree]] |  |  |
| Lowest Common Ancestor of a BST | https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree | Medium | BST path compare | [[235. Lowest Common Ancestor of BST]] |  |  |
| Binary Tree Level Order Traversal | https://leetcode.com/problems/binary-tree-level-order-traversal | Medium | BFS queue |  |  |  |
| Binary Tree Right Side View | https://leetcode.com/problems/binary-tree-right-side-view | Medium | BFS last or DFS depth first right |  |  |  |
| Count Good Nodes in Binary Tree | https://leetcode.com/problems/count-good-nodes-in-binary-tree | Medium | Carry max so far |  |  |  |
| Validate Binary Search Tree | https://leetcode.com/problems/validate-binary-search-tree | Medium | Min/max bounds | [[98. Validate Binary Search Tree]] |  |  |
| Kth Smallest Element in a BST | https://leetcode.com/problems/kth-smallest-element-in-a-bst | Medium | Inorder count | [[230. Kth Smallest Element in a BST]] |  |  |
| Construct Binary Tree from Preorder and Inorder Traversal | https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal | Medium | Recursion splitting | [[105. Construct Binary Tree from Preorder and Inorder Traversal]] |  |  |
| Binary Tree Maximum Path Sum | https://leetcode.com/problems/binary-tree-maximum-path-sum | Hard | Max gain from children |  |  |  |
| Serialize and Deserialize Binary Tree | https://leetcode.com/problems/serialize-and-deserialize-binary-tree | Hard | BFS or DFS format |  |  |  |

## Tries

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Implement Trie (Prefix Tree) | https://leetcode.com/problems/implement-trie-prefix-tree | Medium | Node dict children | [[208. Implement Trie (Prefix Tree)]] |  |  |
| Design Add and Search Words Data Structure | https://leetcode.com/problems/design-add-and-search-words-data-structure | Medium | '.' wildcard DFS | [[211. Design Add and Search Words Data Structure]] |  |  |
| Word Search II | https://leetcode.com/problems/word-search-ii | Hard | Board backtrack + trie prune |  |  |  |

## Heap / Priority Queue

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Kth Largest Element in a Stream | https://leetcode.com/problems/kth-largest-element-in-a-stream | Easy | Min-heap size k |  |  |  |
| Last Stone Weight | https://leetcode.com/problems/last-stone-weight | Easy | Max-heap combine |  |  |  |
| K Closest Points to Origin | https://leetcode.com/problems/k-closest-points-to-origin | Medium | Heap / quickselect |  |  |  |
| Kth Largest Element in an Array | https://leetcode.com/problems/kth-largest-element-in-an-array | Medium | Quickselect or heap |  |  |  |
| Task Scheduler | https://leetcode.com/problems/task-scheduler | Medium | Greedy counts + idle calc |  |  |  |
| Design Twitter | https://leetcode.com/problems/design-twitter | Medium | Min-heap merge streams |  |  |  |
| Find Median from Data Stream | https://leetcode.com/problems/find-median-from-data-stream | Hard | Two heaps balance |  |  |  |

## Backtracking

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Subsets | https://leetcode.com/problems/subsets | Medium | Decision include/exclude |  |  |  |
| Combination Sum | https://leetcode.com/problems/combination-sum | Medium | Reuse candidates |  |  |  |
| Permutations | https://leetcode.com/problems/permutations | Medium | Swap / used array |  |  |  |
| Subsets II | https://leetcode.com/problems/subsets-ii | Medium | Skip duplicates |  |  |  |
| Combination Sum II | https://leetcode.com/problems/combination-sum-ii | Medium | Single use candidates | [[40. Combination Sum II]] |  |  |
| Word Search | https://leetcode.com/problems/word-search | Medium | DFS board marking |  |  |  |
| Palindrome Partitioning | https://leetcode.com/problems/palindrome-partitioning | Medium | Expand check prefix |  |  |  |
| Letter Combinations of a Phone Number | https://leetcode.com/problems/letter-combinations-of-a-phone-number | Medium | Digit mapping recursion |  |  |  |
| N-Queens | https://leetcode.com/problems/n-queens | Hard | Columns/diag sets |  |  |  |
| Sudoku Solver | https://leetcode.com/problems/sudoku-solver | Hard | Constraint sets |  |  |  |

## Graphs

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Number of Islands | https://leetcode.com/problems/number-of-islands | Medium | DFS/BFS flood | [[200. Number of Islands]] |  |  |
| Clone Graph | https://leetcode.com/problems/clone-graph | Medium | Map old->new | [[133. Clone Graph]] |  |  |
| Max Area of Island | https://leetcode.com/problems/max-area-of-island | Medium | DFS counting |  |  |  |
| Pacific Atlantic Water Flow | https://leetcode.com/problems/pacific-atlantic-water-flow | Medium | Reverse flow BFS/DFS |  |  |  |
| Surrounded Regions | https://leetcode.com/problems/surrounded-regions | Medium | Border escape mark |  |  |  |
| Rotting Oranges | https://leetcode.com/problems/rotting-oranges | Medium | Multi-source BFS |  |  |  |
| Walls and Gates | https://leetcode.com/problems/walls-and-gates | Medium | Multi-source BFS distances |  |  |  |
| Course Schedule | https://leetcode.com/problems/course-schedule | Medium | Detect cycle (DFS / indegree) | [[207. Course Schedule]] |  |  |
| Course Schedule II | https://leetcode.com/problems/course-schedule-ii | Medium | Topological order |  |  |  |
| Graph Valid Tree | https://leetcode.com/problems/graph-valid-tree | Medium | n-1 edges + no cycle |  |  |  |
| Number of Connected Components in an Undirected Graph | https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph | Medium | Union find / DFS |  |  |  |

## Advanced Graphs

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Reconstruct Itinerary | https://leetcode.com/problems/reconstruct-itinerary | Hard | Hierholzer Eulerian path |  |  |  |
| Min Cost to Connect All Points | https://leetcode.com/problems/min-cost-to-connect-all-points | Medium | Prim MST |  |  |  |
| Network Delay Time | https://leetcode.com/problems/network-delay-time | Medium | Dijkstra |  |  |  |
| Swim in Rising Water | https://leetcode.com/problems/swim-in-rising-water | Hard | Min-heap BFS |  |  |  |
| Alien Dictionary | https://leetcode.com/problems/alien-dictionary | Hard | Topo order from edges |  |  |  |
| Cheapest Flights Within K Stops | https://leetcode.com/problems/cheapest-flights-within-k-stops | Medium | Bellman-Ford layering |  |  |  |
| Redundant Connection | https://leetcode.com/problems/redundant-connection | Medium | Union find detect cycle |  |  |  |
| Course Schedule III | https://leetcode.com/problems/course-schedule-iii | Hard | Sort by end + max-heap durations |  |  |  |

## 1-D Dynamic Programming

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Climbing Stairs | https://leetcode.com/problems/climbing-stairs | Easy | Fib style |  |  |  |
| Min Cost Climbing Stairs | https://leetcode.com/problems/min-cost-climbing-stairs | Easy | dp[i] cost to reach |  |  |  |
| House Robber | https://leetcode.com/problems/house-robber | Medium | Rolling include/exclude |  |  |  |
| House Robber II | https://leetcode.com/problems/house-robber-ii | Medium | Circle split two runs |  |  |  |
| Longest Palindromic Substring | https://leetcode.com/problems/longest-palindromic-substring | Medium | Expand centers |  |  |  |
| Palindromic Substrings | https://leetcode.com/problems/palindromic-substrings | Medium | Expand centers count | [[647. Palindromic Substrings]] |  |  |
| Decode Ways | https://leetcode.com/problems/decode-ways | Medium | dp[i] from last one/two |  |  |  |
| Coin Change | https://leetcode.com/problems/coin-change | Medium | Min coins dp |  |  |  |
| Maximum Product Subarray | https://leetcode.com/problems/maximum-product-subarray | Medium | Track max & min |  |  |  |
| Word Break | https://leetcode.com/problems/word-break | Medium | dp cut points |  |  |  |
| Longest Increasing Subsequence | https://leetcode.com/problems/longest-increasing-subsequence | Medium | Patience piles |  |  |  |
| Partition Equal Subset Sum | https://leetcode.com/problems/partition-equal-subset-sum | Medium | 1-D knap boolean |  |  |  |
| Maximum Subarray | https://leetcode.com/problems/maximum-subarray | Easy | Kadane | [[53. Maximum Subarray]] |  |  |
| Jump Game | https://leetcode.com/problems/jump-game | Medium | Greedy reachable |  |  |  |
| Jump Game II | https://leetcode.com/problems/jump-game-ii | Medium | Layer greedy jumps |  |  |  |

## 2-D Dynamic Programming

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Unique Paths | https://leetcode.com/problems/unique-paths | Medium | Combinatorial / dp grid |  |  |  |
| Longest Common Subsequence | https://leetcode.com/problems/longest-common-subsequence | Medium | 2D dp match/skip |  |  |  |
| Best Time to Buy and Sell Stock with Cooldown | https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown | Medium | State machine |  |  |  |
| Coin Change II | https://leetcode.com/problems/coin-change-ii | Medium | Ways accumulation |  |  |  |
| Target Sum | https://leetcode.com/problems/target-sum | Medium | Offset sum dp |  |  |  |
| Interleaving String | https://leetcode.com/problems/interleaving-string | Medium | dp[i][j] prefix | [[97. Interleaving String]] |  |  |
| Longest Increasing Path in a Matrix | https://leetcode.com/problems/longest-increasing-path-in-a-matrix | Hard | DFS memo |  |  |  |
| Distinct Subsequences | https://leetcode.com/problems/distinct-subsequences | Hard | 2D dp transitions |  |  |  |
| Edit Distance | https://leetcode.com/problems/edit-distance | Medium | Insert/delete/replace |  |  |  |
| Burst Balloons | https://leetcode.com/problems/burst-balloons | Hard | Interval DP |  |  |  |
| Regular Expression Matching | https://leetcode.com/problems/regular-expression-matching | Hard | dp with '*' '.' |  |  |  |
| Maximal Rectangle | https://leetcode.com/problems/maximal-rectangle | Hard | Histogram per row |  |  |  |

## Greedy

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Maximum Subarray | https://leetcode.com/problems/maximum-subarray | Easy | Kadane reuse | [[53. Maximum Subarray]] |  |  |
| Jump Game | https://leetcode.com/problems/jump-game | Medium | Furthest reach |  |  |  |
| Jump Game II | https://leetcode.com/problems/jump-game-ii | Medium | BFS layer greedy |  |  |  |
| Gas Station | https://leetcode.com/problems/gas-station | Medium | Single pass reset start |  |  |  |
| Hand of Straights | https://leetcode.com/problems/hand-of-straights | Medium | Ordered map counts |  |  |  |
| Merge Triplets to Form Target Triplet | https://leetcode.com/problems/merge-triplets-to-form-target-triplet | Medium | Track dominated triples |  |  |  |
| Partition Labels | https://leetcode.com/problems/partition-labels | Medium | Last occurrence boundaries |  |  |  |
| Valid Parenthesis String | https://leetcode.com/problems/valid-parenthesis-string | Medium | Range of open count |  |  |  |

## Intervals

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Insert Interval | https://leetcode.com/problems/insert-interval | Medium | Merge on insert |  |  |  |
| Merge Intervals | https://leetcode.com/problems/merge-intervals | Medium | Sort + merge accumulate | [[56. Merge Intervals]] |  |  |
| Non-overlapping Intervals | https://leetcode.com/problems/non-overlapping-intervals | Medium | Greedy end keep | [[435. Non-overlapping Intervals]] |  |  |
| Meeting Rooms | https://leetcode.com/problems/meeting-rooms | Easy | Sort + check overlap |  |  |  |
| Meeting Rooms II | https://leetcode.com/problems/meeting-rooms-ii | Medium | Min-heap end times |  |  |  |
| Minimum Interval to Include Each Query | https://leetcode.com/problems/minimum-interval-to-include-each-query | Hard | Sort queries + heap |  |  |  |
| Interval List Intersections | https://leetcode.com/problems/interval-list-intersections | Medium | Two pointers |  |  |  |

## Math & Geometry

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Rotate Image | https://leetcode.com/problems/rotate-image | Medium | Transpose + reverse |  |  |  |
| Spiral Matrix | https://leetcode.com/problems/spiral-matrix | Medium | Layer traversal |  |  |  |
| Set Matrix Zeroes | https://leetcode.com/problems/set-matrix-zeroes | Medium | First row/col markers |  |  |  |
| Happy Number | https://leetcode.com/problems/happy-number | Easy | Cycle detection sum squares |  |  |  |
| Plus One | https://leetcode.com/problems/plus-one | Easy | Carry propagate |  |  |  |
| Pow(x, n) | https://leetcode.com/problems/powx-n | Medium | Fast exponentiation |  |  |  |
| Multiply Strings | https://leetcode.com/problems/multiply-strings | Medium | Grade-school multiply |  |  |  |
| Detect Squares (Optional extension) | https://leetcode.com/problems/detect-squares | Medium | Count points by x |  |  |  |

## Bit Manipulation

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Single Number | https://leetcode.com/problems/single-number | Easy | XOR pairs |  |  |  |
| Number of 1 Bits | https://leetcode.com/problems/number-of-1-bits | Easy | n &= n-1 loop |  |  |  |
| Counting Bits | https://leetcode.com/problems/counting-bits | Easy | dp i&(i-1) +1 |  |  |  |
| Reverse Bits | https://leetcode.com/problems/reverse-bits | Easy | Shift accumulate |  |  |  |
| Missing Number | https://leetcode.com/problems/missing-number | Easy | XOR indices+values |  |  |  |
| Sum of Two Integers | https://leetcode.com/problems/sum-of-two-integers | Medium | Bit add w/o + |  |  |  |
| Bitwise AND of Numbers Range | https://leetcode.com/problems/bitwise-and-of-numbers-range | Medium | Common prefix shift |  |  |  |

## Extended / Additional (If Roadmap Expanded)

| Problem | LeetCode | Difficulty | Key Points | Python 參考 | Go 筆記 | Progress |
| --- | --- | --- | --- | --- | --- | --- |
| Next Greater Element I | https://leetcode.com/problems/next-greater-element-i | Easy | Stack map |  |  |  |
| Next Greater Element II | https://leetcode.com/problems/next-greater-element-ii | Medium | Circular stack |  |  |  |
| 4Sum | https://leetcode.com/problems/4sum | Medium | k-sum reduction |  |  |  |
| Top K Frequent Words | https://leetcode.com/problems/top-k-frequent-words | Medium | Heap + lexical |  |  |  |
| Dijkstra Variants (Shortest Path to Get All Keys) | https://leetcode.com/problems/shortest-path-to-get-all-keys | Hard | BFS state bitmask |  |  |  |
| Word Break II | https://leetcode.com/problems/word-break-ii | Hard | DFS with memo |  |  |  |
| Longest Palindromic Subsequence | https://leetcode.com/problems/longest-palindromic-subsequence | Medium | Reverse LCS or dp[i][j] |  |  |  |
| Random Pick with Weight | https://leetcode.com/problems/random-pick-with-weight | Medium | Prefix + binary search |  |  |  |
| Advantage Shuffle | https://leetcode.com/problems/advantage-shuffle | Medium | Sort & assign |  |  |  |
