

## *Problem statement*
https://leetcode.com/problems/longest-common-subsequence/description/
## *Approach*
![[Pasted image 20250406184535.png]]
![[Pasted image 20250406201851.png]]
## *Code*


```c++
#include <iostream>
#include <vector>
#include <string>
using namespace std;
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size();
    int n = text2.size();
    // Create a 2D DP table
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    // Fill the table
    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (text1[i - 1] == text2[j - 1]) {
                // Characters match, add 1 to the previous diagonal value
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                // Take the max from left or top cell
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    // The bottom-right cell contains the length of LCS
    return dp[m][n];
}

```
