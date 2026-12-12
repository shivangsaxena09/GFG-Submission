## 01. Minimum Height Roots

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-height-roots/1)

### Problem Description

**Task:** Given an undirected graph with tree characteristics, consisting of V vertices numbered from 0 to V-1, represented by an adjacency list adj[][], where adj[u] contains all vertices connected to vertex u.Any vertex can be chosen as the root of the tree. Find all the vertices that, when chosen as the root, result in the minimum possible height of the tree.Note: The height of a rooted tree is defined as the maximum number of edges on the path from the root to any leaf node. Return the resulting vertices in any order.Examples: Input: adj[][] = [[2], [2], [0, 1, 3], [2, 4], [3]] Output: [2, 3]

#### Examples

##### Example 1

- **Explanation:** Only vertex 0 as root gives the minimum possible height, which is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-12 11:49:00
- **Status:** Correct
- **Marks:** 4

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Queue;

class Solution {
    public ArrayList<Integer> minHeightRoot(ArrayList<ArrayList<Integer>> adj) {
        ArrayList<Integer> ans = new ArrayList<>();
        int n = adj.size();
        if (n == 1) {
            ans.add(0);
            return ans;
        }

        int[] degree = new int[n];
        Queue<Integer> leaves = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            degree[i] = adj.get(i).size();
            if (degree[i] == 1) {
                leaves.offer(i);
            }
        }

        int remaining = n;
        while (remaining > 2) {
            int leafCount = leaves.size();
            remaining -= leafCount;

            for (int i = 0; i < leafCount; i++) {
                int leaf = leaves.poll();
                for (int neighbor : adj.get(leaf)) {
                    degree[neighbor]--;
                    if (degree[neighbor] == 1) {
                        leaves.offer(neighbor);
                    }
                }
            }
        }

        while (!leaves.isEmpty()) {
            ans.add(leaves.poll());
        }
        return ans;
    }
}
```

*Generated on: 12/12/2026, 11:49:14*