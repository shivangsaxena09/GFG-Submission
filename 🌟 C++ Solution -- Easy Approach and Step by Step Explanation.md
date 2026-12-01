## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices adjacent to vertex u, find if the graph contains a cycle.Return true if the graph contains a cycle; otherwise, return false.Note: The graph may consist of multiple connected components.Examples:Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true 1 - > 2 - > 0 - > 1 is a cycle.
```

##### Example 2

- **Input:**
```text
adj[][] = [[1], [0, 2], [1, 3], [2]]
```
- **Output:**
```text
false No cycle in the graph.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 22:25:48
- **Status:** Correct
- **Marks:** 4

```java
import java.util.ArrayList;

class Solution {
    public boolean isCycle(ArrayList<ArrayList<Integer>> adj) {
        int V = adj.size();
        boolean[] visited = new boolean[V];
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                if (dfs(i, -1, visited, adj)) {
                    return true;
                }
            }
        }
        return false;
    }

    private boolean dfs(int node, int parent, boolean[] visited, ArrayList<ArrayList<Integer>> adj) {
        visited[node] = true;

        for (int neighbor : adj.get(node)) {
            if (!visited[neighbor]) {
                if (dfs(neighbor, node, visited, adj)) {
                    return true;
                }
            } else if (neighbor != parent) {
                return true;
            }
        }

        return false;
    }
}
```

*Generated on: 01/12/2026, 22:26:03*