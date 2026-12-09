## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)

### Problem Description

**Task:** Given an undirected and weighted graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.Find the minimum weight cycle in the graph and return its total weight.Note: The graph is guaranteed to contain at least one cycle.Examples:Input: adj[][][] = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]Output: 6

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Minimum-weighted cycle is 1 - > 3 - > 4 - > 1 with a total weight of 5(1 + 2 + 2).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E * (V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-09 23:12:56
- **Status:** Correct
- **Marks:** 8

```java
import java.util.*;

class Solution {
    public int findMinCycle(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int V = adj.size();

        // Collect each undirected edge once (u < v keeps parallel edges, drops the mirrored copy)
        List<int[]> list = new ArrayList<>();
        for (int u = 0; u < V; u++) {
            for (ArrayList<Integer> p : adj.get(u)) {
                int v = p.get(0), w = p.get(1);
                if (u <= v) list.add(new int[]{u, v, w});
            }
        }
        int m = list.size();

        // Graph with edge ids so a specific edge can be skipped
        List<int[]>[] g = new ArrayList[V];
        for (int i = 0; i < V; i++) g[i] = new ArrayList<>();
        for (int id = 0; id < m; id++) {
            int[] e = list.get(id);
            g[e[0]].add(new int[]{e[1], e[2], id});
            if (e[0] != e[1]) g[e[1]].add(new int[]{e[0], e[2], id});
        }

        int ans = Integer.MAX_VALUE;
        for (int id = 0; id < m; id++) {
            int[] e = list.get(id);
            if (e[0] == e[1]) { ans = Math.min(ans, e[2]); continue; } // self loop
            int d = dijkstra(g, V, e[0], e[1], id);
            if (d != Integer.MAX_VALUE) ans = Math.min(ans, d + e[2]);
        }
        return ans;
    }

    private int dijkstra(List<int[]>[] g, int V, int src, int dst, int skipId) {
        int[] dist = new int[V];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
        pq.add(new int[]{src, 0});
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int node = cur[0], d = cur[1];
            if (d > dist[node]) continue;
            if (node == dst) return d;
            for (int[] e : g[node]) {
                if (e[2] == skipId) continue;
                int nd = d + e[1];
                if (nd < dist[e[0]]) {
                    dist[e[0]] = nd;
                    pq.add(new int[]{e[0], nd});
                }
            }
        }
        return Integer.MAX_VALUE;
    }
}
```

*Generated on: 09/12/2026, 23:13:19*