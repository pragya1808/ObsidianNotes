

## *Problem statement*
Count of Subsets with Sum Equal To X
## *Approach*
Same as [[Subset Sum Problem]] replace boolean array with integer and instead of doing **or** add the results.

**Missing modulo condition (if required by problem)**

- The Perfect Sum problem on most platforms requires taking `mod 1e9+7` to avoid overflow.
**Overflow risk**  
The number of subsets of an array with `n` elements is `2^n`.
- For `n = 50`, `2^50 ≈ 1.12 × 10^15` — this already exceeds `int` range and is close to 64-bit limits.
- For `n = 100`, `2^100` is astronomically huge and will overflow even a 64-bit integer.  
    Taking `% 1e9+7` keeps numbers small and safe.
## *Code*
```c++
class Solution {
public:
    int perfectSum(vector<int>& arr, int target) {
        int len = arr.size();
        const int MOD = 1e9 + 7;
        vector<vector<int>> dp(len + 1, vector<int>(target + 1, 0));
        // Base case: sum = 0 can be formed by taking empty subset
        for (int i = 0; i <= len; i++) {
            dp[i][0] = 1;
        }
        for (int i = 1; i <= len; i++) {
            for (int j = 0; j <= target; j++) {
                if (arr[i - 1] <= j) {
                    dp[i][j] = (dp[i - 1][j - arr[i - 1]] + dp[i - 1][j]) % MOD;
                } else {
                    dp[i][j] = dp[i - 1][j];
                }
            }
        }
        return dp[len][target];
    }
};
```


