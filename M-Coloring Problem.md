## 01. M-Coloring Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)

### Problem Description

**Task:** Given an undirected graph consisting of V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer m, check whether the graph can be colored using at most m different colors such that no two adjacent vertices have the same color.Note: The graph may be connected or disconnected.Examples:Input: adj[][] = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** It is possible to color the given graph using 3 colors, for example, one of the possible ways vertices can be colored as follows:Vertex 0: Color 1 Vertex 1: Color 2 Vertex 2: Color 2 Vertex 3: Color 3

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 2], [0, 1]], m = 2
```
- **Output:**
```text
falseExplanation: It is not possible to color the given graph using only 2 colors because vertices 0, 1, and 2 form a triangle.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( V  * m ^ V))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 20:18:54
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        int v = adj.size();
        int[] color = new int[v];
        return solve(0, adj, color, v, m);
    }

    private boolean solve(int node, ArrayList<ArrayList<Integer>> adj, int[] color, int v, int m) {
        if (node == v) {
            return true;
        }

        for (int c = 1; c <= m; c++) {
            if (isSafe(node, adj, color, c)) {
                color[node] = c;
                if (solve(node + 1, adj, color, v, m)) {
                    return true;
                }
                color[node] = 0;
            }
        }

        return false;
    }

    private boolean isSafe(int node, ArrayList<ArrayList<Integer>> adj, int[] color, int c) {
        for (int neighbor : adj.get(node)) {
            if (color[neighbor] == c) {
                return false;
            }
        }
        return true;
    }
}
```

*Generated on: 03/12/2026, 20:19:09*