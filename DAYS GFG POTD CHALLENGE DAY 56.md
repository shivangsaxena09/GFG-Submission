## 01. 75 DAYS GFG POTD CHALLENGE DAY 56

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/level-of-nodes-1587115620/1)

### Problem Description

**Task:** Given an undirected acyclic graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer x, find the level of vertex x.The level of a vertex is the minimum number of edges required to reach it from vertex 0. Return -1 if vertex x is not reachable from vertex 0.Examples:Input: adj[][] = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4 Output: 2

#### Examples

##### Example 1

- **Explanation:** The path from vertex 0 to vertex 4 is 0 - > 2 - > 4, which contains 2 edges. Therefore, the level of vertex 4 is 2.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 3], [0, 5], [1], [6], [2], [4]], x = 4 Output: -1
```
- **Explanation:** Vertex 4 is not connected to vertex 0. Therefore, vertex 4 cannot be reached from vertex 0, so the answer is -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-15 17:59:52
- **Status:** Correct
- **Marks:** 4

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Queue;

class Solution {
    public int nodeLevel(ArrayList<ArrayList<Integer>> adj, int x) {
        if (x == 0) {
            return 0;
        }

        int n = adj.size();
        boolean[] visited = new boolean[n];
        Queue<Integer> queue = new ArrayDeque<>();

        visited[0] = true;
        queue.offer(0);

        int level = 0;

        while (!queue.isEmpty()) {
            int size = queue.size();
            level++;

            for (int i = 0; i < size; i++) {
                int current = queue.poll();
                for (int neighbor : adj.get(current)) {
                    if (!visited[neighbor]) {
                        if (neighbor == x) {
                            return level;
                        }
                        visited[neighbor] = true;
                        queue.offer(neighbor);
                    }
                }
            }
        }

        return -1;
    }
}
```

*Generated on: 15/12/2026, 18:00:07*