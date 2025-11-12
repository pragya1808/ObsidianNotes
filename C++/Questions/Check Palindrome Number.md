

## *Problem statement*
https://leetcode.com/problems/palindrome-number/submissions/1808366245/
## *Approach*

## *Code*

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
    
    bool isPalindrome(int x) {
        // Negative numbers are not palindromes
        if (x < 0) return false;
        
        // Compare x with its reverse
        return x == reverse(x);
    }
};
```
