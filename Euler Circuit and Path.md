## 01. Euler Circuit and Path

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1)

### Problem Description

**Task:** An Eulerian Path is a path in a graph that visits every edge exactly once. An Eulerian Circuit is an Eulerian Path that starts and ends at the same vertex.Given an undirected graph represented by an adjacency list adj[][], where adj[i] contains all vertices connected to vertex i by an edge, determine whether the graph contains an Eulerian Path or an Eulerian Circuit.Return 2 if the graph contains an Eulerian Circuit.Return 1 if the graph contains an Eulerian Path but not an Eulerian Circuit.Return 0 if the graph contains neither.ExamplesInput: adj[][] = [[1, 2], [0, 2], [0, 1]]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Following is an eulerian path in the mentioned graph: 1 - > 0 - > 2

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 06:19:44
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public int isEulerCircuit(ArrayList<ArrayList<Integer>> adj) {
        int n = adj.size();
        int oddDegreeCount = 0;
        int startVertex = -1;

        for (int i = 0; i < n; i++) {
            int degree = adj.get(i).size();
            if (degree > 0 && startVertex == -1) {
                startVertex = i;
            }
            if (degree % 2 != 0) {
                oddDegreeCount++;
            }
        }

        if (startVertex == -1) {
            return 2;
        }

        if (!isConnected(n, adj, startVertex)) {
            return 0;
        }

        if (oddDegreeCount == 0) {
            return 2;
        }
        if (oddDegreeCount == 2) {
            return 1;
        }
        return 0;
    }

    private boolean isConnected(int n, ArrayList<ArrayList<Integer>> adj, int start) {
        boolean[] visited = new boolean[n];
        ArrayDeque<Integer> queue = new ArrayDeque<>();
        visited[start] = true;
        queue.offer(start);

        while (!queue.isEmpty()) {
            int curr = queue.poll();
            for (int next : adj.get(curr)) {
                if (!visited[next]) {
                    visited[next] = true;
                    queue.offer(next);
                }
            }
        }

        for (int i = 0; i < n; i++) {
            if (!adj.get(i).isEmpty() && !visited[i]) {
                return false;
            }
        }
        return true;
    }
}
```

*Generated on: 16/12/2026, 06:19:56*