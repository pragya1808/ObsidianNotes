 

## *Problem statement*
https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1
## *Approach*
this is not a cycle-
![[Pasted image 20250605204820.png]]
![[Pasted image 20250605204954.png]]
![[Pasted image 20250605205349.png]]
![[Pasted image 20250605210145.png]]
since 2 is already in the current path so it return true;
so we will maintain a current path array
![[Pasted image 20250605210706.png]]
![[Pasted image 20250606214929.png]]

## *Code*

```c++
class Solution {
  public:
  
    bool dfs(int node,vector<vector<int>>&graph,vector<int>&visited,vector<int>&currentpath){
        visited[node]=1;
        currentpath[node]=1;
        for(int i=0;i<graph[node].size();i++){
            int nbr=graph[node][i];
            if(!visited[nbr]){
                if(dfs(nbr,graph,visited,currentpath)){
                    return true;
                }
            }else{
                if(currentpath[nbr]==1){
                    return true;
                }
            }
        }
        currentpath[node]=0;
        return false;
    }
    
    bool isCyclic(int V, vector<vector<int>> &edges) {
        // code here
        vector<int>visited(V,0);
        vector<int>currentpath(V,0);
        vector<vector<int>>graph(V);
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0];
            int b=edges[i][1];
            graph[a].push_back(b);
            
            
        }
        for(int i=0;i<V;i++){
            if(!visited[i]){
                if(dfs(i,graph,visited,currentpath)){
                    return true;
                }
            }
        }
        return false;
    }
};
```

