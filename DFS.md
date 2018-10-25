Divide & Conquer:
用recursion形式，一般有返回值，把大问题分解成小问题，每个问题返回答案，最后组成答案。



# Tree
[100. Same Tree]
[101. Symmetric Tree]
[104. Maximum Depth of Binary Tree](#104-maximum-depth-of-binary-tree)
[105. Construct Binary Tree from Preorder and Inorder Traversal]
[108. Convert Sorted Array to Binary Search Tree]
[116. Populating Next Right Pointers in Each Node]
[124. Binary Tree Maximum Path Sum]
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

### 105. Construct Binary Tree from Preorder and Inorder Traversal
* Sol 1: DFS(Recursion)
```
class Solution {
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        return helper(0, 0, inorder.length - 1, preorder, inorder);
    }
    private TreeNode helper(int root, int start, int end, int[] preorder, int[] inorder) {
        if (start > end) {
            return null;
        }
        TreeNode cur = new TreeNode(preorder[root]);
        int index = start;
        for (int i = start; i <= end; i++) {
            if (inorder[i] == cur.val) {
                index = i;
                break;
            }
        }
        cur.left = helper(root + 1, start, index - 1, preorder, inorder);
        cur.right = helper(root + index - start + 1, index + 1, end, preorder, inorder);
        return cur;
    }
}
```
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
### 116. Populating Next Right Pointers in Each Node
* Sol 1: DFS(Recursion)
```
public class Solution {
    public void connect(TreeLinkNode root) {
        if (root == null) {
            return;
        }
        if (root.left != null) {
            root.left.next = root.right;
            if (root.next != null) {
                root.right.next = root.next.left;
            }
        }
        connect(root.left);
        connect(root.right);
    }
}
```
* Sol 2: Iterative
public class Solution {
    public void connect(TreeLinkNode root) {
        if (root == null) {
            return;
        }
        TreeLinkNode head = root;
        TreeLinkNode cur = root;
        while (head.left != null) {
          cur = head;
          while (cur != null) {
            cur.left.next = cur.right;
            if (cur.next != null) {
              cur.right.next = cur.next.left;
            } else {
              cur.right.next = null;
            }
            cur = cur.next;
          }
            head = head.left;
        }
    }
}
```
* Sol 3: Iterative(with Queue)
```
public class Solution {
    public void connect(TreeLinkNode root) {
        if (root == null) {
        	return;
        }
       	Queue<TreeLinkNode> queue = new LinkedList<>();
       	queue.offer(root);
       	while (!queue.isEmpty()) {
       		int size = queue.size();
       		TreeLinkNode prev = null;
       		while (size > 0) {
       			TreeLinkNode cur = queue.poll();
       			if (prev != null) {
       				prev.next = cur;                        
       			}
       			if (cur.left != null) {
       				queue.offer(cur.left);
       			}
       			if (cur.right != null) {
       				queue.offer(cur.right);
       			}
       			prev = cur;
       			size--;
       		}
       		prev.right = null;
       	}
    }
}
```

### 124. Binary Tree Maximum Path Sum
* Sol 1: Divide& Conquer
```
class Solution {
    int max = Integer.MIN_VALUE;
    public int maxPathSum(TreeNode root) {
        helper(root);
        return max;
    }
    private int helper(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int left = Math.max(0, helper(root.left));  
        int right = Math.max(0, helper(root.right));
        int cur = left + right + root.val;
        max = Math.max(cur, max);
        return Math.max(left, right) + root.val;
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