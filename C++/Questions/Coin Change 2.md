 

## *Problem statement*
https://www.geeksforgeeks.org/problems/number-of-coins1824/1
## *Approach*
Similar to [[Coin Change 1]]
Here, we just needed to count the minimum number of coins needed to form the required sum.
We also needed a way to check if a possible demonition is possible, for that we used Integer.MAX_VALUE
## *Code*


```c++
class Solution {
public:
    int minCoins(vector<int> &coins, int sum) {
        int n = coins.size();
        vector<vector<int>> dp(n + 1, vector<int>(sum + 1, 0));

        // Initialize
        for (int j = 0; j <= sum; j++)
            dp[0][j] = INT_MAX - 1;
        for (int i = 0; i <= n; i++)
            dp[i][0] = 0;

        // Fill dp
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= sum; j++) {
                if (coins[i - 1] <= j)
                    dp[i][j] = min(dp[i - 1][j], 1 + dp[i][j - coins[i - 1]]);
                else
                    dp[i][j] = dp[i - 1][j];
            }
        }

        return dp[n][sum] == INT_MAX - 1 ? -1 : dp[n][sum];
    }
};
```