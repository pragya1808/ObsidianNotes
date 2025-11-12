

## *Problem statement*
Given a DAG and two vertices v and w, find the
shortest ancestral path between v and w. An ancestral path between v and w is a common
ancestor x along with a shortest path from v to x and a shortest path from w to x. The
shortest ancestral path is the ancestral path whose total length is minimized.
## *Approach*
https://chatgpt.com/share/687e4371-4448-8004-b45a-09782723c535
Hint: Run BFS two times. First run from v and second time from w. Find a DAG where the
shortest ancestral path goes to a common ancestor x that is not an LCA.
![[Pasted image 20250721191100.png]]
## *Code*
```c++
#include <iostream>
#include <vector>
#include <queue>
#include <unordered_map>
#include <unordered_set>
#include <climits>
using namespace std;

// Function to reverse the graph
vector<vector<int>> reverseGraph(const vector<vector<int>>& graph) {
    int n = graph.size();
    vector<vector<int>> reversed(n);
    for (int u = 0; u < n; ++u) {
        for (int v : graph[u]) {
            reversed[v].push_back(u);  // reverse edge
        }
    }
    return reversed;
}

// BFS function to compute shortest distances from a start node
unordered_map<int, int> bfs(const vector<vector<int>>& graph, int start) {
    unordered_map<int, int> dist;
    queue<pair<int, int>> q;
    unordered_set<int> visited;

    q.push({start, 0});
    visited.insert(start);

    while (!q.empty()) {
        auto [node, d] = q.front();
        q.pop();
        dist[node] = d;

        for (int neighbor : graph[node]) {
            if (!visited.count(neighbor)) {
                visited.insert(neighbor);
                q.push({neighbor, d + 1});
            }
        }
    }
    return dist;
}

// Main function to find shortest ancestral path
pair<int, int> shortestAncestralPath(const vector<vector<int>>& graph, int v, int w) {
    vector<vector<int>> reversedGraph = reverseGraph(graph);
    unordered_map<int, int> distV = bfs(reversedGraph, v);
    unordered_map<int, int> distW = bfs(reversedGraph, w);

    int minDistance = INT_MAX;
    int ancestor = -1;

    for (auto& [node, d1] : distV) {
        if (distW.count(node)) {
            int totalDist = d1 + distW[node];
            if (totalDist < minDistance) {
                minDistance = totalDist;
                ancestor = node;
            }
        }
    }

    if (ancestor == -1) return {-1, -1};  // No common ancestor
    return {minDistance, ancestor};
}

```


