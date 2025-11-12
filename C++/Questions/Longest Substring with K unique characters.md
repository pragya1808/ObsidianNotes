

## *Problem statement*
https://www.geeksforgeeks.org/problems/longest-k-unique-characters-substring0853/1
## *Approach*
https://www.youtube.com/watch?v=Lav6St0W_pQ&list=PL_z_8CaSLPWeM8BDJmIYDaoQ5zuwyxnfj&index=10
## *Code*
```c++
#include <unordered_map>
class Solution {
  public:
    int longestKSubstr(string &s, int k) {
        unordered_map<char, int> map;
        int i = 0, j = 0;
        int length = -1;
        while (j < s.size()) {
            map[s[j]]++;
            if (map.size() < k) {
                j++;
            } 
            else if (map.size() > k) {
                while (map.size() > k) {
                    map[s[i]]--;
                    if (map[s[i]] == 0) {
                        map.erase(s[i]);
                    }
                    i++;
                }
                j++; // ✅ important: move j forward AFTER shrinking
            } 
            else { // map.size() == k
                length = max(length, j - i + 1);
                j++;
            }
        }
        return length;
    }
};

```