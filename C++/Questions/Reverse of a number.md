

## Problem statement
https://leetcode.com/problems/reverse-integer/submissions/1808362304/
## Approach

## Code
```cpp
class Solution {
public:
    int reverse(int x) {
        long long rev = 0;
        while(x != 0) {
            long long last = x % 10;
            // Check for overflow BEFORE updating rev
            if (rev > INT_MAX / 10 || rev < INT_MIN / 10) {
                return 0;
            }
            rev = rev * 10 + last;
            x = x / 10;
        }
        return rev;
    }
};
```
![[Pasted image 20241222155134.png]]

