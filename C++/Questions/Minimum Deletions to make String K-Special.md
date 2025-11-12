

## *Problem statement*
https://leetcode.com/problems/minimum-deletions-to-make-string-k-special/description/?envType=daily-question&envId=2025-06-21
## *Approach*
https://www.youtube.com/watch?v=tzmODLfpnnQ
https://chatgpt.com/share/6856647a-69a0-8011-99cd-67e27a5ade96
## *Code*
###### Approach 1
```cpp
#include <unordered_map>
#include <vector>
#include <algorithm>
using namespace std;
class Solution {
public:
    int minimumDeletions(string word, int k) {
        unordered_map<char, int> freq;
        for (char ch : word) {
            freq[ch]++;
        }
        vector<int> freqs;
        for (auto &[ch, count] : freq) {
            freqs.push_back(count);
        }
        sort(freqs.begin(), freqs.end());
        int res = word.length();
        int n = freqs.size();
        for (int i = 0; i < n; i++) {
            int base = freqs[i];
            int deletions = 0;
            for (int j = 0; j < n; j++) {
                if (freqs[j] < base) {
                    deletions += freqs[j];
                } else if (freqs[j] > base + k) {
                    deletions += freqs[j] - (base + k);  
                }
            }
            res = min(res, deletions);
        }
        return res;
    }
};
```
###### Approach 2
```cpp
class Solution {
public:
   int minimumDeletions(string word, int k) {
    vector<int> freq(26, 0);
    int deleted = 0, ans = word.size();
    for(auto c: word) freq[c-'a']++;             // find frequency of each chars
    sort(freq.begin(), freq.end());              // sort the freq array
    for(int i = 0; i < freq.size(); ++i){        // Iterate over freq 
        int res = deleted, minFreq = freq[i];    // consider the current freq as the min freq after deletion. Also add the already deleted freq to temporary result
        for(int j = freq.size()-1; j > i; --j){  // iterate over freq array to evaluate the chars to be deleted from the higher freq side of the freq array
            if(freq[j] - minFreq <= k) break;    // Once condition is satisfied then exit from the loop
            res += freq[j] - minFreq - k;        // accumulate on the result - number of items to be deleted
        }
        ans = min(ans, res);                     // keep tracking the min possible value
        deleted += freq[i];                      // update the deleted freq with current freq
    }
    return ans;
}
};
```


