

## *Problem statement*
Given a string S, find and return all the possible permutations of the input string.

**Note 1 : The order of permutations is not important.** **Note 2 : If original string contains duplicate characters, permutations will also be duplicates.**
##### Sample Input :

```
abc
```
##### Sample Output :
```
abc
acb
bac
bca
cab
cba
```
## *Code*
![[Pasted image 20250108200405.png]]
```c++
#include <unordered_set>
class Solution {
public:
    void permute(string &ip, string op, vector<string> &res) {
        if (ip.size() == 0) {
            res.push_back(op);
            return;
        }

        unordered_set<char> map;  // to avoid choosing same character again
        for (int i = 0; i < ip.size(); i++) {
            if (map.find(ip[i]) == map.end()) {
                map.insert(ip[i]);
                string newIp = ip.substr(0, i) + ip.substr(i + 1);
                string newop = op + ip[i];
                permute(newIp, newop, res);
            }
        }
    }
    vector<string> findPermutation(string &s) {
        vector<string> res;
        permute(s, "", res);
        sort(res.begin(), res.end());  // for lexicographical order
        return res;
    }
};

```
## *Approach*

![[Pasted image 20250108200905.png]]
