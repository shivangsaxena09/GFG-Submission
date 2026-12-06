## 01. Ancestor Nodes in DAG

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly reachable from vertex u.Return a 2D array containing all ancestors of each vertex, sorted in ascending order.A vertex u is considered an ancestor of vertex v if there exists a directed path from u to v in the graph.Examples:Input: adj[][] = [[4], [2], [], [], [1, 3]]Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]

#### Examples

##### Example 1

- **Explanation:** There is no ancestor of 0. Ancestors of 1 are 0, 4. Ancestors of 2 are 0, 1, 4. Ancestors of 3 are 0, 4. Ancestors of 4 is 0.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [2], [3], []]Output: [[], [0], [0, 1], [0, 1, 2]] There is no ancestor of 0. Ancestors of 1 is 0. Ancestors of 2 are 0, 1. Ancestors of 3 are 0, 1, 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V * (V + E))
- **Expected Auxiliary Space Complexity:** O(V^2)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 12:40:14
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public ArrayList<ArrayList<Integer>> findAncestors(ArrayList<ArrayList<Integer>> adj) {
        int n = adj.size();
        int[] inDegree = new int[n];
        for (int u = 0; u < n; u++) {
            for (int v : adj.get(u)) {
                inDegree[v]++;
            }
        }

        ArrayDeque<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        List<TreeSet<Integer>> ancestorSets = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            ancestorSets.add(new TreeSet<>());
        }

        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int v : adj.get(u)) {
                ancestorSets.get(v).add(u);
                ancestorSets.get(v).addAll(ancestorSets.get(u));
                if (--inDegree[v] == 0) {
                    queue.offer(v);
                }
            }
        }

        ArrayList<ArrayList<Integer>> result = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            result.add(new ArrayList<>(ancestorSets.get(i)));
        }
        return result;
    }
}
```

*Generated on: 06/12/2026, 12:40:34*