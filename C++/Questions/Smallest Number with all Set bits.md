

## *Problem statement*
https://leetcode.com/problems/smallest-number-with-all-set-bits/?envType=daily-question&envId=2025-11-04
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int smallestNumber(int n) {
        int i=1;
        while(i<=n){
            i*=2;
        }
        return i-1;
    }
};
```

