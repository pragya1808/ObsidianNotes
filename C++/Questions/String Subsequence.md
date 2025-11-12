

## *Problem statement*
https://www.geeksforgeeks.org/problems/find-number-of-times-a-string-occurs-as-a-subsequence3020/1
## *Approach*
https://www.geeksforgeeks.org/dsa/find-number-times-string-occurs-given-string/
![[Pasted image 20250817132159.png]]

## *Code*
```c++
class Solution {
  public:
    int countWays(string s1, string s2) {
        int n = s1.size(), m = s2.size();
        const int MOD = 1e9 + 7;

        // dp[i][j] = number of ways s2[0..i-1] appears in s1[0..j-1]
        vector<vector<long long>> dp(m+1, vector<long long>(n+1, 0));

        // base case: empty s2 is subsequence of any prefix of s1
        for (int j = 0; j <= n; j++) {
            dp[0][j] = 1;
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s2[i-1] == s1[j-1]) {
                    dp[i][j] = (dp[i-1][j-1] + dp[i][j-1]) % MOD;
                } else {
                    dp[i][j] = dp[i][j-1] % MOD;
                }
            }
        }

        return dp[m][n] % MOD;
    }
};

```


