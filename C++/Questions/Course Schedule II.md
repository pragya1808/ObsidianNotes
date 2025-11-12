

## *Problem statement*
https://leetcode.com/problems/course-schedule-ii/
## *Approach*
similar approach as [[Topological Sort-using DFS]] or [[Topological Sort-using BFS]]
## *Code*
```c++
#include<queue>

class Solution {
public:
    vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> graph(numCourses);
        vector<int> indegree(numCourses, 0);
        
        // Build graph
        for (auto& pre : prerequisites) {
            int u = pre[1]; // prerequisite
            int v = pre[0]; // course
            graph[u].push_back(v);
            indegree[v]++;
        }
        
        // Topological sort (BFS)
        queue<int> q;
        for (int i = 0; i < numCourses; i++) {
            if (indegree[i] == 0) q.push(i);
        }
        
        vector<int> ans;
        while (!q.empty()) {
            int f = q.front(); q.pop();
            ans.push_back(f);
            for (int nbr : graph[f]) {
                indegree[nbr]--;
                if (indegree[nbr] == 0) q.push(nbr);
            }
        }
        // Cycle check
        if (ans.size() != numCourses)
            ans.clear();  // or return empty vector
        
        return ans;

    }
}
```


