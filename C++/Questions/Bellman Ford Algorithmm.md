

## *Problem statement*
The **Bellman-Ford Algorithm** is used to find the **shortest path** from a **single source node** to all other nodes in a **weighted graph**, and **unlike Dijkstra’s**, it **works with negative edge weights**.
## *Approach*
![[Pasted image 20250614192958.png]]

## *Code*
This loop relaxes every edge `V-1` times. Why?
- In a graph without negative cycles, the **shortest path has at most (V-1) edges**.
- - After the V-1 relaxations, we do **one more pass**.
- If we can still relax any edge, that means there’s a **negative weight cycle**.
- So, return `{ -1 }` to indicate that.
```c++
#include<climits>
class Solution {
  public:
    vector<int> bellmanFord(int V, vector<vector<int>>& edges, int src) {
        vector<int> dist(V, INT_MAX);
        dist[src] = 0; // <--- Important missing line
        for(int i = 0; i < V - 1; i++) {
            for(vector<int>& edge : edges) {
                int node = edge[0];
                int nbr = edge[1];
                int wt = edge[2];
                if(dist[node] == INT_MAX) continue;
                int new_dist = dist[node] + wt;
                if(new_dist < dist[nbr]) {
                    dist[nbr] = new_dist;
                }
            }
        }
        // check for negative weight cycle
        for(vector<int>& edge : edges) {
            int node = edge[0];
            int nbr = edge[1];
            int wt = edge[2];
            if(dist[node] == INT_MAX) continue;
            int new_dist = dist[node] + wt;
            if(new_dist < dist[nbr])
                return { -1 };  // negative cycle found
        }
        // replace INT_MAX with 1e8 if needed
        for(int i = 0; i < V; i++) {
            if(dist[i] == INT_MAX)
                dist[i] = 1e8;
        }
        return dist;
    }
};

```

