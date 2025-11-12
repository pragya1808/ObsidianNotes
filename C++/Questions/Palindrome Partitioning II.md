

## *Problem statement*
https://leetcode.com/problems/palindrome-partitioning-ii/
## *Approach*
[[Palindrome Partitioning I]]
## *Code*
my code:
```cpp
#include <climits>
#include <vector>
using namespace std;

class Solution {
public:
    vector<vector<int>> dp;
    vector<vector<bool>> pal;  // palindrome memo

    void precomputePalindrome(string &s) {
        int n = s.size();
        pal.assign(n, vector<bool>(n, false));
        for(int i = 0; i < n; i++) {
            pal[i][i] = true;  // single char
        }
        for(int len = 2; len <= n; len++) {
            for(int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                if(s[i] == s[j]) {
                    if(len == 2) pal[i][j] = true;
                    else pal[i][j] = pal[i+1][j-1];
                }
            }
        }
    }

    int solve(string &s, int i, int j) {
        if(i >= j || pal[i][j]) return 0;   // no cut needed
        if(dp[i][j] != -1) return dp[i][j];

        int res = INT_MAX;
        for(int k = i; k < j; k++) {
            if(pal[i][k]) {  // only cut if left part is palindrome
                int right = solve(s, k+1, j);
                res = min(res, 1 + right);
            }
        }
        return dp[i][j] = res;
    }

    int minCut(string s) {
        int n = s.size();
        dp.assign(n, vector<int>(n, -1));
        precomputePalindrome(s);
        return solve(s, 0, n-1);
    }
};
```
better code:

For each starting index `l`:
- Check every possible ending index `r` ≥ `l`.
- If `s[l..r]` is palindrome:
    - One cut is needed for `s[l..r]`, plus whatever cuts needed for the suffix starting at `r+1`.
    - So candidate = `1 + dp[r+1]`.
    - Take the minimum.
```cpp
class Solution {
public:
    int minCut(const string& s) {
        int n = s.size();
        vector isPalindrome(n, vector<bool>(n));
        for(int l = 0; l < n; l++) {
            for(int r = l; r <= l + 1; r++) {
                if(s[l] != s[r]) break;
                int a = l, b = r;
                do {
                    isPalindrome[a][b] = true;
                    a--, b++;
                }while(0 <= a && b < n && s[a] == s[b]);
            }
        }
        vector<int> dp(n + 1, 2048);
        dp[n] = 0;
        for(int l = n - 1; l >= 0; l--) {
            for(int r = l; r < n; r++) {
                if(isPalindrome[l][r]) {
                    dp[l] = min(dp[l], 1 + dp[r + 1]);
                }
            }
        }
        return dp[0] - 1;
    }
};
```

