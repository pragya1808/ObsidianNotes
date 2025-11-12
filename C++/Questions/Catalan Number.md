Cn = C(i-1)XC(n-i)
Cn-1 = C(i-1)XC(n-i-1)

## *Problem statement*
http://geeksforgeeks.org/problems/nth-catalan-number0817/1
## *Approach*

## *Code*
```c++
class Solution {
public:
    long long findCatalan(int n) {
        vector<long long> catalan(n + 1, 0);
        catalan[0] = 1;
        catalan[1] = 1;
        for(int i = 2; i <= n; i++){
            for(int j = 0; j < i; j++){
                catalan[i] += catalan[j] * catalan[i - 1 - j];
            }
        }
        return catalan[n];
    }
};
```


```c++
class Solution {
public:
    // Function to find the nth catalan number.
    vector<int> table;  // Just declare it here
    
    int findCatalan(int n) {
        if(table.empty()) {
            table.resize(1025, 0);  // Initialize when first used
        }
        
        if(table[n] != 0) {
            return table[n];
        }
        
        if(n <= 1) {
            table[n] = 1;
            return 1;
        }
        
        table[n] = 0;
        for(int i = 0; i < n; i++) {
            table[n] += findCatalan(i) * findCatalan(n-1-i);
        }
        return table[n];
    }
};
```