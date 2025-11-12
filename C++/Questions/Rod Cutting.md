

## *Problem statement*
https://www.geeksforgeeks.org/problems/rod-cutting0840/1?utm_source=gfg&utm_medium=article&utm_campaign=bottom_sticky_on_article
## *Approach*
same as [[Unbounded Knapsack]]
except that here i is the weight
https://chatgpt.com/share/689f40aa-d550-8011-a6e4-887c51242edb

```
dp[i][j] = Maximum value obtainable
           using the first i piece sizes (1..i)
           for a rod length of j
```
 **4. Transition Formula**
For each `i` (piece length) and `j` (rod length):
 **Case 1: Can we cut length `i`?**
If `i <= j`:
```
dp[i][j] = max(
    price[i] + dp[i][j - i],   // take this piece (stay at same row because unlimited)
    dp[i - 1][j]               // skip this piece (move to smaller piece length)
)
```
Here:
- `price[i] + dp[i][j - i]` → **take the piece** and reduce rod length by `i`.
- `dp[i - 1][j]` → **skip the piece** and see the best with smaller lengths.

**Case 2: Piece too big**
If `i > j`:
```
dp[i][j] = dp[i - 1][j]   // can't take it

```

**Approach 2: DP – Bottom-Up (Efficient)**
We build the solution iteratively.
**Idea:**
- `dp[len]` = maximum price for rod length `len`.
- For each rod length from 1 to `n`, try cutting it into `i` + `(len - i)` and take the best.
```c++
#include <bits/stdc++.h>
using namespace std;
int cutRod(vector<int> &price) {
    int n = price.size() - 1; // because 1-indexed
    vector<int> dp(n + 1, 0);

    for (int len = 1; len <= n; len++) {
        for (int cut = 1; cut <= len; cut++) {
            dp[len] = max(dp[len], price[cut] + dp[len - cut]);
        }
    }
    return dp[n];
}
```
## *Code*

``` c++
class Solution {
  public:
    int cutRod(vector<int> &price) {
        int n=price.size();
        vector<vector<int>>dp(n+1,vector<int>(n+1,0));
        for(int i=0;i<=n;i++){
            dp[i][0]=0;
        }
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                if(i<=j){
                    dp[i][j]=max(dp[i-1][j],price[i-1]+dp[i][j-i]);
                }else{
                    dp[i][j]=dp[i-1][j];
                }
            }
        }
        return dp[n][n];
    }
};

```

