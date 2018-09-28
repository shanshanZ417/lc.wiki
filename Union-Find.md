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
