https://www.geeksforgeeks.org/dsa/what-is-bipartite-graph/

https://www.geeksforgeeks.org/dsa/bipartite-graph/

https://www.geeksforgeeks.org/dsa/check-if-a-given-graph-is-bipartite-using-dfs/
A ****bipartite graph**** can be colored with two colors such that no two adjacent vertices share the same color. This means we can divide the graph's vertices into two distinct sets where:
- All edges connect vertices from one set to vertices in the other set.
- No edges exist between vertices within the same set.

- **Vertices can be divided into two disjoint sets:*** A bipartite graph can be partitioned into two sets of vertices, with no edges between vertices within each set.

- **Every edge connects vertices in different sets:** Every edge in a bipartite graph connects a vertex from one set to a vertex from the other set.

- **No odd-length cycles:** A bipartite graph cannot contain any odd-length cycles, as this would require vertices from the same set to be connected by an edge.

- **Maximum degree is bounded by the size of the smaller set:** The maximum degree of a vertex in a bipartite graph is equal to the size of the smaller set.

- **Coloring with two colors:** A bipartite graph can be colored with two colors,, such that no adjacent vertices have the same color.
- 
```cpp
class Solution {
public:
    bool isBipartite(vector<vector<int>>& graph) {
        int n = graph.size();
        vector<int> color(n, -1);  // -1: uncolored, 0 and 1 are two colors

        for (int i = 0; i < n; ++i) {
            if (color[i] == -1) {
                queue<int> q;
                q.push(i);
                color[i] = 0;  // Start coloring with 0

                while (!q.empty()) {
                    int node = q.front();
                    q.pop();

                    for (int neighbor : graph[node]) {
                        if (color[neighbor] == -1) {
                            color[neighbor] = 1 - color[node];  // Assign opposite color
                            q.push(neighbor);
                        } else if (color[neighbor] == color[node]) {
                            return false;  // Found same color on both ends of an edge
                        }
                    }
                }
            }
        }

        return true;  // All components are bipartite
    }
};
```