

## *Problem statement*
https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1
## *Approach*
https://www.geeksforgeeks.org/dsa/fractional-knapsack-problem/
## *Code*
```c++
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    // Comparison function to sort items based on value/weight ratio
    static bool compare(vector<int>& a, vector<int>& b) {
        double r1 = (1.0 * a[0]) / a[1];
        double r2 = (1.0 * b[0]) / b[1];
        return r1 > r2;
    }

    double fractionalKnapsack(vector<int>& val, vector<int>& wt, int capacity) {
        int n = val.size();

        // Store items as {value, weight}
        vector<vector<int>> items(n, vector<int>(2));
        for (int i = 0; i < n; i++) {
            items[i][0] = val[i];
            items[i][1] = wt[i];
        }

        // Sort items by value/weight ratio
        sort(items.begin(), items.end(), compare);

        double res = 0.0;
        int currentCapacity = capacity;

        // Pick items
        for (int i = 0; i < n; i++) {
            if (items[i][1] <= currentCapacity) {
                // take whole item
                res += items[i][0];
                currentCapacity -= items[i][1];
            } else {
                // take fraction
                res += (1.0 * items[i][0] / items[i][1]) * currentCapacity;
                break;
            }
        }
        return res;
    }
};
```


