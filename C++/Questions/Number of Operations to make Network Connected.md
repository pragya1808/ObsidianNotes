

## *Problem statement*
https://leetcode.com/problems/number-of-operations-to-make-network-connected/description/
## *Approach*
![[Pasted image 20250612182027.png]]
![[Pasted image 20250612182840.png]]
![[Pasted image 20250612182944.png]]
![[Pasted image 20250612183050.png]]
![[Pasted image 20250612183252.png]]
![[Pasted image 20250612183739.png]]
![[Pasted image 20250612183859.png]]
first we find the no. of components
now connections required to connect all nodes is total nodes minus 1
if this condition is satisfied we can make the connections and so return no. of components-1 as ans
if not then we return -1;
## *Code*
```c++
class Solution {
public:

    void dfs(int node, vector<vector<int>>& graph, vector<int>& visited) {
        visited[node] = 1;
        for (int i = 0; i < graph[node].size(); i++) {
            int nbr = graph[node][i];
            if (!visited[nbr]) {
                dfs(nbr, graph, visited);
            }
        }
    }

    int makeConnected(int n, vector<vector<int>>& connections) {
        int reqconnections = n - 1;
        int countconnections = connections.size();
        
        if (reqconnections > countconnections) {
            return -1;
        }

        int countcomponent = 0;
        vector<int> visited(n, 0);
        vector<vector<int>> graph(n);

        for (int i = 0; i < connections.size(); i++) {
            int a = connections[i][0];
            int b = connections[i][1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }

        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                dfs(i, graph, visited);
                countcomponent++;
            }
        }

        return countcomponent - 1;
    }
};

```


