## 01. Shortest Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-cycle/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V-1, represented by a 2D adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i.Find the length of the shortest cycle in the graph. If the graph does not contain any cycle, return -1. Note: A cycle is a path that starts and ends at the same vertex without repeating any edge or vertex (except the start/end vertex). The shortest cycle is the one with the minimum number of edges.Examples:Input: adj[][] = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]]Output: 4

#### Examples

##### Example 1

- **Explanation:** Possible cycles include:1 - > 2 - > 6 - > 1 (length = 3)1 - > 2 - > 3 - > 4 - > 1 (length = 4)0 - > 5 - > 1 - > 6 - > 0 (length = 4)The smallest one is 1 - > 2 - > 6 - > 1, with length 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V  * (V + E))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-10 13:07:59
- **Status:** Correct
- **Marks:** 8

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Queue;

class Solution {
    public int shortCycle(ArrayList<ArrayList<Integer>> adj) {
        int n = adj.size();
        int ans = Integer.MAX_VALUE;

        for (int start = 0; start < n; start++) {
            int[] dist = new int[n];
            int[] parent = new int[n];
            Arrays.fill(dist, -1);
            Arrays.fill(parent, -1);

            Queue<Integer> q = new ArrayDeque<>();
            dist[start] = 0;
            q.offer(start);

            while (!q.isEmpty()) {
                int u = q.poll();
                if (dist[u] * 2 >= ans) {
                    continue;
                }
                for (int v : adj.get(u)) {
                    if (dist[v] == -1) {
                        dist[v] = dist[u] + 1;
                        parent[v] = u;
                        q.offer(v);
                    } else if (parent[u] != v) {
                        int cycleLen = dist[u] + dist[v] + 1;
                        if (cycleLen < ans) {
                            ans = cycleLen;
                        }
                    }
                }
            }
        }

        return ans == Integer.MAX_VALUE ? -1 : ans;
    }
}
```

*Generated on: 10/12/2026, 13:08:16*