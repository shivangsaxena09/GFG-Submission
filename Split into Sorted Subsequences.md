## 01. Split into Sorted Subsequences

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/split-into-subsequences/1)

### Problem Description

**Task:** Given an arr[] of integers, partition the array into the minimum number of subsequences such that every subsequence is strictly decreasing. Return the minimum number of subsequences required. Note: A subsequence is formed by deleting zero or more elements from the array without changing the relative order of the remaining elements.Examples:Input: arr[] = [3, 5, 1, 2]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** We can split the array into two subsequences. [3, 1], [5, 2] Both are strictly decreasing subsequence.

##### Example 2

- **Input:**
```text
arr[] = [3, 3, 3]
```
- **Output:**
```text
3
```
- **Explanation:** We need strictly decreasing subsequences so 3 subsequence is required i.e. [3], [3] and [3].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 00:07:46
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public int minDecreasingSub(ArrayList<Integer> arr) {
        int[] tails = new int[arr.size()];
        int size = 0;

        for (int x : arr) {
            int lo = 0, hi = size;
            while (lo < hi) { 
                int mid = (lo + hi) >>> 1;
                if (tails[mid] > x) hi = mid;
                else lo = mid + 1;
            }
            tails[lo] = x;
            if (lo == size) size++;
        }
        return size;
    }
}
```

*Generated on: 01/01/2027, 00:08:12*