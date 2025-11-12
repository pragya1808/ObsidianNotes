

## *Problem statement*
https://leetcode.com/problems/minimum-window-substring/
## *Approach*
https://www.youtube.com/watch?v=iwv1llyN6mo&list=PL_z_8CaSLPWeM8BDJmIYDaoQ5zuwyxnfj&index=13

https://chatgpt.com/share/688a6532-7808-8011-bf12-dae25e297668
## *Code*
```cpp
class Solution {
public:
    string minWindow(string s, string t) {
        //O(m.(n+m))
        // int m=s.size();
        // int n=t.size();
        // int len=1e9;
        // int startIdx=-1;
        // for(int i=0; i<m; i++){
        //     int hash[256]={0};
        //     int cnt=0;
        //     for(int k=0; k<n; k++) hash[t[k]]++;
        //     for(int j=i; j<m; j++){
        //         if(hash[s[j]]>0) cnt++;
        //         hash[s[j]]--;
        //         if(cnt==n){
        //             if(len> j-i+1){
        //                 len=j-i+1;
        //                 startIdx= i;
        //             }
        //             break;
        //         }
        //     }
        // }
        // if(len==1e9) return "";
        // return s.substr(startIdx, len);






        int m=s.size();
        int n=t.size();
        if(m<n) return "";
        if(s==t) return s;
        int l=0;
        int r=0;
        int hash[256]={0};
        for(int i=0; i<n; i++){
            hash[t[i]]++;
        }
        int cnt=0;
        int len=1e9;
        int startIdx=-1;
        while(r<m){
            if(hash[s[r]]>0) cnt++;
            hash[s[r]]--;
            while(cnt==n){
                if(r-l+1<len){
                    len=r-l+1;
                    startIdx=l;
                }
                hash[s[l]]++;
                if(hash[s[l]]>0) cnt=cnt-1;
                l++;
            }
            r++;
        }
        if(startIdx==-1) return "";
        return s.substr(startIdx, len);
    }
};
```


```cpp
#include <unordered_map>
#include <string>
using namespace std;

class Solution {
public:
    string minWindow(string s, string t) {
        if (s.size() < t.size()) return "";

        unordered_map<char, int> required;
        for (char c : t) {
            required[c]++;
        }

        int left = 0, right = 0;
        int minLen = INT_MAX, minStart = 0;
        int need = required.size();  // unique chars needed
        int have = 0;

        unordered_map<char, int> window;

        while (right < s.size()) {
            char c = s[right];
            window[c]++;

            // Check if this character meets the requirement
            if (required.count(c) && window[c] == required[c]) {
                have++;
            }

            // Try to shrink the window if all required chars are present
            while (have == need) {
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    minStart = left;
                }

                // Shrink the window
                char leftChar = s[left];
                window[leftChar]--;
                if (required.count(leftChar) && window[leftChar] < required[leftChar]) {
                    have--;
                }

                left++;
            }

            right++;
        }

        return (minLen == INT_MAX) ? "" : s.substr(minStart, minLen);
    }
};
```


