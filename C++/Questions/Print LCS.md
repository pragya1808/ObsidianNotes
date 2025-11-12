

## *Problem statement*

## *Approach*
paste from lover book
## *Code*
```c++
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// Function to print LCS
string findLCS(const string& X, const string& Y) {
    int m = X.size();
    int n = Y.size();

    // Create DP table
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));

    // Fill dp table
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (X[i - 1] == Y[j - 1])
                dp[i][j] = 1 + dp[i - 1][j - 1];
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }

    // Backtrack to find the LCS string
    int i = m, j = n;
    string lcs;

    while (i > 0 && j > 0) {
        if (X[i - 1] == Y[j - 1]) {
            lcs = X[i - 1] + lcs;
            i--;
            j--;
        } else if (dp[i - 1][j] > dp[i][j - 1]) {
            i--;
        } else {
            j--;
        }
    }

    return lcs;
}

int main() {
    string str1 = "ABCBDAB";
    string str2 = "BDCAB";

    string lcs = findLCS(str1, str2);
    cout << "LCS: " << lcs << endl;

    return 0;
}

}
```


