

## *Problem statement*
https://leetcode.com/problems/count-unguarded-cells-in-the-grid/description/?envType=daily-question&envId=2025-11-04
## *Approach*
## *Code*
```cpp
class Solution {
public:
    int countUnguarded(int m, int n, vector<vector<int>>& guards, vector<vector<int>>& walls) {
    vector<vector<int>> grid(m, vector<int>(n, 0));
    
    // mark walls and guards
    for (auto &w : walls) grid[w[0]][w[1]] = 1;  // wall = 1
    for (auto &g : guards) grid[g[0]][g[1]] = 2; // guard = 2
    
    // directions: up, down, left, right
    vector<pair<int,int>> directions = {{-1,0},{1,0},{0,-1},{0,1}};
    
    // simulate guard vision
    for (auto &g : guards) {
        int r = g[0], c = g[1];
        for (auto [dr, dc] : directions) {
            int nr = r + dr, nc = c + dc;
            while (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] != 1 && grid[nr][nc] != 2) {
                if (grid[nr][nc] == 0)
                    grid[nr][nc] = 3; // guarded cell
                nr += dr;
                nc += dc;
            }
        }
    }

    // count unguarded empty cells
    int count = 0;
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 0) count++;
        }
    }
    return count;
}
};
```


