 

## *Problem statement*
https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1
## *Approach*
if the next node we visit is already marked visited and is not the parent of the current c=node then a cycle exists
![[Pasted image 20250604133824.png]]
![[Pasted image 20250604133619.png]]
undirected-using dfs
![[Pasted image 20250604143951.png]]
![[Pasted image 20250604200201.png]]

## *Code*
###### using DFS
```c++
#include <iostream>
#include <vector>
using namespace std;

class Solution {
public:
    // DFS to detect a cycle
    bool dfs(int node, vector<vector<int>>& graph, vector<int>& visited, int parent) {
        visited[node] = 1;

        for (int i = 0; i < graph[node].size(); i++) {
            int nbr = graph[node][i];
            if (!visited[nbr]) {
                if (dfs(nbr, graph, visited, node)) {
                    return true;
                }
            } else if (nbr != parent) {
                return true;
            }
        }

        return false; 
    }

    bool isCycle(int V, vector<vector<int>>& edges) {
        // Build adjacency list
        vector<vector<int>> graph(V);
        for (int i = 0; i < edges.size(); i++) {
            int a = edges[i][0];
            int b = edges[i][1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }

        // Visited array
        vector<int> visited(V, 0);

        // Check for cycles in each component
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                if (dfs(i, graph, visited, -1)) {
                    return true;
                }
            }
        }

        return false;
    }
};

```


