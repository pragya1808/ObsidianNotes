  a

## *Problem statement*

## *Approach*
![[Pasted image 20250525185928.png]]
The other method is to sort the given sequence and save it into another array and
then take out the [[Longest Common Subsequence]] (LCS) of the two arrays. This method has a complexity of O(n2). For LCS problem refer theory section of this chapter.
## *Code*
Recursive
```c++
#include<climits>
int helper(int *arr, int n, int i, int num) {
    if (i < 0 || i >= n) {
    return 0;
    }
    if (arr[i] > num) {
        return 1+helper(arr, n, i + 1, arr[i]);
    } else {
        return max(helper(arr, n, i + 1, arr[i]),helper(arr, n, i + 1, num));
    }
}

int longestIncreasingSubsequence(int* arr, int n) {
if (n == 0 || n == 1) {
return n;
}
return helper(arr, n, 0, INT_MIN); // Start with minimum possible number
}
```
Iterative
```c++
int longestIncreasingSubsequence(int *arr, int n) {
    if (n == 0 || n == 1) {
        return n;
    }

    int *dp = new int[n];
    
    for (int i = 0; i < n; i++) {
        dp[i] = 1; // Every element is a subsequence of length 1
    }

    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (arr[j] < arr[i]) { // strictly increasing
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
    }

    int best = 0;
    for (int i = 0; i < n; i++) {
        if (dp[i] > best) {
            best = dp[i];
        }
    }

    delete[] dp;
    return best;
}

```
