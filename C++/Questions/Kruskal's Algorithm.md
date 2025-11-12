

## *Problem statement*
https://www.geeksforgeeks.org/dsa/kruskals-minimum-spanning-tree-algorithm-greedy-algo-2/
## *Approach*
https://www.perplexity.ai/search/give-and-explain-prim-s-algo-c-dQO04OGeQu68pzN8fN8VwA?0=d
## *Code*
```cpp
class Solution {
    // Disjoint Set (Union-Find) data structure to manage connected components
    class DisjointSet {
        vector<int> parent, rank;
    public:
        DisjointSet(int n) {
            parent.resize(n);
            rank.resize(n, 0);
            for (int i = 0; i < n; i++) parent[i] = i;
        }
        
        int find(int u) {
            if (parent[u] != u)
                parent[u] = find(parent[u]);  // Path compression
            return parent[u];
        }
        
        bool unite(int u, int v) {
            int pu = find(u);
            int pv = find(v);
            if (pu == pv) return false;  // Already in the same set
            
            if (rank[pu] < rank[pv])
                parent[pu] = pv;
            else if (rank[pv] < rank[pu])
                parent[pv] = pu;
            else {
                parent[pv] = pu;
                rank[pu]++;
            }
            return true;
        }
    };
    
public:
    int kruskalsMST(int V, vector<vector<int>> &edges) {
        // Sort edges by weight (ascending)
        sort(edges.begin(), edges.end(), [](auto &a, auto &b) {
            return a[2] < b[2];
        });
        
        DisjointSet ds(V);
        int mst_weight = 0;
        
        for (auto &edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            if (ds.unite(u, v)) {  // If edge doesn't create cycle
                mst_weight += w;
            }
        }
        
        return mst_weight;
    }
};

```
To print the edges of the Minimum Spanning Tree (MST) in Kruskal's algorithm, you need to store the edges that are actually included in the MST as you build it. Here's how you can modify the Kruskal's code to also print the MST edges along with returning the total weight:
```cpp
class Solution {
    class DisjointSet {
        vector<int> parent, rank;
    public:
        DisjointSet(int n) {
            parent.resize(n);
            rank.resize(n, 0);
            for (int i = 0; i < n; i++) parent[i] = i;
        }
        
        int find(int u) {
            if (parent[u] != u)
                parent[u] = find(parent[u]);
            return parent[u];
        }
        
        bool unite(int u, int v) {
            int pu = find(u);
            int pv = find(v);
            if (pu == pv) return false;
            
            if (rank[pu] < rank[pv])
                parent[pu] = pv;
            else if (rank[pv] < rank[pu])
                parent[pv] = pu;
            else {
                parent[pv] = pu;
                rank[pu]++;
            }
            return true;
        }
    };
    
public:
    int kruskalsMST(int V, vector<vector<int>>& edges) {
        sort(edges.begin(), edges.end(), [](auto &a, auto &b) {
            return a[2] < b[2];
        });
        
        DisjointSet ds(V);
        int mst_weight = 0;
        vector<pair<int,int>> mstEdges;  // Store MST edges
        
        for (auto &edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            if (ds.unite(u, v)) {
                mst_weight += w;
                mstEdges.push_back({u, v});
            }
        }
        
        // Print MST edges
        cout << "Edges in MST:\n";
        for (auto &e : mstEdges) {
            cout << e.first << " - " << e.second << "\n";
        }
        
        return mst_weight;
    }
};

```
