


## *Problem statement*
https://leetcode.com/problems/armstrong-number/description/
## *Approach*
You are given an integer n. You need to check whether it is an armstrong number or not. Return true if it is an armstrong number, otherwise return false.

An armstrong number is a number which is equal to the sum of the digits of the number, raised to the power of the number of digits.
## *Code*
```c++
class Solution {
public:
    bool isArmstrong(int n) {
        // Count the number of digits
        int original = n;
        int digits = 0;
        int temp = n;
        
        while(temp != 0) {
            digits++;
            temp /= 10;
        }
        
        // Calculate sum of each digit raised to power of total digits
        int sum = 0;
        temp = n;
        
        while(temp != 0) {
            int digit = temp % 10;
            sum += pow(digit, digits);
            temp /= 10;
        }
        
        // Check if sum equals original number
        return sum == original;
    }
};
```


