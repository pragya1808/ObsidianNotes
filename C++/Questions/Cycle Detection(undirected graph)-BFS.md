

## *Problem statement*

## *Approach*
here to maintain the parent node we maintain an array
![[Pasted image 20250605174943.png]]

![[Pasted image 20250605194540.png]]

## *Code*
```c++
#include<queue>
class Solution {
  public:
  
    bool bfs(int node,vector<vector<int>>&graph,vector<int>&visited,vector<int>&parent){
        visited[node]=1;
        parent[node]=-1;
        queue<int> q;
        q.push(node);
        while(!q.empty()){
            int f=q.front();
            q.pop();
            for(int i=0;i<graph[f].size();i++){
                int nbr=graph[f][i];
                if(!visited[nbr]){
                    visited[nbr]=1;
                    parent[nbr]=f;
                    q.push(nbr);
                }else if(visited[nbr]==1&&parent[f]!=nbr){//if nbr is visited and is not the parent of f
                    return true;
                }
            }
        }
        return false;
    }
    
    bool isCycle(int V, vector<vector<int>>& edges) {
        // Code 
        vector<int>visited(V,0);
        vector<int>parent(V,0);
        vector<vector<int>>graph(V);
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0];
            int b=edges[i][1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }
        for(int i=0;i<V;i++){
            if(!visited[i]){
                if(bfs(i,graph,visited,parent)){
                    return true;
                }
            }
        }
        return false;
    }
};
```

```c++
#include <queue>
class Solution {
public:
    bool bfs(int node, vector<vector<int>>& graph, vector<int>& visited, vector<int>& parent) {
        visited[node] = 1;
        parent[node] = -1;
        queue<int> q;
        q.push(node);

        while (!q.empty()) {
            int f = q.front();
            q.pop();

            for (int i = 0; i < graph[f].size(); i++) {
                int nbr = graph[f][i];
                if (!visited[nbr]) {
                    visited[nbr] = 1;
                    parent[nbr] = f;
                    q.push(nbr);
                } else if (visited[nbr] == 1 && parent[f] != nbr) {
                    return true;
                }
            }
        }
        return false;
    }

    bool isCycle(int V, vector<vector<int>>& edges) {
        vector<int> visited(V, 0);
        vector<int> parent(V, 0);
        vector<vector<int>> graph(V);

        for (int i = 0; i < edges.size(); i++) {
            int a = edges[i][0];
            int b = edges[i][1];
            graph[a].push_back(b);
            graph[b].push_back(a);
        }

        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                if (bfs(i, graph, visited, parent)) {
                    return true;
                }
            }
        }
        return false;
    }
};

```

