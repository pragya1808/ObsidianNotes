

## *Problem statement*
https://leetcode.com/problems/rotting-oranges/
## *Approach*
we will use BFS obviously
if we use BFS then the no. of iterations gives the closest time to travel from source to target node
![[Pasted image 20250611215320.png]]
![[Pasted image 20250611215332.png]]
levelwise BFS traversal 
ABOVE IS FOR WHEN ONLY ONE ROTTEN ORANGE
for multiple rotten we traverse the matrix and put all the rotten in queue time increases levelwise so ans=no. of levels![[Pasted image 20250611220052.png]]
MULTI SOURCE BFS WE NEED
![[Pasted image 20250611215842.png]]
![[Pasted image 20250611220054.png]]
![[Pasted image 20250611220213.png]]
![[Pasted image 20250611221722.png]]
above code is little different
IF THERE ARE ONLY ROTTEN OR NO ORANGES PRESENT THEN RETURN 0 IMMEDIATELY
## *Code*
```c++
#include <queue>
class Solution {
public:
    int temp[4][2] = {    
        {-1, 0}, {1, 0}, {0, 1}, {0, -1}
    };
    
    int orangesRotting(vector<vector<int>>& grid) {
        // Step 1: Early exit if there are no fresh oranges
        bool allRottenOrEmpty = true;
        for (auto& row : grid) {
            for (int cell : row) {
                if (cell == 1) {//if even one fresh orane found then break out of this loop
                    allRottenOrEmpty = false;
                    break;
                }
            }
            if (!allRottenOrEmpty) break;
        }
         //if all oranges are rottern then return zero
        if (allRottenOrEmpty) return 0;

        // Step 2: Push all initially rotten oranges into the queue
        queue<pair<int, int>> pq;
        for (int i = 0; i < grid.size(); i++) {
            for (int j = 0; j < grid[0].size(); j++) {
                if (grid[i][j] == 2) {
                    pq.push({i, j});
                }
            }
        }

        // Step 3: BFS traversal to rot adjacent fresh oranges
        int ans = -1;  // Counts levels (i.e., minutes)
        while (!pq.empty()) {
            int sze = pq.size();
            for (int i = 0; i < sze; i++) {
                pair<int, int> p = pq.front();
                pq.pop();
                for (int k = 0; k < 4; k++) {
                    int ii = p.first + temp[k][0];
                    int jj = p.second + temp[k][1];
                    if (ii >= 0 && jj >= 0 && ii < grid.size() && jj < grid[0].size() && grid[ii][jj] == 1) {
                        grid[ii][jj] = 2;
                        pq.push({ii, jj});
                    }
                }
            }
            ans++;
        }

        // Step 4: Final check — if any fresh orange remains, return -1
        for (auto& v : grid) {
            for (int x : v) {
                if (x == 1) return -1;
            }
        }
        return ans;
    }
};

```
