

## *Problem statement*
https://www.geeksforgeeks.org/problems/get-minimum-squares0538/1
## *Approach*
https://chatgpt.com/share/68a749a7-4764-8011-856a-bc27ccb7e7a7
## *Code*
```c++
// User function Template for C++
#include<climits>
class Solution {
  public:
    int MinSquares(int n) {
        // Code here
        vector<int>sq;
        vector<int>dp(n+1,INT_MAX);
        dp[0]=0;
        for (int j = 1; j*j <= n; ++j) sq.push_back(j*j);
        
        for(int i=0;i<=n;i++){
            for(int s:sq){
                if(s>i)break;
                dp[i]=min(dp[i],dp[i-s]+1);
                
            }
        }
        return dp[n];
    }
};
```


