## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)

### Problem Description

**Task:** Given an integer n and an array arr[] of size k, representing the first k terms of a sequence, find the term F(n). Each subsequent term is defined as the product of the previous k terms.The sequence is defined as follows:F(i) = arr[i], for 0 ≤ i < k.F(i) = F(i - 1) × F(i - 2) × ... × F(i - k), for i ≥ k.Here, F(i) represents the term at index i. Since the answer can be very large, return it modulo 10⁹ + 7.Note: The sequence follows zero-based indexing.Examples:Input: n = 5, arr[] = [1, 2]Output: 32Explanation: Each term is the product of the previous two terms. The sequence is [1, 2, 2, 4, 8, 32]. Therefore, F_5 = 32.Input: n = 5, arr[] = [1, 2, 3]Output: 648Explanation: Each term is the product of the previous three terms. The sequence is [1, 2, 3, 6, 36, 648]. Therefore, F_5 = 648.Input: n = 7, arr[] = [2, 3]Output: 408146688Explanation: The sequence is [2, 3, 6, 18, 108, 1944, 209952, 408146688]. Therefore, F_7 = 408146688.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 12:33:17
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    private static final long MOD = 1_000_000_007L;

    public int findNthTerm(int n, int[] arr) {
        int k = arr.length;
        if (n < k) {
            return (int) (arr[n] % MOD);
        }

        long[] seq = new long[n + 1];
        long prod = 1;
        int zeroCount = 0;

        for (int i = 0; i < k; i++) {
            long val = arr[i] % MOD;
            seq[i] = val;
            if (val == 0) {
                zeroCount++;
            } else {
                prod = (prod * val) % MOD;
            }
        }

        for (int i = k; i <= n; i++) {
            long cur = (zeroCount > 0) ? 0L : prod;
            seq[i] = cur;

            long out = seq[i - k];
            if (out == 0) {
                zeroCount--;
            } else {
                prod = (prod * modPow(out, MOD - 2, MOD)) % MOD;
            }

            if (cur == 0) {
                zeroCount++;
            } else {
                prod = (prod * cur) % MOD;
            }
        }

        return (int) seq[n];
    }

    private long modPow(long base, long exp, long mod) {
        long res = 1;
        base %= mod;
        while (exp > 0) {
            if ((exp & 1L) == 1L) {
                res = (res * base) % mod;
            }
            base = (base * base) % mod;
            exp >>= 1L;
        }
        return res;
    }
}
```

*Generated on: 25/12/2026, 12:33:45*