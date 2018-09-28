#### 200. Number of Islands
* Sol1: DFS
* Sol2: Union Find


#### 261. Graph Valid Tree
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
* Sol 2: DFS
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