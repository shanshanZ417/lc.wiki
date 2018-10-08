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
* Sol 1: BFS(Queue)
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
> 2. 使用ArrayList的index=0插值法时，使用LinkedList作为ArrayList implementation,在开头插值是O(1)。

* Sol 1: Queue
```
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
            List<Integer> list = new LinkedList<>();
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

### 105. Construct Binary Tree from Preorder and Inorder Traversal
* Sol 1: Recursion?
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

### 106. Construct Binary Tree from Inorder and Postorder Traversal
* Sol 1:
```
class Solution {
    public TreeNode buildTree(int[] inorder, int[] postorder) {
        return helper(postorder.length - 1, 0, inorder.length - 1, inorder, postorder);
    }
    private TreeNode helper(int cur, int start, int end, int[] inorder, int[] postorder) {
        if (start > end) {
            return null;
        }
        TreeNode node = new TreeNode(postorder[cur]);
        int index = start;
        for (int i = start; i <= end; i++) {
            if (inorder[i] == node.val) {
                index = i;
                break;
            }
        }
        node.left = helper(cur - end + index - 1, start, index - 1, inorder, postorder);
        node.right = helper(cur - 1, index + 1, end, inorder, postorder);
        return node;
    } 
}
```

### 107. Binary Tree Level Order Traversal II
就是I的reverse。 

### 144. Binary Tree Preorder Traversal
* Sol 1: Recursion
```
class Solution {
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        helper(root, result);
        return result;
    }
    private void helper(TreeNode node, List<Integer> result) {
        if (node == null) {
            return;
        }
        result.add(node.val);
        helper(node.left, result);
        helper(node.right, result);
    }
}
```
* Sol 2: Iteratively 因为顺序是root左右，需要先把root打出来。因此需要存储right，否则我们就无法跟踪right node是啥了（因为他们的parent已经traverse过了没有放在stack中的意义）。
个人认为version2更加符合逻辑。
```
// Version1 - stack存left和right node
class Solution {
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Deque<TreeNode> stack = new LinkedList<>();
        stack.offerLast(root);
        while (!stack.isEmpty()) {
            TreeNode cur = stack.pollLast();
            result.add(cur.val);
            if (cur.right != null) {
                stack.offerLast(cur.right);
            }
            if (cur.left != null) {
                stack.offerLast(cur.left);
            }
        }
        return result;
    }
}

// Version2 - stack只存right node，把left当作cur pointer直接使用。
class Solution {
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        Deque<TreeNode> stack = new LinkedList<>();
        TreeNode cur = root;
        while (cur != null) {
            result.add(cur.val);
            if (cur.right != null) {
                stack.offerLast(cur.right);
            }
            cur = cur.left;
            if (cur == null && !stack.isEmpty()) {
                cur = stack.pollLast();
            }
        }
        return result;
    }
}
```

### 145. Binary Tree Postorder Traversal

* Sol 2: Iteratively 相当于preorder的reverse版本
```
// Version1 - stack存储left和right node
class Solution {
    public List<Integer> postorderTraversal(TreeNode root) {
        LinkedList<Integer> ans = new LinkedList<>();
        Stack<TreeNode> stack = new Stack<>();
        if (root == null) {
            return ans;
        }
        stack.push(root);
        while (!stack.isEmpty()) {
            TreeNode cur = stack.pop();
            ans.addFirst(cur.val);
            if (cur.left != null) {
                stack.push(cur.left);
            }
            if (cur.right != null) {
                stack.push(cur.right);
            } 
        }
        return ans;
    }
}
// Version2- stack只存储left node
class Solution {
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> result = new LinkedList<>();
        Deque<TreeNode> stack = new LinkedList<>();
        TreeNode cur = root;
        while (cur != null) {
            result.add(0, cur.val);
            if (cur.left != null) {
                stack.offerLast(cur.left);
            }
            cur = cur.right;
            if (cur == null && !stack.isEmpty()) {
                cur = stack.pollLast();
            }
        }
        return result;
    }
}
```