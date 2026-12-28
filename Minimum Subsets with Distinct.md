## 01. Minimum Subsets with Distinct

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)

### Problem Description

**Task:** Given an integer array arr[], divide its elements into minimum number of subsets such that no subset contains duplicate elements.Examples:Input: arr[] = [1, 2, 3, 4]Output: 1Explanation: All elements are distinct, so the entire array can be placed in a single subset: [1, 2, 3, 4].Input: arr[] = [1, 2, 3, 3]Output: 2Explanation: Since the element 3 appears twice, at least two subsets are required. We can partition the array into two subsets [1, 2, 3] and [3] or [1, 3] and [2, 3] such that both subsets have distinct elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 00:10:16
- **Status:** Correct
- **Marks:** 2

```java
import java.util.*;

class Solution {
    public int minSubsets(int[] arr) {
        Arrays.sort(arr);
        int max = 1, count = 1;

        for (int i = 1; i < arr.length; i++) {
            count = arr[i] == arr[i - 1] ? count + 1 : 1;
            max = Math.max(max, count);
        }
        return max;
    }
}
```

*Generated on: 29/12/2026, 00:14:18*