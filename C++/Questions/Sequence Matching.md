

## *Problem statement*
https://www.geeksforgeeks.org/problems/check-for-subsequence4930/1?itm_source=geeksforgeeks&itm_medium=article&itm_campaign=practice_card
## *Approach*
lcs == reqAnsSubstringLength
Takes O(n^2) time can be optimized
## *Code*

Unoptimised code:(approach 1)
```c++
class Solution{
    public:
    bool isSubSequence(string A, string B) 
    {
        int m=A.length();
        int n=B.length();
        vector<vector<int>>dp(m+1,vector<int>(n+1,0));
        for(int i=1;i<=m;i++){
            for(int j=1;j<=n;j++){
                if(A[i-1]==B[j-1]){
                    dp[i][j]=1+dp[i-1][j-1];
                }else{
                    dp[i][j]=max(dp[i-1][j],dp[i][j-1]);
                }
            }
        }
        if(dp[m][n]==m){
            return true;
        }else{
            return false;
        }
    }
};
```

Approach 2:

Optimised code:
class Solution {
```c++
public:
    bool isSubSequence(string A, string B) {
        int m = A.length(), n = B.length();
        int i = 0, j = 0;

        // Move through both strings
        while (i < m && j < n) {
            if (A[i] == B[j]) {
                i++;
            }
            j++;
        }

        return i == m;
    }
};
```