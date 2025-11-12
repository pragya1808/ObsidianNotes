

## *Problem statement*
https://www.geeksforgeeks.org/matrix-chain-multiplication-dp-8/
## *Approach*
![[Pasted image 20250816195730.png]]%
## *Code*
```c++
class Solution {
public:
    int dp[501][501];
    int solve(vector<int>&arr, int i, int j) {
        if (i >= j)
            return 0;
        if (dp[i][j] != -1)
            return dp[i][j];
        int res = INT_MAX;
        for (int k = i; k < j; k++) {
            int temp = solve(arr, i, k) + solve(arr, k + 1, j) + arr[i - 1] *                           arr[k] * arr[j];
            res = min(res, temp);
        }
        return dp[i][j] = res;
    }

    int matrixMultiplication(vector<int>&arr) {
        int N=arr.size();
        // Initialize dp array with -1
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < N; j++) {
                dp[i][j] = -1;
            }
        }
        return solve(arr, 1, N - 1);
    }
};
```



