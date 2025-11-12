

## *Problem statement*

## *Approach*
https://www.geeksforgeeks.org/dsa/print-shortest-common-supersequence/
```
 Base Cases:
- dp[0][j]: If s1 is empty, SCS is all characters of s2, so dp[0][j] = j.
- dp[i][0]: If s2 is empty, SCS is all characters of s1, so dp[i][0] = i.
```
![[Pasted image 20250815205121.png]]


 ***Construct the SCS***
The DP table is filled row by row, starting from `dp[0][0]` up to `dp[m][n]`, where `m` and `n` are the lengths of `s1` and `s2`. After filling the table, `dp[m][n]` contains the length of the shortest common supersequence.

- Begin at the bottom-right cell (`dp[m][n]`), representing the SCS for the full strings `s1` and `s2`.
- **Case 1 (Characters Match):***
    - If `s1[i-1] == s2[j-1]`, the current character is part of the SCS.
    - Add it to the result and move diagonally (`i--, j--`).
- ***Case 2 (Characters Differ):***
    - Compare `dp[i-1][j]` and `dp[i][j-1]` to find the smaller value.
    - If `dp[i-1][j] < dp[i][j-1]`, include `s1[i-1]` in the result and move up (`i--`).
    - Otherwise, include `s2[j-1]` and move left (`j--`).
- ***Handling Remaining Characters:***
    - If `i == 0`, append the remaining characters of `s2` to the result.
    - If `j == 0`, append the remaining characters of `s1` to the result.
- **Reverse the Result:***
    - Since the result is built backward, reverse it at the end to obtain the final SCS.
## *Code*
```c++
#include <bits/stdc++.h>
using namespace std;

// Function to find and print the shortest common
// supersequence of two strings.
string shortestCommonSupersequence(string& s1, string& s2) {
    int m = s1.size(), n = s2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    // Filling the dp table
    for (int i = 0; i <= m; i++) {
        for (int j = 0; j <= n; j++) {
            if (i == 0) {
                dp[i][j] = j;
            } else if (j == 0) {
                dp[i][j] = i;
            } else if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    // Constructing the shortest supersequence from dp table
    int i = m, j = n;
    string result = "";
    while (i > 0 && j > 0) {
        if (s1[i - 1] == s2[j - 1]) {
            result += s1[i - 1];
            i--, j--;
        } else if (dp[i - 1][j] < dp[i][j - 1]) {
            result += s1[i - 1];
            i--;
        } else {
            result += s2[j - 1];
            j--;
        }
    }

    // Adding remaining characters
    while (i > 0) {
        result += s1[i - 1];
        i--;
    }
    while (j > 0) {
        result += s2[j - 1];
        j--;
    }

    // Reverse the result since we built it backwards
    reverse(result.begin(), result.end());
    return result;
}

int main() {

    string s1 = "AGGTAB";
    string s2 = "GXTXAYB";

    cout << shortestCommonSupersequence(s1, s2);

    return 0;
}
```


