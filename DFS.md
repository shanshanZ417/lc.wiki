Divide & Conquer:
用recursion形式，一般有返回值，把大问题分解成小问题，每个问题返回答案，最后组成答案。



# Tree
[100. Same Tree]
[104. Maximum Depth of Binary Tree](#104-maximum-depth-of-binary-tree)
[108. Convert Sorted Array to Binary Search Tree]
# Graph
[200. Number of Islands](https://github.com/shanshanZ417/lc/wiki/Union-Find#200-number-of-islands)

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