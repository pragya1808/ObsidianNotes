

## *Problem statement*
https://takeuforward.org/plus/dsa/problems/divisors-of-a-number
## *Approach*

## *Code*
 Solution 1: Brute Force (O(n))
```cpp
class Solution {
public:
    vector<int> findDivisors(int n) {
        vector<int> divisors;
        
        for(int i = 1; i <= n; i++) {
            if(n % i == 0) {
                divisors.push_back(i);
            }
        }
        
        return divisors;
    }
};
```

Solution 2: Optimized (O(√n)) - Recommended
```cpp
class Solution {
public:
    vector<int> findDivisors(int n) {
        vector<int> divisors;
        
        // Only iterate till square root of n
        for(int i = 1; i * i <= n; i++) {
            if(n % i == 0) {
                divisors.push_back(i);
                
                // Add the corresponding divisor if it's different
                if(i != n / i) {
                    divisors.push_back(n / i);
                }
            }
        }
        // Sort the divisors
        sort(divisors.begin(), divisors.end());
        
        return divisors;
    }
};
```

