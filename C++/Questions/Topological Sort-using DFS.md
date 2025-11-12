

## *Problem statement*

## *Approach*
https://chatgpt.com/share/687e03f1-7394-8004-a4fe-27dec6ebde6c
![[Pasted image 20250721144057.png]]
![[Screencast from 2025-06-08 22-18-04.webm]]
## *Code*
```c++
#include<stack>
class Solution {
  public:
  stack<int>stk;
  
    void dfs(int node,vector<int>&visited,vector<vector<int>>&graph){
        visited[node]=1;
        for(int i=0;i<graph[node].size();i++){
            int nbr=graph[node][i];
            if(!visited[nbr]){
                dfs(nbr,visited,graph);
            }
        }
        stk.push(node);
    }
    vector<int> topoSort(int V, vector<vector<int>>& edges) {
       vector<int>visited(V,0);
       vector<int>ans;
       vector<vector<int>>graph(V);
       for(int i=0;i<edges.size();i++){
           int a=edges[i][0];
           int b=edges[i][1];
           graph[a].push_back(b);
       }
       for(int i=0;i<V;i++){
           if(!visited[i]){
               dfs(i,visited,graph);
           }
       }
       while(!stk.empty()){
           int f=stk.top();
           stk.pop();
           ans.push_back(f);
       }
       return ans; 
    }
};
```

