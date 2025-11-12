

## *Problem statement*
https://leetcode.com/problems/cheapest-flights-within-k-stops/description/
## *Approach*
Levelwise BFS traversal + DIjkstra
![[Pasted image 20250614171909.png]]
![[Screencast from 2025-06-14 17-22-31.webm]]
![[Pasted image 20250614184422.png]]
![[Pasted image 20250614184653.png]]
![[Pasted image 20250614184722.png]]

## *Code*
```c++
#include <queue>
#include <climits>
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
        // Step 1: Build the graph as an adjacency list.
        // Each node has a list of pairs (neighbor, weight).
        vector<vector<pair<int, int>>> graph(n);
        for (int i = 0; i < flights.size(); i++) {
            int from = flights[i][0];
            int to = flights[i][1];
            int wt = flights[i][2];
            graph[from].push_back({to, wt});
        }

        // Step 2: Queue for BFS. Each entry = {stops_taken, current_node, current_cost}
        queue<vector<int>> pq;
        
        // Step 3: Distance vector to track the minimum cost to each node
        // Initialized with INT_MAX (infinity)
        vector<int> dist(n, INT_MAX);
        dist[src] = 0; // Distance to source is 0

        // Start BFS from source node with 0 stops and 0 cost
        pq.push({0, src, 0});

        // Step 4: BFS traversal with at most k stops
        while (!pq.empty()) {
            vector<int> f = pq.front();
            pq.pop();

            int stops_taken = f[0];   // Number of stops taken so far
            int node = f[1];          // Current node
            int saved_dist = f[2];    // Cost to reach this node

            // If we exceed allowed stops, skip further traversal from here
            if (stops_taken > k) {
                continue;
            }

            // Traverse all neighbors of current node
            for (auto& x : graph[node]) {
                int nbr = x.first;    // Neighbor node
                int w = x.second;     // Cost to go from current node to neighbor
                int new_dist = saved_dist + w;

                // If we find a cheaper way to reach 'nbr', update and continue BFS
                if (new_dist < dist[nbr]) {
                    dist[nbr] = new_dist;
                    pq.push({stops_taken + 1, nbr, new_dist});
                }
            }
        }

        // Step 5: Return the cheapest price to reach 'dst' or -1 if unreachable
        return dist[dst] == INT_MAX ? -1 : dist[dst];
    }
};

```


