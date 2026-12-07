## 01. Minimum Spanning Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Problem Description

**Task:** Given an undirected, weighted, and connected graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.A Minimum Spanning Tree (MST) is a subset of edges that connects all vertices of the graph without forming any cycle and has the minimum possible total edge weight.Find the total weight of the Minimum Spanning Tree (MST) using Prim's Algorithm.Examples:Input: adj[][][] = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]

#### Examples

##### Example 1

- **Output:**
```text
4 The MST contains edges (0, 2) with weight 1 and (1, 2) with weight 3. The total weight is 1 + 3 = 4.Input: adj[][][] = [[[1, 5]], [[0, 5]]] Output: 5 Explanation: Only one Spanning Tree is possible which has a weight of 5.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 00:08:01
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public int primMST(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int n = adj.size();
        boolean[] visited = new boolean[n];
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        pq.offer(new int[]{0, 0});
        int totalWeight = 0;
        int edgesIncluded = 0;

        while (!pq.isEmpty() && edgesIncluded < n) {
            int[] curr = pq.poll();
            int weight = curr[0];
            int u = curr[1];

            if (visited[u]) {
                continue;
            }

            visited[u] = true;
            totalWeight += weight;
            edgesIncluded++;

            for (ArrayList<Integer> edge : adj.get(u)) {
                int v = edge.get(0);
                int w = edge.get(1);
                if (!visited[v]) {
                    pq.offer(new int[]{w, v});
                }
            }
        }

        return totalWeight;
    }
}
```

*Generated on: 08/12/2026, 00:08:15*