## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)

### Problem Description

**Task:** Given an array arr[] of positive integers, construct a result array with the lexicographically largest possible permutation and the following conditions.Result array is initially empty.Process the elements of arr[] from left to right.For each processed element of arr[], insert it either at the beginning or at the end of the result array.Examples:Input: arr[] = [3, 1, 2, 4]Output: [4, 3, 1, 2]Explanation: Insert 3 into the empty array. Append 1 and 2 at the end, then insert 4 at the beginning to obtain the lexicographically largest permutation.Input: arr[] = [2, 5, 1, 7, 3]Output: [7, 5, 2, 1, 3]Explanation: Insert 2 at the beginning, followed by 5 and 7 at the beginning. Append 1 and 3 at the end to obtain the lexicographically largest permutation.Input: arr[] = [1, 2, 3, 4]Output: [4, 3, 2, 1]Explanation: Insert each element at the beginning to obtain the lexicographically largest permutation.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 09:49:59
- **Status:** Correct
- **Marks:** 2

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;

class Solution {
    public ArrayList<Integer> largestPermutation(int[] arr) {
        Deque<Integer> dq = new ArrayDeque<>();
        for (int x : arr) {
            if (dq.isEmpty() || x >= dq.peekFirst()) {
                dq.addFirst(x);
            } else {
                dq.addLast(x);
            }
        }
        return new ArrayList<>(dq);
    }
}
```

*Generated on: 23/12/2026, 09:50:44*