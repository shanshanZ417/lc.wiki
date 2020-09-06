**Backtracking, recursion, dfs, dp之间关系**  
https://www.zhihu.com/question/266403334   
Backtracking is a more general purpose algorithm.  
Depth-First search is a specific form of backtracking related to searching tree structures.  
One starts at the root (selecting some node as the root in the graph case) and explores as far as possible along each branch before backtracking.  
Backtracking, though, can be used on any type of structure where portions of the domain can be eliminated - whether or not it is a logical tree.   

最短路径
简单图 → BFS
复杂图 → Dijkstra, SPFA(一般面试不考这个)

最长路径
图可以分层 → Dynamic Programming
不可以分层 → DFS

# DFS
**基本概念**  

**判断条件**（什么时候使用DFS)  
`让你找到所有方案的题目 `  

除了二叉树外，所有dfs基本可以分为： 
* 枚举型 
  * 排列
  * 组合 Combination
    * “求满足条件的所有组合”
    * 组合中元素顺序无关
    * Time complexity：2^n
* 分治型（二叉树）  
 stack是非递归实现DFS的主要数据结构

**实现**  
基本都可以用recursion解决

### 题目
* 基础枚举型DFS  
[17. Letter Combinations of a Phone Number]  
[39. Combination Sum]
[40. Combination Sum II]
[46. Permutations]
[47. Permutations II]
[51. N-Queens]
[78. Subsets]
[90. Subsets II]
[131. Palindrome Partitioning]

* 枚举型DFS（需要中间状态记录）  
[282. Expression Add Operators]

* 需要prunning的（否则会TLE）  
[425. Word Squares]

* 需要DP或者memorialization的（否则会TLE）  
[131. Palindrome Partitioning]不用dp也能过。
[377. Combination Sum IV]

* 骚瞎了 BFS + DFS  
[126. Word Ladder II]

# BFS 
**判断条件**（什么时候使用BFS)  
* 图的遍历 Traversal in Graph
  * 层级遍历 Level Order Traversal 
  * 由点及面 Connected Component
  * Serialization & Deserialization
  * 拓扑排序 Topological Sorting
* 最短路径 Shortest Path in Simple Graph
  * 仅限简单图求最短路径:即,图中每条边长度都是1,或者边长都相等
  * 复杂图 → Dijkstra, SPFA
* 非递归的方式找所有方案 Iteration solution for all possible results

Queue 的基本作用就是用来做BFS

### 题目
* 权值为1的shortest path  
[127. Word Ladder]
[286. Walls and Gates]


* 连通性问题
[207. Course Schedule]
[210. Course Schedule II]

* 树的层级遍历
[102. Binary Tree Level Order Traversal]
[107. Binary Tree Level Order Traversal II]
[103. Binary Tree Zigzag Level Order Traversal]

* 比较特殊的一道BFS
[133. Clone Graph]

* Serialization (BFS & DFS都无所谓)


* BFS & DFS都无所谓的（基本我是用DFS写）
[130. Surrounded Regions]
[200. Number of Islands]

* BFS & DFS & UF都无所谓的（基本我是用UF写, 涉及到xxx和xxx有没有关系，是不是一国的）
[305. Number of Islands II]
[261. Graph Valid Tree]

# DP  
DP 有两种实现方式
- 递推
- 记忆化搜索
