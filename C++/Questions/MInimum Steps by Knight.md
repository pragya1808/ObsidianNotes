https://www.geeksforgeeks.org/problems/steps-by-knight5927/1
## *Problem statement*

## *Approach*

all the possible places the knight can go
![[Pasted image 20250603161016.png]]
BFS gives us the minimum distance from source to any node in unweighted graph
that is how it works
![[Pasted image 20250603161752.png]]
![[Pasted image 20250603161820.png]]
![[Pasted image 20250603161909.png]]
how to change the coordinates
![[Pasted image 20250603174144.png]]
levelwise iteration:
![[Pasted image 20250603190641.png]]

## *Code*

```c++
class Solution {
public:
    vector<vector<int>> coordinates = {
        {1, 2}, {1, -2}, {-1, 2}, {-1, -2},
        {2, 1}, {2, -1}, {-2, 1}, {-2, -1}
    };

    int helper(int src_x, int src_y, int target_x, int target_y, int n) {
        vector<vector<int>> visited(n, vector<int>(n, 0));
        queue<pair<int, int>> q;
        q.push({src_x, src_y});
        int steps = 0;
        visited[src_x][src_y] = 1;

        while (!q.empty()) {
            int qsize = q.size();
            while (qsize--) {
                pair<int, int> p = q.front();
                q.pop();
                int x = p.first;
                int y = p.second;

                if (x == target_x && y == target_y)
                    return steps;

                for (int k = 0; k < coordinates.size(); k++) {
                    int new_x = x + coordinates[k][0];
                    int new_y = y + coordinates[k][1];

                    if (new_x >= 0 && new_y >= 0 && new_x < n && new_y < n && visited[new_x][new_y] == 0) {
                        visited[new_x][new_y] = 1;
                        q.push({new_x, new_y});
                    }
                }
            }
            steps++;
        }
        return -1;
    }

    int minStepToReachTarget(vector<int>& knightPos, vector<int>& targetPos, int n) {
            int minStepToReachTarget(vector<int>& knightPos, vector<int>&    targetPos, int n) {
        int src_x = n - knightPos[0];    // flip row
        int src_y = knightPos[1] - 1;    // convert col to 0-based
        int target_x = n - targetPos[0];
        int target_y = targetPos[1] - 1;
        return helper(src_x, src_y, target_x, target_y, n);
    }
};

```
