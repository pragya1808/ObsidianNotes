

## *Problem statement*
https://www.geeksforgeeks.org/problems/bridge-edge-in-graph/1
## *Approach*
https://www.geeksforgeeks.org/dsa/bridge-in-a-graph/
To implement this algorithm, we need the following data structures -
- visited[ ] = to keep track of the visited vertices to implement DFS
- disc[ ] = to keep track when for the first time that particular vertex is reached

- low[ ] = to keep track of the lowest possible time by which we can reach that vertex '__other than parent'__ so that if edge from parent is removed can the particular node can be reached other than parent.

We will traverse the graph using DFS traversal but with slight modifications i.e. while traversing we will keep track of the parent node by which the particular node is reached because we will update the low[node] = min(low[all it's adjacent node except parent]) hence we need to keep track of the parent.for(int &v:ad)
1. v is parent of u then,  
    - skip that iteration.
2. v is visited then,
    - update the low of u i.e. low[u] = min( low[u] , disc[v]) this arises when a node can be visited by more than one node, but low is to keep track of the lowest possible time so we will update it.
3. v is not visited then,
    - call the DFS to traverse ahead
    - now update the low[u] = min( low[u], low[v] ) as we know v can't be parent cause we have handled that case first.
    - now check ****if ( low[v] > disc[u] )**** i.e. the lowest possible to time to reach 'v' is greater than 'u' this means we can't reach 'v' without 'u' so the edge   u -> v is a bridge.
## *Code*
```c++
#include <iostream>
#include <vector>
using namespace std;

class Solution {
public:
    void dfs(int u, int parent, vector<int> adj[], vector<int>& disc, vector<int>& low,
             vector<bool>& visited, int& time, int c, int d, bool& isBridge) {
        visited[u] = true;
        disc[u] = low[u] = time++;
        for (int v : adj[u]) {
            if (v == parent) continue; // ignore the edge to parent
            if (!visited[v]) {
                dfs(v, u, adj, disc, low, visited, time, c, d, isBridge);
                low[u] = min(low[u], low[v]);
                // Check if edge (u, v) is a bridge
                if (low[v] > disc[u] && ((u == c && v == d) || (u == d && v == c))) {
                    isBridge = true;
                }
            } else {
                // back edge
                low[u] = min(low[u], disc[v]);
            }
        }
    }
    bool isBridge(int V, vector<vector<int>>& edges, int c, int d) {
        vector<int> adj[V];
        for (auto& edge : edges) {
            int u = edge[0], v = edge[1];
            adj[u].push_back(v);
            adj[v].push_back(u);
        }
        vector<int> disc(V, -1), low(V, -1);
        vector<bool> visited(V, false);
        int time = 0;
        bool isBridge = false;
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                dfs(i, -1, adj, disc, low, visited, time, c, d, isBridge);
            }
        }
        return isBridge;
    }
};
```


