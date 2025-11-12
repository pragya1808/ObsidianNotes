

## *Problem statement*
https://leetcode.com/problems/longest-palindromic-subsequence/description/
## *Approach*
![[Pasted image 20250408101726.png]]
## *Code*
```c++
class Solution {
public:
   int longestPalindromeSubseq(string s1) {
   int m= s1.size();
   string s2 = s1;
   reverse(s2.begin(),s2.end());
   int n=s2.size();
   vector<vector<int>>dp(m+1,vector<int>(n+1,0));
   for(int i=1;i<=m;i++){
       for(int j=1;j<=n;j++){
           if(s1[i-1]==s2[j-1]){
               dp[i][j]=1+dp[i-1][j-1];
               }else{
               dp[i][j]=max(dp[i-1][j],dp[i][j-1])
               }
           }
       }
     return dp[m][n];
   }
};
```
