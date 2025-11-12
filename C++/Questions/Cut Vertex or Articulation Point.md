

## *Problem statement*
https://www.geeksforgeeks.org/problems/articulation-point-1/1
## *Approach*
![[Pasted image 20250720190143.png]]
(naive approach) https://chatgpt.com/share/687befd1-c66c-8011-9588-28667eb7abd1
(optimal approach) https://www.geeksforgeeks.org/dsa/articulation-points-or-cut-vertices-in-a-graph/
![[Pasted image 20250720013447.png]]

another case:

![[Pasted image 20250720013801.png]]

![[Pasted image 20250720014516.png]]

## *Code*
- Naive Approach- TLE
```c++ 
class Solution {
  public:
    void dfs(int node, vector<int> adj[], vector<bool> &visited) {
        visited[node] = true;
        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                dfs(neighbor, adj, visited);
            }
        }
    }
    vector<int> articulationPoints(int V, vector<int> adj[]) {
        vector<int> res;
        for (int i = 0; i < V; ++i) {
            vector<bool> visited(V, false);
            visited[i] = true;
            int comp = 0;
            for (int neighbor : adj[i]) {
                if (comp > 1) break;
                if (!visited[neighbor]) {
                    dfs(neighbor, adj, visited);
                    comp++;
                }
            }
            if (comp > 1)
                res.push_back(i);
        }
        if (res.empty())
            return {-1};
        return res;
    }
};
```
### Optimal Approach:
THIS GIVES TLE SCROLL BELOW
```c++
  
class Solution {
  public:
    void dfs(int u, int parent, vector<vector<int>>adj, vector<int>& disc, vector<int>& low,
             vector<bool>& vis, vector<bool>& isAP, int& time) {

        vis[u] = true;
        disc[u] = low[u] = time++;
        int children = 0;

        for (int v : adj[u]) {
            if (!vis[v]) {
                children++;
                dfs(v, u, adj, disc, low, vis, isAP, time);

                // After returning from child v, update low[u]
                low[u] = min(low[u], low[v]);

                // Case 1: u is root and has more than one child
                if (parent == -1 && children > 1)
                    isAP[u] = true;

                // Case 2: u is not root and low[v] >= disc[u]
                if (parent != -1 && low[v] >= disc[u])
                    isAP[u] = true;
            }
            // If v is visited and not parent, it's a back edge
            else if (v != parent) {
                low[u] = min(low[u], disc[v]);
            }
        }
    }

    vector<int> articulationPoints(int V, vector<vector<int>>& edges) {
        vector<vector<int>> adj(V);
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0];
            int b=edges[i][1];
            adj[a].push_back(b);
            adj[b].push_back(a);
        }
        vector<int> disc(V, -1), low(V, -1);
        vector<bool> vis(V, false), isAP(V, false);
        int time = 0;

        for (int i = 0; i < V; i++) {
            if (!vis[i]) {
                dfs(i, -1, adj, disc, low, vis, isAP, time);
            }
        }

        vector<int> result;
        for (int i = 0; i < V; i++) {
            if (isAP[i]) result.push_back(i);
        }

        if (result.empty()) return {-1};
        return result;
    }
};

```
![[Pasted image 20250720015700.png]]
![[Pasted image 20250720015726.png]]
![[Pasted image 20250720015752.png]]
![[Pasted image 20250720015806.png]]
```C++
class Solution {
  public:
    void dfs(int u, int parent, vector<int> adj[], vector<int>& disc, vector<int>& low,
             vector<bool>& vis, vector<int>& ap, int& time) {

        vis[u] = true;
        disc[u] = low[u] = time++;
        int children = 0;

        for (int v : adj[u]) {
            if (!vis[v]) {
                children++;
                dfs(v, u, adj, disc, low, vis, ap, time);

                low[u] = min(low[u], low[v]);

                if (parent != -1 && low[v] >= disc[u])
                    ap[u] = 1;
            }
            else if (v != parent) {
                low[u] = min(low[u], disc[v]); // back edge
            }
        }

        if (parent == -1 && children > 1)
            ap[u] = 1;
    }

    vector<int> articulationPoints(int V, vector<vector<int>>& edges) {
        vector<int> disc(V, -1), low(V, -1), ap(V, 0);
        vector<bool> vis(V, false);
        vector<int> adj[V];

        for (auto& edge : edges) {
            int u = edge[0], v = edge[1];
            adj[u].push_back(v);
            adj[v].push_back(u);
        }

        int time = 0;
        for (int i = 0; i < V; i++) {
            if (!vis[i])
                dfs(i, -1, adj, disc, low, vis, ap, time);
        }

        vector<int> res;
        for (int i = 0; i < V; i++) {
            if (ap[i]) res.push_back(i);
        }

        return res.empty() ? vector<int>{-1} : res;
    }
};

```