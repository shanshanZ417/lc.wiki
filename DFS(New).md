## 基本概念
**判断条件**（什么时候使用DFS)

> 让你找到所有方案的题目 

除了二叉树外，所有dfs基本可以分为：
* 排列
* 组合 Combination
  * “求满足条件的所有组合”
  * 组合中元素顺序无关
  * Time complexity：2^n

**实现**
基本都可以用recursion解决


# 题目
基础枚举型DFS
[17. Letter Combinations of a Phone Number]
[39. Combination Sum]
[40. Combination Sum II]
[46. Permutations]
[47. Permutations II]
[51. N-Queens]
[78. Subsets]
[90. Subsets II]
[131. Palindrome Partitioning]

枚举型DFS（需要中间状态记录）
[282. Expression Add Operators]

需要prunning的（否则会TLE）
[425. Word Squares]

需要DP或者memorialization的（否则会TLE）
[131. Palindrome Partitioning]不用dp也能过。
[377. Combination Sum IV]


骚瞎了
BFS + DFS：[126. Word Ladder II]

