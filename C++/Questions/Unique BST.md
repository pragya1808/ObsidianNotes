

## *Problem statement*
https://leetcode.com/problems/unique-binary-search-trees/description/
## *Approach*
https://chatgpt.com/share/6873df1c-97f0-8011-992a-82f02499af8f
## *Code*
```cpp
class Solution {
public:
    int numTrees(int n) {
        vector<int> dp(n + 1, -1);
        return countTrees(n, dp);
    }

    int countTrees(int n, vector<int>& dp) {
        if (n <= 1) return 1;
        if (dp[n] != -1) return dp[n];

        int total = 0;
        for (int root = 1; root <= n; ++root) {
            int left = countTrees(root - 1, dp);
            int right = countTrees(n - root, dp);
            total += left * right;
        }

        dp[n] = total;
        return total;
    }
};
```


