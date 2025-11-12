

## *Problem statement*
https://www.geeksforgeeks.org/problems/max-sum-submatrix2725/1
## *Approach*
https://chatgpt.com/share/68a6c334-42b8-8011-86d6-417e63b8c84c
- Initialize a variable, say **maxSum** as [INT_MIN](https://www.geeksforgeeks.org/cpp/int_max-int_min-cc-applications/), to store the maximum subarray sum.
- Create a matrix **prefMatrix[N][M]** that stores the [prefix array sum](https://www.geeksforgeeks.org/dsa/prefix-sum-array-implementation-applications-competitive-programming/) of every row of the given matrix.
- [Traverse the matrix row-wise](https://www.geeksforgeeks.org/dsa/row-wise-vs-column-wise-traversal-matrix/) using **i** as the row index and **j** as the column index and perform the following steps:
    - If the value of **i** is **0**, then set **prefMatrix[i][j] = A[i][j]**.
    - Otherwise, set **prefMatrix[i][j] = prefMatrix[i][j - 1] + A[i][j]**.
- Now for all possible combinations of starting and ending index of the columns of submatrix over the range **[0, M]** perform the following steps:
    - Initialize an auxiliary array **A[]** to stores the maximum sum for each row of the current submatrix.
- Find the sum from starting to ending column using **prefMatrix** as follows:
        - If the value of **start** is positive, then store the required sum **S** as **prefMatrix[i][end] - prefMatrix[i][start - 1]**.
        - Otherwise, update **S** as **prefMatrix[i][end]**.
    - Insert **S** in an array **arr[]**.
    - After iterating all rows in the submatrix, perform [Kadane's algorithm](https://www.geeksforgeeks.org/dsa/largest-sum-contiguous-subarray/) on the array **A[]** and update the maximum sum **maxSum** as the maximum of **maxSum** and value obtained by performing the Kadane's Algorithm in this step.
- After completing the above steps, print the value of **maxSum** as the result.
![[Pasted image 20250821113659.png]]

## *Code*
```c++
class Solution {
public:
    vector<int> maxSubMatrixSumQueries(vector<int> mat[], int n, int m,
                                       vector<pair<int,int>> &queries, int q) 
    {
        // convert to 2D vector for easier handling
        vector<vector<int>> grid(n, vector<int>(m));
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                grid[i][j] = mat[i][j];
            }
        }

        // then use `grid` in the prefix sum logic
        vector<vector<int>> prefix(n + 1, vector<int>(m + 1, 0));
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                prefix[i][j] = grid[i - 1][j - 1] +
                               prefix[i - 1][j] +
                               prefix[i][j - 1] -
                               prefix[i - 1][j - 1];
            }
        }

        vector<int> ans;
        for (int k = 0; k < q; k++) {
            int a = queries[k].first;
            int b = queries[k].second;
            int maxSum = INT_MIN;

            for (int i = a; i <= n; i++) {
                for (int j = b; j <= m; j++) {
                    int sum = prefix[i][j] - prefix[i - a][j] - prefix[i][j - b] + prefix[i - a][j - b];
                    maxSum = max(maxSum, sum);
                }
            }
            ans.push_back(maxSum);
        }
        return ans;
    }
};

```


