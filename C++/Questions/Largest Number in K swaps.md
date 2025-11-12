

## *Problem statement*
https://www.geeksforgeeks.org/problems/largest-number-in-k-swaps-1587115620/1
## *Approach*
https://www.youtube.com/watch?v=DOXoQfHyc7A&list=PL_z_8CaSLPWdbOTog8Jxk9XOjzUs3egMP&index=10
## *Code*
```c++
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    // Helper function to find the largest number after k swaps
    void solve(string &s, int k, string &res, int start) {
        if (k == 0 || start == s.size() - 1) {
            return;
        }

        char maximum = *max_element(s.begin() + start, s.end());

        // If the current digit is already the maximum, just move to next position
        if (maximum != s[start]) {
            for (int i = start + 1; i < s.size(); i++) {
                if (s[i] == maximum) {
                    swap(s[i], s[start]);
                    if (s.compare(res) > 0) {
                        res = s;
                    }
                    solve(s, k - 1, res, start + 1);
                    swap(s[i], s[start]); // backtrack
                }
            }
        } else {
            // Move to the next position without swap
            solve(s, k, res, start + 1);
        }
    }

    string findMaximumNum(string &s, int k) {
        string res = s;
        solve(s, k, res, 0);
        return res;
    }
};
```