[128. Longest Consecutive Sequence](#128-longest-consecutive-sequence)
<br>[❤ 200. Number of Islands ](#200-number-of-islands)
<br>[❤ 261. Graph Valid Tree](#261-graph-valid-tree)
<br>[305. Number of Islands II](#305-number-of-islands-ii)
<br>[323. Number of Connected Components in an Undirected Graph](#323-number-of-connected-components-in-an-undirected-graph)
<br>[547. Friend Circles](#547-friend-circles)
<br>[684. Redundant Connection](#684-redundant-connection)
<br>[❤ 721. Accounts Merge](#721-accounts-merge)

### 128. Longest Consecutive Sequence
> **Trick**
> 1. 检查duplicate number: 1⃣️update i 本身 2⃣️跳过duplicate number
> 2. update boundary即可，不用update中间

* Sol 1: use HashMap to update boundary
```
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        Map<Integer, Integer> map = new HashMap<>();
        int result = 1;
        for (int i : nums) {
            if (map.containsKey(i)) {
                continue;
            }
            int left = map.containsKey(i - 1) ? map.get(i - 1) : 0;
            int right = map.containsKey(i + 1) ? map.get(i + 1) : 0;
            int sum = left + right + 1;
            map.put(i, sum);
            map.put(i - left, sum);
            map.put(i + right, sum);
            result = Math.max(result, sum);
        }
        return result;
    }
}
```
* Sol 2: Use HashSet to traverse(其实就是变向排序了)
```
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        Set<Integer> set = new HashSet<>();
        int result = 1;
        for (int i : nums) {
            set.add(i);
        }
        for (int i : nums) {
            if (set.remove(i)) {
                int left = i;
                while(set.remove(left - 1)) {
                    left--;
                }
                int right = i;
                while(set.remove(right + 1)) {
                    right++;
                }
                int sum = (i - left) + (right - i) + 1;
                result = Math.max(result, sum);
            }
        }
        return result;
    }
}
```

### 200. Number of Islands
* Sol 1: DFS
```
public class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0 || grid[0].length == 0) {
            return 0;
        }
        int m = grid.length;
        int n = grid[0].length;
        int num = 0;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    dfs(grid, i, j);
                    num++;
                }
            }
        }
        return num;
    }
    private void dfs(char[][] grid, int x, int y) {
        if (x < 0 || x > grid.length - 1 || y < 0 || y > grid[0].length - 1 || grid[x][y] != '1') {
            return;
        }
        grid[x][y] = '0';
        dfs(grid, x + 1, y);
        dfs(grid, x - 1, y);
        dfs(grid, x, y + 1);
        dfs(grid, x, y - 1);
         
    }
}
```
* Sol 2: Union Find
```
public class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0 || grid[0].length == 0) {
            return 0;
        }
        int m = grid.length;
        int n = grid[0].length;
        int[][] direction = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
        UnionFind uf = new UnionFind(grid);
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    int oriId = i * n + j;
                    for (int[] dir : direction) {
                        int newX = i + dir[0];
                        int newY = j + dir[1];
                        if (newX >= 0 && newX < m && newY >= 0 && newY < n && grid[newX][newY] == '1') {
                            int newId = newX * n + newY;
                            uf.union(oriId, newId);
                        }
                    }
                }
            }
        }
        return uf.count;
    }
}
class UnionFind {
    int m;
    int n;
    int count = 0;
    int[] parent;
    public UnionFind(char[][] grid) {
        m = grid.length;
        n = grid[0].length;
        parent = new int[m * n];
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    int id = i * n + j;
                    parent[id] = id;
                    count++;
                }
            }
        }
    }
    int find(int id) {
        if (parent[id] == id) {
            return id;
        }
        parent[id] = find(parent[id]);
        return parent[id];
    }
    void union(int id1, int id2) {
        int find1 = find(id1);
        int find2 = find(id2);
        if (find1 != find2) {
            parent[find1] = find2; 
            count--;
        }
    }
}
```

### 261. Graph Valid Tree
> **Trick**
> 1. 满足两个条件：1⃣️No cycle 2⃣️edges = node - 1
> 2. 用BFS/DFS需要HashSet记录已经expand过的node;visited记录的是generate出来的node

* Sol1: Union Find
```
public class Solution {
    public boolean validTree(int n, int[][] edges) {
        UnionFind uf = new UnionFind(n, edges);
        for (int[] edge : edges) {
            int find1 = uf.find(edge[0]);
            int find2 = uf.find(edge[1]);
            if (find1 == find2) {
                return false;
            }
            uf.union(find1, find2);
        }
        return edges.length == n - 1;
    }
    
}
class UnionFind {
    int[] parent;
    public UnionFind(int n, int[][] edges) {
        parent = new int[n];
        Arrays.fill(parent, -1);
    }
    void union(int id1, int id2) {
        parent[id1] = id2;
    }
    int find(int id) {
        if (parent[id] == -1) {
            return id;
        }
        parent[id] = find(parent[id]);
        return parent[id];
    }
}
```
* Sol2: BFS
```
public class Solution {
    public boolean validTree(int n, int[][] edges) {   
        // Need to check whether the edge number == node number - 1
        if(edges.length != n - 1){
            return false;
        }
        List<List<Integer>> graph = new ArrayList<List<Integer>>();
        buildGraph(graph, n, edges);
        Set<Integer> set = new HashSet<>();
        Queue<Integer> queue = new LinkedList<>();
        boolean[] visited = new boolean[n];
        queue.offer(0);
        while (!queue.isEmpty()) {
            Integer cur = queue.poll();
            visited[cur] = true;
            for (Integer i : graph.get(cur)) {
                if (set.contains(i)) {
                    continue;
                }
                if (visited[i]) {
                    return false;
                }
                queue.offer(i);
            }
            set.add(cur);
        }
        for (boolean visit : visited) {
            if (visit == false){
                return false;
            }
        }
        return true;
    }
    private void buildGraph(List<List<Integer>> graph, int n, int[][] edges) {
        for (int i = 0; i < n; i++) {
            List<Integer> node = new ArrayList<>();
            graph.add(node);
        }
        for (int[] edge : edges) {
            graph.get(edge[0]).add(edge[1]);
            graph.get(edge[1]).add(edge[0]);
        }
    } 
}   
```
* Sol3: DFS
```
public class Solution {
    public boolean validTree(int n, int[][] edges) {
        if(edges.length != n - 1){
            return false;
        }
        List<List<Integer>> graph = new ArrayList<List<Integer>>();
        buildGraph(graph, n, edges);
        boolean[] visited = new boolean[n];
        Set<Integer> set = new HashSet<>();
        if (dfs(0, visited, graph, set) == true) {
            return false;
        }
        for (boolean visit : visited) {
            if (visit == false) {
                return false;
            }
        }
        return true;
    }
    private boolean dfs(int cur, boolean[] visited, List<List<Integer>> graph, Set<Integer> set) {
        visited[cur] = true;
        set.add(cur);
        for (Integer node : graph.get(cur)) {
            if (set.contains(node)){
                continue;
            }
            if (visited[node]) {
                return true;
            } else {
                if (dfs(node, visited, graph, set)) {
                    return true;
                }
            }
        }
        set.remove(cur);
        return false;
    }
    private void buildGraph(List<List<Integer>> graph, int n, int[][] edges) {
        for (int i = 0; i < n; i++) {
            List<Integer> node = new ArrayList<>();
            graph.add(node);
        }
        for (int[] edge : edges) {
            graph.get(edge[0]).add(edge[1]);
            graph.get(edge[1]).add(edge[0]);
        }
    } 
}   
```
### 305. Number of Islands II
* Sol1: Union Find
```
public class Solution {
    public List<Integer> numIslands2(int m, int n, int[][] positions) {
        List<Integer> result = new ArrayList<>();
        if (positions == null || m == 0 || n == 0) {
            return result;
        }
        UnionFind uf = new UnionFind(m, n);
        int[][] map = new int[m][n];
        int[][] direction = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        for (int[] position : positions) {
            map[position[0]][position[1]] = 1;
            uf.count++;
            int id1 = position[0] * n + position[1];
            uf.parent[id1] = id1;
            for (int[] dir : direction) {
                int newX = dir[0] + position[0];
                int newY = dir[1] + position[1];
                if (newX >= 0 && newX < m && newY >= 0 && newY < n && map[newX][newY] == 1) {
                    int id2 = newX * n + newY;
                    uf.union(id1, id2);
                }
            }
            result.add(uf.count);
        }
        return result;
    }
}
class UnionFind {
    int[] parent;
    int count = 0;
    public UnionFind(int m, int n) {
        parent = new int[m * n];
    }
    void union(int id1, int id2) {
        int find1 = find(id1);
        int find2 = find(id2);
        if (find1 != find2) {
            parent[find1] = parent[find2];
            count--;
        }
    }
    int find(int id) {
        if (parent[id] == id) {
            return id;
        }
        parent[id] = find(parent[id]);
        return parent[id];
    }
}
``` 

### 323. Number of Connected Components in an Undirected Graph
* Sol 1: Union Find
```
class Solution {
    public int countComponents(int n, int[][] edges) {
        if (edges == null || edges.length == 0 || edges[0].length == 0) {
            return n;
        }
        UnionFind uf = new UnionFind(n);
        for (int[] edge : edges) {
            uf.union(edge[0], edge[1]);
        }
        return uf.count;
    }
}
class UnionFind {
    int[] parent;
    int count;
    public UnionFind(int n){
        parent = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
        count = n;
    }
    void union(int id1, int id2) {
        int find1 = find(id1);
        int find2 = find(id2);
        if (find1 != find2) {
            parent[find1] = parent[find2];
            count--;   
        }
    }
    int find(int id) {
        if (parent[id] == id) {
            return id;
        }
        parent[id] = find(parent[id]);
        return parent[id];
    }
}
```
* Sol 2/3: DFS/BFS space complexity太高，把edges存成HashMap/ArrayList

### 547. Friend Circles
> **Trick**
> 可以留意一下DFS traverse的方式。

* Sol 1: UF
* Sol 2: BFS/DFS

### 684. Redundant Connection
> **Trick**
> same as 261

### 721. Accounts Merge
> **Trick**
> <br> 1⃣️比较复杂的union find对应关系 
>  - 由于name重复，转换成index，作为union find的id
>  - 由于要find parent, 需要email到id的映射
> <br> 
> “要看到union find真正union和find的是什么!”

* Sol 1: Union Find
```
class Solution {
    public List<List<String>> accountsMerge(List<List<String>> accounts) {
        UnionFind uf = new UnionFind(accounts.size());
        List<List<String>> result = new ArrayList<List<String>>();
        Map<String, List<Integer>> emailToId = emailToIds(accounts);
        for (String email : emailToId.keySet()) {
            List<Integer> ids = emailToId.get(email);
            for (int i = 1; i < ids.size(); i++) {
                uf.union(ids.get(0), ids.get(i));
            }
        }
        Map<Integer, Set<String>> idToEmail = idToEmails(accounts, uf);
        for (Integer id : idToEmail.keySet()) {
            List<String> cur = new ArrayList(idToEmail.get(id));
            Collections.sort(cur);
            cur.add(0, accounts.get(id).get(0));
            result.add(cur);
        }
        return result;
    }

     // Map email address to multiple id(index of name)
    private Map<String, List<Integer>> emailToIds(List<List<String>> accounts) {
        Map<String, List<Integer>> emailToId = new HashMap<>();
        for (int i = 0; i < accounts.size(); i++) {
            List<String> account = accounts.get(i); 
            for (int j = 1; j < account.size(); j++) {
                List<Integer> ids = emailToId.getOrDefault(account.get(j), new ArrayList<Integer>());
                ids.add(i);
                emailToId.put(account.get(j), ids);
            }
        }
        return emailToId;
    }
    private Map<Integer, Set<String>> idToEmails(List<List<String>> accounts, UnionFind uf) {
        Map<Integer, Set<String>> idToEmail = new HashMap<>();
        for (int i = 0; i < accounts.size(); i++) {
            List<String> account = accounts.get(i);
            int root = uf.find(i);
            Set<String> emails = idToEmail.getOrDefault(root, new HashSet<String>());
            for (int j = 1; j < account.size(); j++) {
                emails.add(account.get(j));
            }
            idToEmail.put(root, emails);
        }
        return idToEmail;
    }

}
class UnionFind {
    int[] parent;
    public UnionFind(int n) {
        parent = new int[n];
        for (int id = 0; id < n; id++) {
            parent[id] = id;
        }
    }
    int find(int id) {
        if (parent[id] == id) {
            return id;
        }
        parent[id] = find(parent[id]);
        return parent[id];
    }
    void union(int id1, int id2) {
        int find1 = find(id1);
        int find2 = find(id2);
        if (find1 != find2) {
            parent[find2] = find1;
        }
    }
}
```