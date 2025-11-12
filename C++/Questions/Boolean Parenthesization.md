

## *Problem statement*
https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1
## *Approach*

https://chatgpt.com/share/68a0be71-4a60-8011-806d-2e1f98b9bc19

https://www.youtube.com/watch?v=pGVguAcWX4g&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go&index=38

https://www.geeksforgeeks.org/dsa/find-number-times-string-occurs-given-string/
## *Code*
```c++
// User function Template for C++
#include<unordered_map>
class Solution {
  public:
    unordered_map<string, int> dp; // memoization table

    // Evaluate a boolean operation
    bool evaluate(bool b1, bool b2, char op) {
        if (op == '&') return b1 & b2;
        else if (op == '|') return b1 | b2;
        return b1 ^ b2; // XOR
    }

    // Recursive function with memoization
    int solve(int i, int j, bool req, string &s) {
        // Base case: single symbol
        if (i == j) {
            if (req) return (s[i] == 'T');
            else return (s[i] == 'F');
        }

        // Unique key for memoization
        string key = to_string(i) + "_" + to_string(j) + "_" + to_string(req);
        if (dp.find(key) != dp.end()) return dp[key];

        int ans = 0;

        // Split at every operator (operators are at odd indices)
        for (int k = i + 1; k < j; k += 2) {
            int leftTrue  = solve(i, k - 1, true, s);
            int leftFalse = solve(i, k - 1, false, s);
            int rightTrue = solve(k + 1, j, true, s);
            int rightFalse= solve(k + 1, j, false, s);

            // Check all 4 combinations
            if (evaluate(true, true, s[k]) == req)
                ans += leftTrue * rightTrue;
            if (evaluate(true, false, s[k]) == req)
                ans += leftTrue * rightFalse;
            if (evaluate(false, true, s[k]) == req)
                ans += leftFalse * rightTrue;
            if (evaluate(false, false, s[k]) == req)
                ans += leftFalse * rightFalse;
        }

        return dp[key] = ans; // store result
    }

    // Main function called by GFG
    int countWays(string &s) {
        //dp.clear(); // clear memoization table
        return solve(0, s.size() - 1, true, s); // we want whole expr = True
    }
};
```


