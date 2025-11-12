

## *Problem statement*

## *Approach*

## *Code*
```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        int N = s.size(), res = 0;
        vector<int> count(256, 0);
        for (int i = 0, j = 0; i < N; ++i) {
            count[s[i]]++;
            while (count[s[i]] > 1) {
                count[s[j++]]--;
            }
            res = max(res, i - j + 1);
        }
        return res;
    }
};
```
my code
```cpp
#include<unordered_map>
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        unordered_map<char,int>map;
        int i=0,j=0,res=0;
        while(j<s.size()){
            map[s[j]]++;
            if(map[s[j]]==1){
                res=max(res,j-i+1);
                j++;
            }else if(map[s[j]]>1){
                while(map[s[j]]>1){
                    map[s[i]]--;
                if(map[s[i]]==0){
                    map.erase(s[i]);
                }
                i++;
                }
                j++; 
            }
        }
        return res;
    }
};
```


