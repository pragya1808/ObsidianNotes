

## *Problem statement*
https://leetcode.com/problems/valid-palindrome/description/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        string res="";
        for(int i=0;i<s.size();i++){
            if(isalnum(s[i])){
                res+=tolower(s[i]);
            }
        }
        int i=0,j=res.size()-1;
        while(i<j){
            if(res[i]==res[j]){
                i++;
                j--;
            }else{
                return false;
            }
        }
        return true;
    }
};
```