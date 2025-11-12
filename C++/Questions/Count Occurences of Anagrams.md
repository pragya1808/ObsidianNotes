

## *Problem statement*
https://www.geeksforgeeks.org/problems/count-occurences-of-anagrams5839/1
## *Approach*
https://www.youtube.com/watch?v=MW4lJ8Y0xXk&list=PL_z_8CaSLPWeM8BDJmIYDaoQ5zuwyxnfj&index=6
## *Code*
```c++
#include <unordered_map>
using namespace std;

class Solution {
  public:
    int search(string pat, string txt) {
        int ans = 0;
        unordered_map<char, int> freq;
        for (int i = 0; i < pat.size(); i++) {
            freq[pat[i]]++;
        }
        int count = freq.size();
        int k = pat.size();
        int i = 0, j = 0;
        while (j < txt.size()) {
            freq[txt[j]]--;
            if (freq[txt[j]] == 0) count--;
            if (j - i + 1 < k) {
                j++;
            }
            else if (j - i + 1 == k) {
                if (count == 0) ans++;
                if (freq.find(txt[i]) != freq.end()) {
                    if (freq[txt[i]] == 0) count++;
                    freq[txt[i]]++;
                }
                i++;
                j++;
            }
        }
        return ans;
    }
};

```


