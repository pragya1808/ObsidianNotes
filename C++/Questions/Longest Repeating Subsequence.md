

## *Problem statement*
https://www.geeksforgeeks.org/problems/longest-repeating-subsequence2004/1?itm_source=geeksforgeeks&itm_medium=article&itm_campaign=practice_card
## *Approach*
![[Pasted image 20250408204811.png]]
## *Code*
```c++
class Solution {
  public:
    int LongestRepeatingSubsequence(string &s) {
        int m=s.length();
        vector<vector<int>>dp(m+1,vector<int>(m+1,0));
        for(int i=1;i<=m;i++){
            for(int j=1;j<=m;j++){
                if(s[i-1]==s[j-1]&&i!=j){
                    dp[i][j]=1+dp[i-1][j-1];
                }else{
                    dp[i][j]=max(dp[i-1][j],dp[i][j-1]);
                }
            }
        }
        return dp[m][m];
    }
};
```


