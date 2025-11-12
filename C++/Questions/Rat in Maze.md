

## *Problem statement*
https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1&selectedLang=python3
## *Approach*
similar to graphs dfs
## *Code*
```c++
class Solution {
public:
    void solve(int x, int y, vector<vector<int>>& maze, int n, 
               vector<string>& ans, string path, vector<vector<int>>& visited) {
        // If destination is reached
        if (x == n - 1 && y == n - 1) {
            ans.push_back(path);
            return;
        }
        
        // Mark current cell as visited
        visited[x][y] = 1;

        // Directions: Down, Left, Right, Up (lexicographical order: D, L, R, U)
        int dx[] = {1, 0, 0, -1};
        int dy[] = {0, -1, 1, 0};
        char dir[] = {'D', 'L', 'R', 'U'};
        
        for (int i = 0; i < 4; i++) {
            int nx = x + dx[i];
            int ny = y + dy[i];
            
            // Check if next move is valid
            if (nx >= 0 && ny >= 0 && nx < n && ny < n &&
                !visited[nx][ny] && maze[nx][ny] == 1) {
                solve(nx, ny, maze, n, ans, path + dir[i], visited);
            }
        }
        
        // Backtrack
        visited[x][y] = 0;
    }
    
    vector<string> ratInMaze(vector<vector<int>>& maze) {
        vector<string> ans;
        int n = maze.size();
        
        // If starting or ending point is blocked
        if (maze[0][0] == 0 || maze[n-1][n-1] == 0)
            return ans;
        
        vector<vector<int>> visited(n, vector<int>(n, 0));
        solve(0, 0, maze, n, ans, "", visited);
        
        sort(ans.begin(), ans.end()); // Ensure lexicographical order
        return ans;
    }
};

```


