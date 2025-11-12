

## *Problem statement*
https://leetcode.com/problems/divide-a-string-into-groups-of-size-k/description/?envType=daily-question&envId=2025-06-22
## *Approach*
![[Pasted image 20250622143341.png]]
## *Code*
first approach:
```cpp
class Solution {
public:
    vector<string> divideString(string s, int k, char fill) {
        vector<string>res;
        string str= "";
        int i=0,n=s.length(),key=0;
        while(i<n){
            str+=s[i];
            i++;
            key++;
            if(key==k){
                res.push_back(str);
                key=0;
                str="";
            }
        }    
        if(key!=0){
            while(key<k){
                str+=fill;
                key++;
            }
            res.push_back(str);
        }
        
        return res;
    }
};
```
OPTIMISED 0ms solution:
```cpp
class Solution {
public:
    vector<string> divideString(string s, int k, char fill) {
        vector<string> vec;
        bool filled = false;
        string temp = "";
        for(int i = 0;i < s.size();i++){
            if(temp.size() < k){
                temp += s[i];
            }
            else{
                vec.push_back(temp);
                temp.clear();
                temp += s[i];
            }
        }
        if(temp.size() == k){
            vec.push_back(temp);
            return vec;
        }
        while(temp.size() < k){
            filled = true;
            temp += fill;
        }
        if(filled)
            vec.push_back(temp);
        return vec;
    }
};
```



