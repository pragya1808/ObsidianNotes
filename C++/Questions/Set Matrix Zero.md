

## *Problem statement*
https://leetcode.com/problems/set-matrix-zeroes/description/
## Idea (in-place, O(1) extra space)

1. First pass: scan the matrix.
    - If `matrix[i][j] == 0`, mark row `i` and column `j` to be zeroed by setting `matrix[i][0] = 0` and `matrix[0][j] = 0`.
    - But we must remember whether the **first row** or **first column** themselves originally had any zeros. Use two boolean flags: `firstRowZero`, `firstColZero`.
2. Second pass: using the markers in `matrix[0][j]` and `matrix[i][0]`, set the appropriate cells to zero (skip first row & column for now).
3. Finally, zero out the first row and/or first column if their flags are true.

 Why this works
We reuse first row/column cells as markers (flags) so we avoid extra arrays. The two boolean flags preserve original state of first row/col before they get used as markers.

# Complexity

- Time: O(m * n) — scan a few times but linear in number of cells.
- Space: O(1) extra (only two booleans
## *Code*
```cpp
class Solution {
public:
    void setZeroes(vector<vector<int>>& matrix) {
        if (matrix.empty()) return;
    int m = matrix.size();
    int n = matrix[0].size();

    bool firstRowZero = false, firstColZero = false;

    // Check first row
    for (int j = 0; j < n; ++j)
        if (matrix[0][j] == 0) { firstRowZero = true; break; }

    // Check first column
    for (int i = 0; i < m; ++i)
        if (matrix[i][0] == 0) { firstColZero = true; break; }

    // Use first row & column as markers
    for (int i = 1; i < m; ++i) {
        for (int j = 1; j < n; ++j) {
            if (matrix[i][j] == 0) {
                matrix[i][0] = 0;
                matrix[0][j] = 0;
            }
        }
    }

    // Zero cells based on markers (skip first row/col)
    for (int i = 1; i < m; ++i) {
        for (int j = 1; j < n; ++j) {
            if (matrix[i][0] == 0 || matrix[0][j] == 0) {
                matrix[i][j] = 0;
            }
        }
    }

    // Zero first row if needed
    if (firstRowZero) {
        for (int j = 0; j < n; ++j) matrix[0][j] = 0;
    }

    // Zero first column if needed
    if (firstColZero) {
        for (int i = 0; i < m; ++i) matrix[i][0] = 0;
    }
    }
};
```


