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
> **Trick**
> 1. 检查duplicate number: 1⃣️update i 本身 2⃣️跳过duplicate number
> 2. update boundary即可，不用update中间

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