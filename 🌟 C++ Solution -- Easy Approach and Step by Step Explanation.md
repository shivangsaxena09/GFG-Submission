## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/card-rotation5834/1)

### Problem Description

**Task:** Given n cards numbered from 1 to n, find an initial arrangement of these cards such that the following process removes the cards in the order 1, 2, 3, …, n.Do the following for every number k from 1 to n:Move the first k cards one at a time. Each time, take the card from the front and place it at the back of the deck.After performing these k moves, remove the card at the front of the deck.The removed card must be equal to k. If it is, continue to the next value of k. Otherwise, the arrangement is invalid.Return the initial arrangement of the cards.Note: Exactly one valid arrangement exists for every n.Examples:Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
[2, 1, 4, 3] We initially have [2, 1, 4, 3] Step1, we move the first card to the end. Deck now is: [1, 4, 3, 2] Step2, we get 1. Hence we remove it. Deck now is: [4, 3, 2] Step3, we move the 2 front cards one by one to the end ([4, 3, 2] - > [3, 2, 4] - > [2, 4, 3]). Deck now is: [2, 4, 3] Step4, we get 2. Hence we remove it. Deck now is: [4, 3] Step5, we move the first 3 cards, [4, 3] - > [3, 4] - > [4, 3] - > [3, 4]. Deck now is: [3, 4] Step6, we get 3. Hence we remove it. Deck now is: [4]. Finally, we're left with a single card and thus, we stop. Input: n = 3Output: [3, 1, 2]Explanation:We initially have [3, 1, 2]Step1, we move the first card to the end. Deck now is: [1, 2, 3]Step2, we get 1. Hence we remove it. Deck now is: [2, 3]Step3, we move the 2 front cards one by one to the end ([2, 3] - > [3, 2] - > [2, 3]). Deck now is: [2, 3]Step4, we get 2. Hence we remove it. Deck now is: [3]. Finally, we're left with single card and thus, we stop.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 10:06:36
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public ArrayList<Integer> rotation(int n) {
        int[] tree = new int[n + 1];
        for (int i = 1; i <= n; i++) tree[i] = i & -i; 

        Integer[] res = new Integer[n];
        int pos = 0, high = Integer.highestOneBit(n);

        for (int k = 1; k <= n; k++) {
            int empty = n - k + 1;
            pos = (pos + k) % empty;
            int idx = 0, need = pos + 1;
            for (int step = high; step > 0; step >>= 1) {
                if (idx + step <= n && tree[idx + step] < need) {
                    idx += step;
                    need -= tree[idx];
                }
            }
            res[idx] = k;
            for (int i = idx + 1; i <= n; i += i & -i) tree[i]--;
        }
        return new ArrayList<>(Arrays.asList(res));
    }
}
```

*Generated on: 31/12/2026, 10:06:54*