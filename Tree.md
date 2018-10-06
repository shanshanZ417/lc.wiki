[94. Binary Tree Inorder Traversal](#94-binary-tree-inorder-traversal)
<br>[102. Binary Tree Level Order Traversal](#102-binary-tree-level-order-traversal)
<br>[❤ 103. Binary Tree Zigzag Level Order Traversal](#103-binary-tree-zigzag-level-order-traversal)
<br>[105. Construct Binary Tree from Preorder and Inorder Traversal](#105-construct-binary-tree-from-preorder-and-inorder-traversale)
<br>[106. Construct Binary Tree from Inorder and Postorder Traversal](#106-construct-binary-tree-from-inorder-and-postorder-traversal)
<br>[107. Binary Tree Level Order Traversal II](#107-binary-tree-level-order-traversal-iI)
<br>[144. Binary Tree Preorder Traversal](#144-binary-tree-preorder-traversal)
<br>[145. Binary Tree Postorder Traversal](#145-binary-tree-postorder-traversal)
<br>[889. Construct Binary Tree from Preorder and Postorder Traversal](#889-construct-binary-tree-from-preorder-and-postorder-traversal)

### 94. Binary Tree Inorder Traversal
* Sol 1: Recursion
```
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        helper(root, result);
        return result;
    }
    private void helper(TreeNode node, List<Integer> result) {
        if (node == null) {
            return;
        }
        helper(node.left, result);
        result.add(node.val);
        helper(node.right, result);
    }
}
```
* Sol 2: Iteratively
```
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        Deque<TreeNode> stack = new LinkedList<>();
        TreeNode cur = root;
        while (cur != null || !stack.isEmpty()) {
            while (cur != null) {
                stack.offerLast(cur);
                cur = cur.left;
            }
            cur = stack.pollLast();
            result.add(cur.val);
            cur = cur.right;
        }
        return result;

    }
    
}
```

### 102. Binary Tree Level Order Traversal

Sol 1: BFS(Queue)
```
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            int size = queue.size();
            List<Integer> list = new ArrayList<>();
            for (int i = 0; i < size; i++) {
                TreeNode cur = queue.poll();
                list.add(cur.val);
                if (cur.left != null) {
                    queue.offer(cur.left);
                }
                if (cur.right != null) {
                    queue.offer(cur.right);
                }
            }
            result.add(list);
        }
        return result;
    }
}
```

### 103. Binary Tree Zigzag Level Order Traversal
> **Trick**
> 1. 记得ArrayList有可以用index插值的方法。

* Sol 1: Queue
```
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        int layer = 1;
        while (!queue.isEmpty()) {
            int size = queue.size();
            List<Integer> list = new ArrayList<>();
            for (int i = 0; i < size; i++) {
                TreeNode cur = queue.poll();
                if (layer %2 == 1) {
                    list.add(cur.val);
                } else {
                    list.add(0, cur.val);
                }
                if (cur.left != null) {
                    queue.offer(cur.left);
                }
                if (cur.right != null) {
                    queue.offer(cur.right);
                }
            }
            layer++;
            result.add(list);
        }
        return result;
    }
}
```
* Sol 2: Recursion[❤]不知道算不算个好解法，但是从没想过在这种level的traverse中使用recursion。（但事实上，tree相关的题目/定义都是recursion相关）
```
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        dfs(root, 1, result);
        return result;
    }
    private void dfs(TreeNode node, int layer, List<List<Integer>> result) {
        if (node == null) {
            return;
        }
        if (result.size() < layer) {
            List<Integer> list = new LinkedList<>();
            result.add(list);
        }
        List<Integer> cur = result.get(layer - 1);
        if (layer % 2 == 1) {
            cur.add(node.val);
        } else {
            cur.add(0, node.val);
        }
        dfs(node.left, layer + 1, result);
        dfs(node.right, layer + 1, result);
    }
    
}
```
* Sol 3: 用Deque,我这个解法不是很优化。当时想的是queue/stack都不行，只能根据odd/even layer决定怎么用deque。
```
class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Deque<TreeNode> stack = new LinkedList<>();
        stack.offerLast(root);
        int layer = 1;
        while (!stack.isEmpty()) {
            int size = stack.size();
            List<Integer> list = new ArrayList<>();
            for (int i = 0; i < size; i++) {
                if (layer %2 == 1) {
                    TreeNode cur = stack.pollFirst();
                    list.add(cur.val);
                    if (cur.left != null) {
                        stack.offerLast(cur.left);
                    }
                    if (cur.right != null) {
                        stack.offerLast(cur.right);
                    }
                }   
                if (layer %2 == 0) {
                    TreeNode cur = stack.pollLast();
                    list.add(cur.val);
                    if (cur.right != null) {
                        stack.offerFirst(cur.right);
                    }
                    if (cur.left != null) {
                        stack.offerFirst(cur.left);
                    }
                }
            }
            layer++;
            result.add(list);
        }
        return result;
    }
}
```