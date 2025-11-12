

## *Problem statement*
https://leetcode.com/problems/course-schedule/description/
## *Approach*
minor changes in the [[Topological Sort-using BFS]] approach
## *Code*
```c++
#include <vector>
#include <queue>
using namespace std;

class Solution {
public:
    vector<int> topoSort(int V, vector<vector<int>>& graph) {
        vector<int> indegree(V, 0);
        vector<int> ans;

        // Build indegree array
        for (int i = 0; i < V; ++i) {
            for (int x : graph[i]) {
                indegree[x]++;
            }
        }

        // Start with nodes with indegree 0
        queue<int> q;
        for (int i = 0; i < V; ++i) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }

        while (!q.empty()) {
            int node = q.front();
            q.pop();
            ans.push_back(node);

            for (int neighbor : graph[node]) {
                indegree[neighbor]--;
                if (indegree[neighbor] == 0) {
                    q.push(neighbor);
                }
            }
        }

        return ans;
    }

    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        // Build graph: b -> a means to take a, you must take b first
        vector<vector<int>> graph(numCourses);
        for (const auto& p : prerequisites) {
            int a = p[0], b = p[1];
            graph[b].push_back(a); // edge from b to a
        }

        vector<int> order = topoSort(numCourses, graph);

        // If topological sort visited all nodes, return true
        return order.size() == numCourses;
    }
};

```


