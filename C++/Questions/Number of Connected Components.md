

## *Problem statement*
https://www.geeksforgeeks.org/problems/connected-components-in-an-undirected-graph/1
## *Approach*
https://chatgpt.com/share/687e3560-da40-8004-8d84-e6b4cc7595b2
## *Code*
using dfs
```c++
class Solution {
public:
    void dfs(int node, vector<vector<int>>& graph, vector<int>& comp, vector<int>& visited) {
        comp.push_back(node);
        visited[node] = 1;
        for (int x : graph[node]) {
            if (!visited[x]) {
                dfs(x, graph, comp, visited);
            }
        }
    }
    vector<vector<int>> getComponents(int V, vector<vector<int>>& edges) {
        vector<vector<int>> result;
        vector<int> visited(V, 0);
        vector<vector<int>> graph(V);
        for (const auto& edge : edges) {
            int a = edge[0], b = edge[1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                vector<int> comp;
                dfs(i, graph, comp, visited);
                sort(comp.begin(), comp.end());       // optional
                result.push_back(comp);
            }
        }
        // sort(result.begin(), result.end());       // optional
        return result;
    }
};
```
using bfs
```c++
#include <vector>
#include <queue>
#include <algorithm>
using namespace std;

class Solution {
public:
    void bfs(int start, vector<vector<int>>& graph, vector<int>& comp, vector<int>& visited) {
        queue<int> q;
        q.push(start);
        visited[start] = 1;

        while (!q.empty()) {
            int node = q.front();
            q.pop();
            comp.push_back(node);
            for (int neighbor : graph[node]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = 1;
                    q.push(neighbor);
                }
            }
        }
    }
    vector<vector<int>> getComponents(int V, vector<vector<int>>& edges) {
        vector<vector<int>> result;
        vector<vector<int>> graph(V);
        vector<int> visited(V, 0);

        // Build adjacency list
        for (const auto& edge : edges) {
            int a = edge[0], b = edge[1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }
        // BFS for each unvisited node
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                vector<int> comp;
                bfs(i, graph, comp, visited);
                sort(comp.begin(), comp.end());      // optional sorting
                result.push_back(comp);
            }
        }
        // sort(result.begin(), result.end());       // optional: sort components list
        return result;
    }
};
```

