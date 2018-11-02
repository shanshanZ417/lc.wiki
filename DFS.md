Divide & Conquer:
用recursion形式，一般有返回值，把大问题分解成小问题，每个问题返回答案，最后组成答案。



# Tree
[100. Same Tree]
[101. Symmetric Tree]
[104. Maximum Depth of Binary Tree](#104-maximum-depth-of-binary-tree)
[108. Convert Sorted Array to Binary Search Tree]
[109. Convert Sorted List to Binary Search Tree]
[111. Minimum Depth of Binary Tree]
[114. Flatten Binary Tree to Linked List]
[116. Populating Next Right Pointers in Each Node]
[124. Binary Tree Maximum Path Sum]
[❤ 199. Binary Tree Right Side View]
<br>
* #### Path sum 
[112. Path Sum](#112-path-sum)
<br>[113. Path Sum II](#113-path-sum-ii)
<br>[437. Path Sum III](#437-pat-sum-iii)
<br>[666. Path Sum IV](#666-path-sum-iv)
<br>[124. Binary Tree Maximum Path Sum](#124-binary-tree-maximum-path-sum)
<br>[192. Sum Root to Leaf Numbers](#192-sum-root-to-leaf-numbers)
<br>[257. Binary Tree Paths](#257-binary-tree-paths)

<br>[437. Path Sum III](#437-pat-sum-iii)

<br>[192. Sum Root to Leaf Numbers](#192-sum-root-to-leaf-numbers)


------------------
<br>[337. House Robber III](#337-house-robber-iii)
# Graph
[113. Clone Graph]
[200. Number of Islands](https://github.com/shanshanZ417/lc/wiki/Union-Find#200-number-of-islands)
[207. Course Schedule] 
[695. Max Area of Island]
# String/ List 
[❤ 332. Reconstruct Itinerary](#332-reconstruct-itinerary)
[339. Nested List Weight Sum]
[394. Decode String]
[690. Employee Importance]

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
### 109. Convert Sorted List to Binary Search Tree
* Sol 1: Divide& Conquer
```
class Solution {
    public TreeNode sortedListToBST(ListNode head) {
       return helper(head, null);
    }   
    private TreeNode helper(ListNode start, ListNode end) {
        if(start==end) return null;
        ListNode slow = start;
        ListNode fast = start;
        while (fast.next != end && fast.next.next != end) {
            slow = slow.next;
            fast = fast.next.next;
        }
        TreeNode node = new TreeNode(slow.val);
        node.left = helper(start, slow);
        node.right = helper(slow.next, end);
        return node;
    }
}
```
* Sol 2: Divide& Conquer-只用原函数recursion，容易错，不如带入start&end
```
class Solution {
    public TreeNode sortedListToBST(ListNode head) {
        if (head == null) {
            return null;
        } 
        ListNode slow = head;
        ListNode fast = head;
        ListNode prev = null;
        while (fast.next != null && fast.next.next != null) {
            prev = slow;
            slow = slow.next;
            fast = fast.next.next;
        }
        TreeNode node = new TreeNode(slow.val);
        if (prev != null) {
            prev.next = null;
        } else {
            head = null;
        }
        node.left = sortedListToBST(head);
        node.right = sortedListToBST(slow.next);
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
### 111. Minimum Depth of Binary Tree
* Sol 1: Divide& Conquer
```
class Solution {
    public int minDepth(TreeNode root) {
        if(root == null) {
            return 0;
        }
        int left = minDepth(root.left);
        int right = minDepth(root.right);
        return (left == 0 || right == 0) ? left + right + 1 : Math.min(left, right) + 1;
    }
}
```

### 114. Flatten Binary Tree to Linked List
* Sol 1: Iterative
```
class Solution {
    public void flatten(TreeNode root) {
        if (root == null) {
            return;
        }
        Deque<TreeNode> stack = new LinkedList<>();
        stack.offerLast(root);
        while (!stack.isEmpty()) {
            TreeNode cur = stack.pollLast();
            if (cur.right != null) {
                stack.offerLast(cur.right);
            }
            if (cur.left != null) {
                stack.offerLast(cur.left);
            }
            if (!stack.isEmpty()) {
                cur.right = stack.peekLast();
            } else {
                cur.right = null;
            }
            cur.left = null;
        }
        
    }
}
```
* Sol2: Divide& Conquer
```
class Solution {
    public void flatten(TreeNode root) {
        if (root == null) {
            return;
        }
        flatten(root.left);
        flatten(root.right);
        TreeNode right = root.right;
        root.right = root.left;
        root.left = null;
        while(root.right != null) {
            root = root.right;
        }
        root.right = right;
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
```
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

### 192. Sum Root to Leaf Numbers
> **Trick**
> 1. Use array to replace global variable 
* Sol 1: DFS(Recursion)
```
class Solution {
    public int sumNumbers(TreeNode root) {
        int[] result = {0};
        helper(root, "", result);
        return result[0];
    }
    private void helper(TreeNode node, String str, int[] result) {
        if (node == null) {
            return;
        }
        if (node.left == null && node.right == null) {
            result[0] += Integer.parseInt(str + node.val);
        }
        helper(node.left, str + node.val, result);
        helper(node.right, str + node.val, result);
    }
}
```
### 199. Binary Tree Right Side View
* Sol 1: DFS (Recursion)
```
class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        helper(root, result, 0);
        return result;
    }
    private void helper(TreeNode node, List<Integer> result, int cur) {
        if (node == null) {
            return;
        }
        if (cur == result.size()) {
            result.add(node.val);
        }
        helper(node.right, result, cur + 1);
        helper(node.left, result, cur + 1);
    }   
}
```
* Sol 2: Level traversal
```
class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                TreeNode cur = queue.poll();
                if (i == size - 1) {
                    result.add(cur.val);
                }
                if (cur.left != null) {
                    queue.offer(cur.left);
                }
                if (cur.right != null) {
                    queue.offer(cur.right);
                }
            }
        }
        return result;
    }
}
```
----------------------------
### 112. Path Sum
* Sol 1: DFS(Divide& Conquer) 
```
class Solution {
    public boolean hasPathSum(TreeNode root, int sum) {
        if(root == null) {
            return false;
        }
        if (root.left == null && root.right == null) {
            return sum - root.val == 0;
        }
        return hasPathSum(root.left, sum - root.val) || hasPathSum(root.right, sum - root.val);
    }
}
```

### 113. Path Sum II
* Sol 1: DFS(Recursion)
```
class Solution {
    public List<List<Integer>> pathSum(TreeNode root, int sum) {
        List<List<Integer>> list = new ArrayList<>();
        helper(root, sum, list, new ArrayList<Integer>());
        return list;
    }
    private void helper(TreeNode root, int sum, List<List<Integer>> list, List<Integer> cur) {
        if (root == null) {
            return;
        }
        if (root.left == null && root.right == null) {
            if (sum == root.val) {
                cur.add(root.val);
                list.add(new ArrayList<Integer>(cur));
                cur.remove(cur.size() - 1);
            }
            return;
        }
        cur.add(root.val);
        helper(root.left, sum - root.val, list, cur);
        helper(root.right, sum - root.val, list, cur);
        cur.remove(cur.size() - 1);
    }
}
```
### 437. Path Sum III
* Sol 1: DFS(Recursion)
```
class Solution {
    public int pathSum(TreeNode root, int sum) {
        int[] result = {0};
        Map<Integer, Integer> map = new HashMap<>();
        map.put(0, 1);
        helper(root, sum, map, 0, result);
        return result[0];
    }
    private void helper(TreeNode root, int sum, Map<Integer, Integer> map, int preSum, int[] result){
        if (root == null) {
            return;
        }
        preSum += root.val;
        if (map.containsKey(preSum - sum)) {
            result[0] += map.get(preSum - sum);
        }
        Integer cur = map.getOrDefault(preSum, 0);
        map.put(preSum, cur + 1);
        helper(root.left, sum, map, preSum, result);
        helper(root.right, sum, map, preSum, result);
        map.put(preSum, cur);
    }
}
```
### 666. Path Sum IV
> **Trick**
> 1. 此题重点是要建立映射关系。把level+pos当作key，与value映射。
> 2. 看清楚到底是加什么东西，写了两边都没理解清楚题目意义。
* Sol 1: DFS(Recursion)
```
class Solution {
    public int pathSum(int[] nums) {
        Map<Integer, Integer> map = new HashMap<>();
        int[] result = {0};
        for (int num : nums) {
            int key = num / 10;
            int value = num % 10;
            map.put(key, value);
        }
        helper(nums[0] / 10, 0, result, map);
        return result[0];
    }
    private void helper(int num, int cur, int[] result, Map<Integer, Integer> map) {
        int level = num / 10;
        int pos = num % 10;
        int left = (level + 1) * 10 + pos * 2 - 1;
        int right = (level + 1) * 10 + pos * 2;
        cur += map.get(num);
        if (!map.containsKey(left) && !map.containsKey(right)) {
            result[0] += cur;
            return;
        }
        if (map.containsKey(left)) {
            helper(left, cur, result, map);
        }
        if (map.containsKey(right)) {
            helper(right, cur, result, map);
        }
    }
}
```

### 124. Binary Tree Maximum Path Sum
* Sol 1: DFS (Divide& Conquer)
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
### 129. Sum Root to Leaf Numbers
* Sol 1: DFS (Recursion)
```
class Solution {
    public int sumNumbers(TreeNode root) {
        int[] result = {0};
        helper(root, "", result);
        return result[0];
    }
    private void helper(TreeNode node, String str, int[] result) {
        if (node == null) {
            return;
        }
        if (node.left == null && node.right == null) {
            result[0] += Integer.parseInt(str + node.val);
        }
        helper(node.left, str + node.val, result);
        helper(node.right, str + node.val, result);
    }
}
```
### 257. Binary Tree Paths
* Sol 1: DFS (Recursion)
```
class Solution {
    public List<String> binaryTreePaths(TreeNode root) {
        List<String> result = new ArrayList<>();
        helper(root, "", result);
        return result;
    }
    private void helper(TreeNode node, String str, List<String> result) {
        if (node == null) {
            return;
        }
        if (node.left == null && node.right == null) {
            str += node.val;
            result.add(str);
            return;
        }
        helper(node.left, str + node.val + "->", result);
        helper(node.right, str + node.val + "->", result);
    }
}
```
### 687. Longest Univalue Path
> **Trick**
> 1. 关键是update/return的时机(和之前有一道题目很像)
>    update: `Math.max(height, left + right);`
>    return: `Math.max(left, right) + 1;`
* Sol 1: DFS (Divide& Conquer)
```
class Solution {
    int result = 0;
    public int longestUnivaluePath(TreeNode root) {
        if (root == null) {
            return result;
        }
        helper(root, root.val);
        return result;
    }
    private int helper(TreeNode root, int val) {
        if (root == null) {
            return 0;
        }
        int left = helper(root.left, root.val);
        int right = helper(root.right, root.val);
        result = Math.max(result, left + right);
        if (root.val == val) {
            return Math.max(left, right) + 1;
        }
        return 0;
    }
}
```
------------------------
### 337. House Robber III 
> **Trick**
> 1. 最原先的解法非常费时，其实和最后解法不无无相似之处。我的方法对于child是rob/not rob各算了两边，但最终的方法用int[2]一遍就返回出来。
> 2. 解答非常好（https://leetcode.com/problems/house-robber-iii/discuss?orderBy=most_votes）
* Sol 1: Divide& Conquer 
```
class Solution {
    public int rob(TreeNode root) {
        int[] result = helper(root);
        return Math.max(result[0], result[1]);
    }
    private int[] helper(TreeNode node) {
        if (node == null) {
            return new int[2];
        }
        int[] left = helper(node.left);
        int[] right = helper(node.right);
        int[] result = new int[2];
        result[0] = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
        result[1] = node.val + left[0] + right[0];
        return result;
    }
}
``` 

# Graph
### 133. Clone Graph
* Sol 1: DFS(Recursion)
```
public class Solution {
    public UndirectedGraphNode cloneGraph(UndirectedGraphNode node) {
        if (node == null) {
            return null;
        }
        Map<UndirectedGraphNode, UndirectedGraphNode> map = new HashMap<>();
        helper(node, map);
        return map.get(node);
    }
    private void helper(UndirectedGraphNode node, Map<UndirectedGraphNode, UndirectedGraphNode> map) {
    	UndirectedGraphNode cur = new UndirectedGraphNode(node.label);
    	map.put(node, cur);
    	for (UndirectedGraphNode neighbor : node.neighbors) {
    		if (!map.containsKey(neighbor)) {
				helper(neighbor, map);
    		}
    		cur.neighbors.add(map.get(neighbor));
    	}
    }
}
```
### 207. Course Schedule
* Sol 1: Topological Sort
> **Trick**
> 1. 数字为key的时候直接用arraylist即可，index=key
```
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<Integer>[] outDegree = new ArrayList[numCourses];
        int[] inDegree = new int[numCourses];
        for(int i = 0; i < numCourses; i++) {
            outDegree[i] = new ArrayList<Integer>();
        }
        for (int[] pre : prerequisites) {
            outDegree[pre[1]].add(pre[0]);
            inDegree[pre[0]]++;
        }
        int result = 0;
        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }
        while (!queue.isEmpty()) {
            Integer cur = queue.poll();
            result++;
            for (int i = 0; i < outDegree[cur].size(); i++) {
                Integer course = outDegree[cur].get(i);
                inDegree[course]--;
                if (inDegree[course] == 0) {
                    queue.offer(course);
                }
            }
        }
        return result == numCourses;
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

# String
### 332. Reconstruct Itinerary
> **Trick**
> 1. LeetCode关于有向图的题只有两道Course Schedule和Course Schedule II，而那两道是关于有向图的顶点的遍历的，而本题是关于有向图的边的遍历。
> 2. Euler Circuit(https://www.youtube.com/watch?v=REfC1-igKHQ)
> 3. Concurrency Exception 
> ```for (String dest : map.get(start)) { . map.get(start).remove(dest); ...}```
> 这样相当于一遍遍历一遍改变list里面的值，会发生concurrecy问题。需要List<String> = map.get(start)再用普通for loop来改变。
> 4. 解法本身相当于：遍历，如果最先没有票的肯定是放在最后的destination，遍历完再回溯把答案都加入。

* Sol 1: DFS 
```
class Solution {
    public List<String> findItinerary(String[][] tickets) {
        List<String> result = new ArrayList<>();
        Map<String, List<String>> map = new HashMap<>();
        for (String[] ticket : tickets) {
            if (!map.containsKey(ticket[0])) {
                map.put(ticket[0], new ArrayList<String>());
            }
            map.get(ticket[0]).add(ticket[1]);
        }
        for (String str : map.keySet()){
            Collections.sort(map.get(str));
        }
        helper("JFK", map, result);
        return result;
    } 
    private void helper(String start, Map<String, List<String>> map, List<String> result) {
        List<String> list = map.get(start);
        while (list != null && list.size() > 0) {
            String dest = list.remove(0);
            helper(dest, map, result);
        }
        result.add(0, start);
    }
}
```
### 339. Nested List Weight Sum
> **Trick**
> 1. 原来的recursion中是用global variable，但以下sol1要快1ms。
* Sol 1: Divide& Conquer
```
class Solution {
    public int depthSum(List<NestedInteger> nestedList) {
        return helper(nestedList, 1);
    }
    private int helper(List<NestedInteger> nestedList, int depth) {
        int result = 0;
    	for (NestedInteger i : nestedList) {
    		if (i.isInteger()) {
    			result += depth * i.getInteger();
    		} else {
    			result += helper(i.getList(), depth + 1);
    		}
    	}
        return result;
    }
}
```
### 394. Decode String
* Sol 1: Recursion
```
class Solution {
    public String decodeString(String s) {
        StringBuilder sb = new StringBuilder();
      	if (s == null || s.length() == 0) {
      		return "";
      	}
        int i = 0;
        while (i < s.length()) {
        	if (Character.isLetter(s.charAt(i))) {
        		sb.append(s.charAt(i));
        	} else if (Character.isDigit(s.charAt(i))) {
        		int times = 0;
        		while (Character.isDigit(s.charAt(i))) {
        			times = times * 10 + (s.charAt(i) - '0');
        			i++;
        		}
        		int start = i + 1;
        		int paren = 1;
        		while (i < s.length() - 1 && paren != 0) {
        			i++;
        			if (s.charAt(i) == '[') {
        				paren++;
        			} else if (s.charAt(i) == ']'){
        				paren--;
        			}
        		}
        		String repeat = decodeString(s.substring(start, i));
        		while (times > 0) {
        			sb.append(repeat);
                    times--;
        		}
        	}
            i++;
        }
        return sb.toString();
    }
}
```

### 690. Employee Importance
> **Trick**
> 1. [TODO]List<Employee> 换成HashMap速度更快，不用每次都loop一遍。
* Sol 1: DFS(Recursion)
```
class Solution {
    public int getImportance(List<Employee> employees, int id) {
        int result = 0;
        for (Employee employee : employees) {
            if (employee.id == id) {
                result += employee.importance;
                for (Integer sub : employee.subordinates) {
                    result += getImportance(employees, sub);
                }
            }
        }
        return result;
    }
}
```