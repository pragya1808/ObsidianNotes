

## *Problem statement*
https://www.geeksforgeeks.org/problems/optimal-strategy-for-a-game-1587115620/1
## *Approach*
https://www.geeksforgeeks.org/dsa/optimal-strategy-for-a-game-dp-31/
![[Pasted image 20250816162212.png]]
![[Pasted image 20250816162231.png]]
## *Code*
```c++
class Solution {
  public:
    int helper(int i, int j, vector<int>& arr, vector<vector<int>>& dp) {
        if (i > j) return 0;
        if (dp[i][j] != -1) return dp[i][j];
        
        // If I take the first coin
        int takefirst = arr[i] + min(helper(i+2, j, arr, dp), helper(i+1, j-1, arr, dp));
        
        // If I take the last coin
        int takelast = arr[j] + min(helper(i+1, j-1, arr, dp), helper(i, j-2, arr, dp));
        
        return dp[i][j] = max(takefirst, takelast);
    }

    int maximumAmount(vector<int> &arr) {
        int n = arr.size();
        vector<vector<int>> dp(n, vector<int>(n, -1));
        return helper(0, n-1, arr, dp);
    }
};

```


