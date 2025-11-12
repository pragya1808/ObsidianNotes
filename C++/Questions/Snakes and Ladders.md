

## *Problem statement*

## *Approach*

![[Pasted image 20250612195532.png]]
![[Pasted image 20250612200224.png]]
![[Pasted image 20250612210027.png]]
![[Pasted image 20250612210221.png]]
connection matrix used to store the info about ladder and snake
for cases like the one below we use visited logic to avoid infinite loop condition
![[Pasted image 20250612210850.png]]

## *Code*

```c++
#include <queue>
class Solution {
public:
    int snakesAndLadders(vector<vector<int>>& board) {
        int n = board.size();

        // Step 1: Flatten the board into a 1D connections array
        // connections[i] = destination of square i if there's a ladder/snake, else -1
        vector<int> connections(n * n + 1, -1);  // +1 to make it 1-indexed
        vector<int> visited(n * n + 1); // visited[i] = 1 if square i is visited

        bool flag = true;  // direction flag: true for left→right, false for right→left
        int node = 1;      // numbering the cells from 1 to n*n

        // Fill the connections array according to the board
        for (int i = n - 1; i >= 0; i--) {  // start from bottom row
            if (flag) {
                for (int j = 0; j < n; j++) {
                    // If there is a ladder or snake, store its destination
                    if (board[i][j] != -1) {
                        connections[node] = board[i][j];
                    }
                    node += 1;
                }
            } else {
                for (int j = n - 1; j >= 0; j--) {
                    if (board[i][j] != -1) {
                        connections[node] = board[i][j];
                    }
                    node += 1;
                }
            }
            flag = !flag;  // flip direction for next row
        }

        // Step 2: Build graph from connections
        vector<vector<int>> graph(n * n + 1);  // graph[i] stores all possible destinations from i
        for (int i = 1; i <= n * n - 1; i++) { // no outgoing edges from square n*n
            for (int j = 1; j <= 6; j++) {     // simulate all possible dice rolls
                int nbr = i + j;
                if (nbr <= n * n) {
                    // If there's a snake or ladder, jump to its destination
                    if (connections[nbr] != -1) {
                        graph[i].push_back(connections[nbr]);
                    } else {
                        graph[i].push_back(nbr);  // otherwise just go to nbr
                    }
                }
            }
        }

        // Step 3: BFS to find shortest path from square 1 to square n*n
        int level = 0;               // number of dice rolls
        queue<int> q;
        q.push(1);
        visited[1] = 1;

        while (!q.empty()) {
            int sze = q.size();     // number of nodes at current level
            while (sze--) {
                int f = q.front();  // current node
                q.pop();

                // If we reached the target square, return dice roll count
                if (f == n * n) {
                    return level;
                }

                // Visit all neighbors from current square
                for (int nbr : graph[f]) {
                    if (!visited[nbr]) {
                        visited[nbr] = 1;
                        q.push(nbr);
                    }
                }
            }
            level += 1;  // one more dice roll needed
        }

        return -1;  // not reachable
    }
};

```

```cpp
class Solution {
public:
 pair<int, int>snakeladder(int pos, int n) {
        int rowintop=(pos-1)/n;
        int col=(pos-1)%n;
        int rowinbottom=n-rowintop-1;
        if(rowintop%2!=0)
        {
            col=n-col-1;
        }
        return {rowinbottom,col};
    }
    int snakesAndLadders(vector<vector<int>>& board) {
        int n=board.size();
        queue<int>q;
        vector<bool>visited(n*n+1,false);
        q.push(1);
        visited[1]=true;
        int count=0;
        while(!q.empty())
        {
            int size=q.size();
            while(size-->0)
            {
                int curr=q.front();
                q.pop();
                if(curr==n*n)return count;
                for(int i=1;i<=6;i++)
                {
                    int nextpos=curr+i;
                    if(nextpos>n*n)break;
                    if(visited[nextpos])continue;
                    visited[nextpos]=true;

                
                auto[row,col]=snakeladder(nextpos,n);
                if(board[row][col]!=-1)
                {
                    q.push(board[row][col]);
                }
                else
                {
                    q.push(nextpos);
                }
            }
        }
        count++;
        }
        return -1;
    }
};
```