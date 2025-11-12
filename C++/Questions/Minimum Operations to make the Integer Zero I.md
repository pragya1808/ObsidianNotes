

## *Problem statement*
https://leetcode.com/problems/minimum-operations-to-make-the-integer-zero/description/?envType=daily-question&envId=2025-09-05
## *Approach*
https://www.youtube.com/watch?v=YLKbecs9LIU

any number less than or equal to 2^t
can be represented in minimum t bits.

- this gives error![[Pasted image 20250905223345.png]]
- while this does not![[Pasted image 20250905223435.png]]
- WHY? answer below- ![[Pasted image 20250905223453.png]]
- 
## *Code*
```cpp
class Solution {
public:
    int makeTheIntegerZero(int num1, int num2) {
        for (long long t = 1; t <= 60; t++) {
            long long val = (long long)num1 - t*(long long)num2;
            // if val becomes negative and num2 > 0, no point checking further
            if (val < 0) break;
            int bits=__builtin_popcountll(val);
            if ( bits<= t && t <= val) {
                return (int)t;
            }
        }
        return -1;
    }
};
```



