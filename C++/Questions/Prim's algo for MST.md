

## *Problem statement*

## *Approach*
***Step 1:** Determine an arbitrary vertex as the starting vertex of the MST. We pick 0 in the below diagram.  
***Step 2:** Follow steps 3 to 5 till there are vertices that are not included in the MST (known as fringe vertex).  
**Step 3:*** Find edges connecting any tree vertex with the fringe vertices.  
***Step 4:** Find the minimum among these edges.  
***Step 5:** Add the chosen edge to the MST. Since we consider only the edges that connect fringe vertices with the rest, we never get a cycle.  
**Step 6:** Return the MST and exit
## *Code*
adjacency list
```c++
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int spanningTree(int V, vector<vector<int>>& edges) {
        // Create adjacency list: each vertex has pairs (adjacent_vertex, weight)
        vector<vector<pair<int,int>>> adj(V);
        for (auto &edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            adj[u].push_back({v, w});
            adj[v].push_back({u, w});
        }
        
        vector<int> key(V, INT_MAX);   // Min edge weight to each vertex
        vector<bool> inMST(V, false);  // MST inclusion
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
        
        key[0] = 0;    // Start from vertex 0
        pq.push({0, 0});  // (key, vertex)
        
        int mst_weight = 0;
        
        while (!pq.empty()) {
            int u = pq.top().second;
            int wt = pq.top().first;
            pq.pop();
            
            if (inMST[u]) continue;  // If already included, skip
            inMST[u] = true;
            mst_weight += wt;
            
            // Explore adjacent vertices
            for (auto &nbr : adj[u]) {
                int v = nbr.first;
                int w = nbr.second;
                if (!inMST[v] && w < key[v]) {
                    key[v] = w;
                    pq.push({w, v});
                }
            }
        }
        
        return mst_weight;
    }
};
```
adjacency matrix
```c++
#include <bits/stdc++.h>
using namespace std;

void primMST(vector<vector<int>> graph) {
    int v = graph.size();
    vector<int> parent(v);  // To store MST
    vector<int> key(v, INT_MAX);  // Key values to pick min weight edge
    vector<bool> vis(v, false);  // To keep track of vertices included in MST
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;

    // Start from vertex 0
    key[0] = 0;
    parent[0] = -1;
    pq.push({0, 0});

    while (!pq.empty()) {
        int node = pq.top().second;
        pq.pop();
        vis[node] = true;

        for (int i = 0; i < v; i++) {
            // Check adjacency, non-visited, and if edge weight is less
            if (!vis[i] && graph[node][i] != 0 && graph[node][i] < key[i]) {
                key[i] = graph[node][i];
                parent[i] = node;
                pq.push({key[i], i});
            }
        }
    }

    // Print MST edges and weights
    cout << "Edge \tWeight\n";
    for (int i = 1; i < v; i++) {
        cout << parent[i] << " - " << i << "\t" << graph[i][parent[i]] << "\n";
    }
}

int main() {
    vector<vector<int>> graph = { 
        {0, 2, 0, 6, 0},
        {2, 0, 3, 8, 5},
        {0, 3, 0, 0, 7},
        {6, 8, 0, 0, 9},
        {0, 5, 7, 9, 0}
    };
    primMST(graph);
    return 0;
}

```

