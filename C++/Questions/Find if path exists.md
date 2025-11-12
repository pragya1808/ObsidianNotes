

## *Problem statement*
https://leetcode.com/problems/find-if-path-exists-in-graph/description/

## Approach
if after BFS/DFS the target node is marked visited then the path exists
## *Code*
###### using BFS
```c++
#include <vector>
#include <queue>
using namespace std;

class Solution {
public:
    void bfs(vector<int>& visited, vector<vector<int>>& graph, int source) {
        queue<int> q;
        q.push(source);
        visited[source] = 1;

        while (!q.empty()) {
            int f = q.front();
            q.pop();
            for (int nbr : graph[f]) {
                if (!visited[nbr]) {
                    q.push(nbr);
                    visited[nbr] = 1;
                }
            }
        }
    }
    bool validPath(int n, vector<vector<int>>& edges, int source, int destination) {
        if (source == destination) return true;
        vector<int> visited(n, 0);
        vector<vector<int>> graph(n);
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0],b=edges[i][1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }
        bfs(visited, graph, source);
        return visited[destination];
    }
};

```

###### using DFS
```c++
void bfs(vector<int>& visited, vector<vector<int>>& graph, int source) {
        queue<int> q;
        q.push(source);
        visited[source] = 1;
        for (int nbr : graph[f]) {
            if (!visited[nbr]) {
                dfs(visited,graph,source);
            }
        }
    }
    bool validPath(int n, vector<vector<int>>& edges, int source, int destination) {
        if (source == destination) return true;
        vector<int> visited(n, 0);
        vector<vector<int>> graph(n);
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0],b=edges[i][1];
            graph[a].push_back(b);
            graph[b].push_back(a);
            
        }
        bfs(visited, graph, source);
        return visited[destination];
    }
```