

## *Problem statement*

## *Approach*
https://www.geeksforgeeks.org/dsa/hamiltonian-cycle/

https://chatgpt.com/share/687d447a-6540-8011-b67c-14ee1b0c15e7
### 🧠 Strategy:
We will perform **Backtracking** starting from each node:
1. Build an adjacency list from the edge list.
2. For each vertex, try to find a Hamiltonian path using DFS.
3. Keep a visited array to mark visited nodes.
4. If at any point the visited count becomes `n`, we found a Hamiltonian Path.
5. ![[Pasted image 20250721222819.png]]
6. 
## *Code*
```c++
class Solution {
public:
    bool dfs(int node, vector<vector<int>> &adj, vector<bool> &visited, int count, int n) {
        if (count == n) return true;

        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                if (dfs(neighbor, adj, visited, count + 1, n)) return true;
                visited[neighbor] = false;  // backtrack
            }
        }
        return false;
    }
    bool check(int n, int m, vector<vector<int>> edges) {
        // Step 1: Build adjacency list
        vector<vector<int>> adj(n + 1);  // nodes are 1-indexed
        for (auto &e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        // Step 2: Try to start DFS from every node
        for (int i = 1; i <= n; i++) {
            vector<bool> visited(n + 1, false);
            visited[i] = true;
            if (dfs(i, adj, visited, 1, n)) return true;
        }
        return false;
    }
};
```

