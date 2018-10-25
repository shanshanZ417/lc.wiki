Divide & Conquer:
用recursion形式，一般有返回值，把大问题分解成小问题，每个问题返回答案，最后组成答案。



# Tree
[100. Same Tree]
[101. Symmetric Tree]
[104. Maximum Depth of Binary Tree](#104-maximum-depth-of-binary-tree)
[108. Convert Sorted Array to Binary Search Tree]
# Graph
[200. Number of Islands](https://github.com/shanshanZ417/lc/wiki/Union-Find#200-number-of-islands)
[695. Max Area of Island]

# Tree
### 100. Same Tree
* Sol 1: Divide&Conquer 
```
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) {
            return true;
        }
        if (p == null || q == null) {
            return false;
        }
        return p.val == q.val && isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
    }
}
```
### 101. Symmetric Tree
* Sol 1: Divide& Conquer
```
class Solution {
    public boolean isSymmetric(TreeNode root) {
        return root == null ? true : helper(root.left, root.right);
    }
    private boolean helper(TreeNode left, TreeNode right) {
        if (left == null && right == null) {
            return true;
        } else if (left == null || right == null || left.val != right.val) {
            return false;
        }
        return helper(left.left, right.right) && helper(left.right, right.left);
    }
}
```
### 104. Maximum Depth of Binary Tree
* Sol 1: Divide& Conquer
```
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        return Math.max(maxDepth(root.left), maxDepth(root.right)) + 1;
    }
}
```
### 108. Convert Sorted Array to Binary Search Tree 
* Sol 1: Divide& Conquer
```
class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        return helper(0, nums.length - 1, nums);
    }
    private TreeNode helper(int start, int end, int[] nums) {
        if (start > end) {
            return null;
        }
        int mid = start + (end - start) / 2;
        TreeNode node = new TreeNode(nums[mid]);
        node.left = helper(start, mid - 1, nums);
        node.right = helper(mid + 1, end, nums);
        return node;        
    }
}
```
### 110. Balanced Binary Tree
* Sol 1: Bottom-up(Divide& Conquer)
```
class Solution {
    public boolean isBalanced(TreeNode root) {
        return helper(root) == -1 ? false : true;
    }
    private int helper(TreeNode node){
        if (node == null) {
            return 0;
        }
        int left = helper(node.left);
        int right = helper(node.right);
        if (left == -1 || right == -1 || Math.abs(left - right) > 1) {
            return -1;
        }
        return Math.max(left, right) + 1;
    }
}
```
* Sol 2: Top-down-时间复杂度比较高，每次都全部traverse 
```
class Solution {
    public boolean isBalanced(TreeNode root) {
        if (root == null) {
            return true;
        }
        int left = helper(root.left);
        int right = helper(root.right);
        if (Math.abs(left - right) > 1) {
            return false;
        } 
        return isBalanced(root.left) && isBalanced(root.right);
    }
    private int helper(TreeNode node) {
        if (node == null) {
            return 0;
        }
        return Math.max(helper(node.left), helper(node.right)) + 1;
    }
}
```

### 695. Max Area of Island
* Sol 1: DFS (Recursion) 但其实也可用return area不用全局变量
```
class Solution {
    public int area;
    public int maxAreaOfIsland(int[][] grid) {
        if (grid == null || grid.length == 0 || grid[0].length == 0) {
            return 0;
        }
        int max = 0;
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == 1) {
                    area = 0;
                    dfs(grid, i, j);
                    max = Math.max(max, area);
                }
            }
        }
        return max;
    }
    private void dfs(int[][] grid, int x, int y) {
        if (grid[x][y] != 1) {
            return;
        }
        area += 1;
        grid[x][y] = 0;
        int[] xDir = {0, 1, -1, 0};
        int[] yDir = {1, 0, 0, -1};
        for (int i = 0; i < 4; i++) {
            int newX = x + xDir[i];
            int newY = y + yDir[i];
            if (newX >= 0 && newX < grid.length && newY >= 0 && newY < grid[0].length) {
                dfs(grid, newX, newY);
            }
        }
    }
}
```