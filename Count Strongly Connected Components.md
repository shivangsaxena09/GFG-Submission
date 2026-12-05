## 01. Count Strongly Connected Components

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)

### Problem Description

**Task:** Given a directed graph with V vertices labeled from 0 to V - 1, represented by an adjacency list adj[][], find the number of strongly connected components (SCCs) in the graph.A strongly connected component is a maximal set of vertices in which every vertex is reachable from every other vertex in the same set.Examples:Input: adj[][] = [[1], [2], [0, 3], [4], [3, 5], []]Output: 3Explanation: The strongly connected components are: {0, 1, 2}, {3, 4} and {5}. Therefore, the total number of SCCs is 3.

#### Examples

##### Example 1

- **Input:**
```text
adj[][] = [[1], [2], [0]]Output: 1
```
- **Explanation:** All of the nodes are connected to each other. So, there's only one SCC.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 10:28:29
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public int countSCC(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        boolean[] visited = new boolean[v];
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i < v; i++) {
            if (!visited[i]) {
                dfsFinish(i, adj, visited, stack);
            }
        }

        ArrayList<ArrayList<Integer>> revAdj = new ArrayList<>(v);
        for (int i = 0; i < v; i++) {
            revAdj.add(new ArrayList<>());
        }
        for (int u = 0; u < v; u++) {
            for (int w : adj.get(u)) {
                revAdj.get(w).add(u);
            }
        }

        Arrays.fill(visited, false);
        int sccCount = 0;

        while (!stack.isEmpty()) {
            int node = stack.pop();
            if (!visited[node]) {
                sccCount++;
                dfsReverse(node, revAdj, visited);
            }
        }

        return sccCount;
    }

    private void dfsFinish(int u, ArrayList<ArrayList<Integer>> adj, boolean[] visited, Deque<Integer> stack) {
        visited[u] = true;
        for (int w : adj.get(u)) {
            if (!visited[w]) {
                dfsFinish(w, adj, visited, stack);
            }
        }
        stack.push(u);
    }

    private void dfsReverse(int u, ArrayList<ArrayList<Integer>> revAdj, boolean[] visited) {
        visited[u] = true;
        for (int w : revAdj.get(u)) {
            if (!visited[w]) {
                dfsReverse(w, revAdj, visited);
            }
        }
    }
}
```

*Generated on: 05/12/2026, 10:28:43*