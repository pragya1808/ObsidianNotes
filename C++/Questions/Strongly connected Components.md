

## *Problem statement*

### ⚙️ **Algorithm (Kosaraju's Algorithm):**
https://chatgpt.com/share/687e05de-f678-8004-af75-07400ead0e4e
1. **Perform DFS on the original graph `G`.**
2. **Number the vertices by the **post-order** (finish time) of the DFS.**
    - This gives the reverse topological order.
3. **Construct the transpose graph `Gᵣ`**
    - Reverse all the edges of `G`.
4. **Perform DFS on `Gᵣ`**, but this time.
    - Start with the node with the **highest post-order number**.
    - Repeat DFS from unvisited nodes in decreasing post-order.
5. **Each DFS tree in `Gᵣ` gives one strongly connected component.**

## *Code*
solution is below this code this is generic code
```c++
#include <iostream>
#include <vector>
#include <stack>
using namespace std;
    void DFS(int v, vector<bool>& visited, stack<int>& finishOrder) {
        visited[v] = true;
        for (int u : adj[v]) {
            if (!visited[u])
                DFS(u, visited, finishOrder);
        }
        finishOrder.push(v); // record finish time
    }

    void DFSReverse(int v, vector<bool>& visited, vector<int>& component) {
        visited[v] = true;
        component.push_back(v);
        for (int u : rev[v]) {
            if (!visited[u])
                DFSReverse(u, visited, component);
        }
    }

    void findSCCs() {
        vector<bool> visited(V, false);
        stack<int> finishOrder;
        // Step 1: DFS on original graph, to get finish times
        for (int i = 0; i < V; ++i) {
            if (!visited[i])
                DFS(i, visited, finishOrder);
        }
        // Step 2: DFS on reversed graph in reverse finish order
        fill(visited.begin(), visited.end(), false); // reset visited
        cout << "Strongly Connected Components:\n";
        while (!finishOrder.empty()) {
            int v = finishOrder.top();
            finishOrder.pop();
            if (!visited[v]) {
                vector<int> component;
                DFSReverse(v, visited, component);
                for (int node : component)
                    cout << node << " ";
                cout << "\n";
            }
        }
    }
```
Solution-
```c++
#include <stack>
class Solution {
public:
    void dfs1(int node, vector<vector<int>>& adj, stack<int>& st, vector<int>& visited) {
        visited[node] = 1;
        for (int x : adj[node]) {
            if (!visited[x]) {
                dfs1(x, adj, st, visited);
            }
        }
        st.push(node);  // post-order push
    }

    void dfs2(int node, vector<int>rev[], vector<int>& visited) {
        visited[node] = 1;
        for (int x : rev[node]) {
            if (!visited[x]) {
                dfs2(x, rev, visited);
            }
        }
    }
    int kosaraju(vector<vector<int>>& adj) {
        int V=adj.size();
        stack<int> st;
        vector<int> visited(V, 0);

        // Step 1: Perform DFS and store in stack
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                dfs1(i, adj, st, visited);
            }
        }
        // Step 2: Reverse the graph
        vector<int> rev[V];
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                rev[v].push_back(u);
            }
        }
        // Step 3: Do DFS on reversed graph
        fill(visited.begin(), visited.end(), 0);
        int count = 0;

        while (!st.empty()) {
            int node = st.top();
            st.pop();
            if (!visited[node]) {
                dfs2(node, rev, visited);
                count++;
            }
        }
        return count;
    }
};
```