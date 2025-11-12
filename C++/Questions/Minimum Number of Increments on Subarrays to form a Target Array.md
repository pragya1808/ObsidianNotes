

## *Problem statement*
https://leetcode.com/problems/minimum-number-of-increments-on-subarrays-to-form-a-target-array/?envType=daily-question&envId=2025-11-04
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int minNumberOperations(vector<int>& target) {
        int minop=target[0];
        for(int i=1;i<target.size();i++){
            if(target[i]>target[i-1]){
                minop+=(target[i]-target[i-1]);
            }
        }
        return minop;
    }
};
```


