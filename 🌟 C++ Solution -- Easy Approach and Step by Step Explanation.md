## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)

### Problem Description

**Task:** Given a weighted directed graph of V vertices numbered from 0 to V - 1, represented by a 2D array edges[][], where each element edges[i] = {u, v, w} denotes a directed edge from vertex u to vertex v with cost w, along with three integers src, dst, and k.Find the minimum cost to travel from src to dst using at most k intermediate nodes. If no such path exists, return -1.Note: Since the graph is directed, the cost from vertex u to vertex v may differ from the cost from vertex v to vertex u.Examples:Input: V = 6, edges[][] = [[0, 1, 10], [1, 2, 20], [1, 3, 10], [2, 5, 30], [3, 4, 10], [4, 5, 10]], src = 0, dst = 5, k = 2

#### Examples

##### Example 1

- **Output:**
```text
20Explanation: Since k is 1, the the green-colored path can be taken with a minimum cost of 20.
```
- **Explanation:** Route marked with a red arrow takes cost = 10 + 10 + 10 + 10 = 40 using three nodes. Route marked with green arrow takes cost = 10 + 20 + 30 = 60 using two nodes. Since there can be at most 2 nodes, the answer will be 60. Input: V = 3, edges[][] = [[0, 1, 10], [0, 2, 50], [1, 2, 10]], src = 0, dst = 2, k = 1

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(k * E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 10:44:40
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int findCheapestCost(int n, int[][] edges, int src, int dst, int k) {
        final int INF = Integer.MAX_VALUE;
        int[] dist = new int[n];
        java.util.Arrays.fill(dist, INF);
        dist[src] = 0;

        for (int i = 0; i <= k; i++) {
            int[] next = dist.clone();
            for (int[] e : edges) {
                int u = e[0], v = e[1], w = e[2];
                if (dist[u] != INF && dist[u] + w < next[v]) {
                    next[v] = dist[u] + w;
                }
            }
            dist = next;
        }
        return dist[dst] == INF ? -1 : dist[dst];
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-07 10:44:28
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int findCheapestCost(int n, int[][] edges, int src, int dst, int k) {
        final int INF = Integer.MAX_VALUE;
        int[] dist = new int[n];
        java.util.Arrays.fill(dist, INF);
        dist[src] = 0;

        for (int i = 0; i <= k; i++) {
            int[] next = dist.clone();
            for (int[] e : edges) {
                int u = e[0], v = e[1], w = e[2];
                if (dist[u] != INF && dist[u] + w < next[v]) {
                    next[v] = dist[u] + w;
                }
            }
            dist = next;
        }
        return dist[dst] == INF ? -1 : dist[dst];
    }
}
```

*Generated on: 07/12/2026, 10:45:04*