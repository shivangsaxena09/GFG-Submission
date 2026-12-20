## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)

### Problem Description

**Task:** Given two strings s1 and s2, find the length of the longest substring that appears in both strings.Note: The comparison is case-sensitive, meaning uppercase and lowercase characters are considered different (e.g., 'A' ≠ 'a').Examples:Input: s1 = "acbc", s2 = "abc"Output: 2Explanation: The longest common substring is "bc", which has a length of 2.Input: s1 = "YZ", s2 = "yz"

#### Examples

##### Example 1

- **Output:**
```text
0Explanation: Comparison is case-sensitive, so 'Y' ≠ 'y' and 'Z' ≠ 'z'. Hence, no common substring exists.Input: s1 = "abc", s2 = ""Output: 0Explanation: Since the second string is empty, no common substring exists.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 12:23:24
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int longCommSubstr(String s1, String s2) {
        int m = s1.length();
        int n = s2.length();
        int[] prev = new int[n + 1];
        int ans = 0;

        for (int i = 1; i <= m; i++) {
            int[] curr = new int[n + 1];
            char c1 = s1.charAt(i - 1);
            for (int j = 1; j <= n; j++) {
                if (c1 == s2.charAt(j - 1)) {
                    curr[j] = prev[j - 1] + 1;
                    if (curr[j] > ans) {
                        ans = curr[j];
                    }
                }
            }
            prev = curr;
        }

        return ans;
    }
}
```

*Generated on: 20/12/2026, 12:23:52*