

## *Problem statement*
https://leetcode.com/problems/maximal-square/description/
## *Approach*
![[Pasted image 20250817152443.png]]
## *Code*
```cpp
class Solution {
public:
    int maximalSquare(vector<vector<char>>& matrix) {
        int m = matrix.size();
        int n = matrix[0].size();
        vector<vector<int>> dp(m, vector<int>(n, 0));
        int maxele = 0;

        // Initialize first column
        for (int i = 0; i < m; i++) {
            dp[i][0] = matrix[i][0] - '0';
            maxele = max(maxele, dp[i][0]);
        }

        // Initialize first row
        for (int j = 0; j < n; j++) {
            dp[0][j] = matrix[0][j] - '0';
            maxele = max(maxele, dp[0][j]);
        }

        // Fill DP table
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][j] == '1') {
                    dp[i][j] = min({dp[i][j-1], dp[i-1][j], dp[i-1][j-1]}) + 1;
                    maxele = max(maxele, dp[i][j]);
                } else {
                    dp[i][j] = 0;
                }
            }
        }

        return maxele * maxele; // return area
    }
};
```