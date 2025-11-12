

## *Problem statement*
https://leetcode.com/problems/number-of-islands/description/
## *Approach*
we will simply traverse the matrix aur jaha pr land encounter kiya vha pr dfs call krdenge toh uske saare extension ko dfs take care karlega
jo path travel krlia usse mark krdenge like 1 se 2 name change krdenge
![[Pasted image 20250611194117.png]]
![[Pasted image 20250611194219.png]]

## *Code*

```c++
class Solution {
public:
    int temp[4][2] = {
        {-1, 0}, {1, 0}, {0, -1}, {0, 1}
    };

    void dfs(vector<vector<char>>& grid, int i, int j) {
        if(i < 0 || j < 0 || i >= grid.size() || j >= grid[0].size() || grid[i][j] != '1') {
            return;
        }

        grid[i][j] = '2';  // Mark as visited

        for(int k = 0; k < 4; k++) {
            int ii = i + temp[k][0];
            int jj = j + temp[k][1];
            dfs(grid, ii, jj);
        }
    }

    int numIslands(vector<vector<char>>& grid) {
        int count = 0;
        int row = grid.size();
        int col = grid[0].size();

        for(int i = 0; i < row; i++) {
            for(int j = 0; j < col; j++) {
                if(grid[i][j] == '1') {
                    dfs(grid, i, j);
                    count++;
                }
            }
        }

        return count;
    }
};

```

