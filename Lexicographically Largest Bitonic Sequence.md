## 01. Lexicographically Largest Bitonic Sequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1)

### Problem Description

**Task:** Given three integers n, l and r, construct the lexicographically largest bitonic sequence of length n such that every element lies within the range [l, r] (inclusive). A bitonic sequence is a sequence that first strictly increases and then strictly decreases, with exactly one peak element.Both the strictly increasing and strictly decreasing parts must contain at least two elements each, including the common peak element. If no such sequence can be constructed, return [-1].Examples:Input: n = 5, l = 3, r = 10Output: [9, 10, 9, 8, 7]Explanation: The sequence strictly increases from 9 to 10 and then strictly decreases from 10 to 7. It is the lexicographically largest valid bitonic sequence of length 5 within the given range.Input: n = 7, l = 2, r = 5Output: [2, 3, 4, 5, 4, 3, 2]Explanation: The sequence strictly increases from 2 to 5 and then strictly decreases from 5 to 2.Input: n = 6, l = 1, r = 3Output: [-1]Explanation: The maximum possible length of a bitonic sequence is 5. Therefore, constructing a sequence of length 6 is not possible.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-27 00:06:26
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int[] bitonicArray(int n, int l, int r) {
        long span = (long) r - l;
        if (n < 3 || n > 2L * span + 1) {
            return new int[]{-1};
        }

        int rightCount = (int) Math.min(span, n - 2);
        int leftCount = n - rightCount;

        if (leftCount < 2 || leftCount > span + 1 || rightCount < 1) {
            return new int[]{-1};
        }

        int[] ans = new int[n];
        int idx = 0;

        int start = r - leftCount + 1;
        for (int x = start; x <= r; x++) {
            ans[idx++] = x;
        }
        for (int x = r - 1; idx < n; x--) {
            ans[idx++] = x;
        }

        return ans;
    }
}
```

*Generated on: 27/12/2026, 00:06:44*