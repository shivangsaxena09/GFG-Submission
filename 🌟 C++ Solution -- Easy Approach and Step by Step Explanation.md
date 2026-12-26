## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)

### Problem Description

**Task:** Given an array arr[] of distinct integers, find the minimum number of deques required to arrange the elements in increasing order.Process the elements from left to right. Each element must be inserted at either the front or the back of any existing deque, or into a new empty deque.Once inserted, an element cannot be moved or removed.After processing all elements, each deque must contain its elements in increasing order. The deques can be arranged in some order such that concatenating them gives the sorted array.Examples:Input: arr[] = [3, 6, 0, 9, 5, 4]Output: 2Explanation: After inserting 3, 6, 0, 9, deque holds [0, 3, 6, 9], and 5 cannot be inserted at either end while maintaining the increasing order. Hence, one deque is not enough. The elements can be arranged into two deques: [0, 3] and [4, 5, 6, 9]. Concatenating them forms a sorted array. Hence, the minimum number of deques required is 2.Input: arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]Output: 1Explanation: All elements can be inserted into a single deque to obtain [30, 35, 40, 45, 50, 55, 60, 65, 70, 75]. Hence, only one deque is required.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 20:55:20
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public int minDeques(int[] arr) {
        int n = arr.length;
        int[][] items = new int[n][2];
        for (int i = 0; i < n; i++) {
            items[i][0] = arr[i];
            items[i][1] = i;
        }
        Arrays.sort(items, Comparator.comparingInt(a -> a[0]));

        int deques = 0;
        int i = 0;
        while (i < n) {
            deques++;
            int prevIdx = items[i][1];
            boolean goingDown = true;
            i++;
            while (i < n) {
                int currIdx = items[i][1];
                if (goingDown) {
                    if (currIdx < prevIdx) {
                        prevIdx = currIdx;
                        i++;
                    } else {
                        goingDown = false;
                        prevIdx = currIdx;
                        i++;
                    }
                } else {
                    if (currIdx > prevIdx) {
                        prevIdx = currIdx;
                        i++;
                    } else {
                        break;
                    }
                }
            }
        }
        return deques;
    }
}
```

*Generated on: 26/12/2026, 20:56:14*