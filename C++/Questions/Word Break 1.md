

## *Problem statement*
https://leetcode.com/problems/word-break/submissions/1729393496/
## *Approach*
https://chatgpt.com/share/6897b401-8b48-8011-bc7b-c8f0dca8a85c
## *Code*
```c++
#include <unordered_set>
#include <vector>
#include <string>
using namespace std;

class Solution {
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> dict(wordDict.begin(), wordDict.end());
        int n = s.size();
        vector<bool> dp(n + 1, false);
        dp[0] = true; // empty string can be segmented
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && dict.find(s.substr(j, i - j)) != dict.end()) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[n];
    }
};

```


