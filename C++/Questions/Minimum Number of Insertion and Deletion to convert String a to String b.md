

## *Problem statement*
https://www.geeksforgeeks.org/problems/minimum-number-of-deletions4610/1?itm_source=geeksforgeeks&itm_medium=article&itm_campaign=practice_card
## *Approach*
![[Pasted image 20250407223743.png]]
## *Code*

```c++
class Solution {
  public:
    int minOperations(string &s1, string &s2) {
        int m=s1.size();
        int n=s2.size();
        int maxlen=0;
        vector<vector<int>>dp(m+1,vector<int>(n+1,0));
        
        for(int i=1;i<=m;i++){
            for(int j=1;j<=n;j++){
                if(s1[i-1]==s2[j-1]){
                dp[i][j]=1+dp[i-1][j-1];
                maxlen=max(dp[i][j],maxlen);
                }else{
                    dp[i][j]=max(dp[i-1][j],dp[i][j-1]);
                }
            }
        }
        int lcs=dp[m][n];
        return (m-lcs)+(n-lcs);
    }  
};
```

