**什么时候可以想到用DP**  
1. 计数/方式数
- 有多少种方式走到右下角
- 有多少种方法选出k个数使得和是Sum
2. 求最大最小值
- 从左上角走到右下角路径的最大数字和
- 最长上升子序列长度
3. 求可行性
- 取石子游戏,先手是否必胜
- 能不能选出k个数使得和是Sum

**DP的思考过程**  
* Step1：确定状态  
  * 最后一步
  * 子问题 
 
* Step2：转移方程  
* Step3: 初始条件和边界情况
* Step4: 计算顺序    
  * 确保可以利用之前的计算结果  

### 空间优化  
用滚动数组实现  
e.g  f[i][j] = min{f[i-1][j], f[i][j-1]} + A[i][j]
计算第i行时,只需要第i行和第i-1行的f。 所以,只需要保存两行的f值。


• 坐标型动态规划

• 序列型动态规划
给定一个序列，动态规划方程f[i]中的下标i表示前i个元素a[0], a[1], ..., a[i-1]的某种性质
– 坐标型的f[i]表示以ai
初始化中,f[0]表示空序列的性质
– 坐标型动态规划的初始条件f[0]就是指以a0为结尾的子序列的性质

为结尾的某种性质
• 划分性动态规划

**题目**
- Length of Longest Subsequence( first increasing then decreasing). 
- Largest area of rectangle with permutations. 
- 91. Decode Ways. 
70. Climbing Stairs
