

## *Problem statement*
https://leetcode.com/problems/find-eventual-safe-states/description/
## *Approach*
![[Pasted image 20250606130612.png]]
![[Pasted image 20250606132123.png]]
![[Pasted image 20250718202428.png]]
## *Code*

```c++
// User function Template for C++

class Solution {
  public:
    
    bool isCyclic(int node,vector<int> adj[],vector<int>&visited,vector<int>&currentpath){
        visited[node]=1;
        currentpath[node]=1;
        for(int i=0;i<adj[node].size();i++){
            int nbr=adj[node][i];
            if(!visited[nbr]){
                if(isCyclic(nbr,adj,visited,currentpath)){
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
    
    vector<int> eventualSafeNodes(int V, vector<int> adj[]) {
        // code here
        //adj is adjacency list;
        vector<int>visited(V,0);
        vector<int>currentpath(V,0);
        vector<int>safenodes;
        for(int i=0;i<V;i++){
            if(!visited[i]){
                isCyclic(i,adj,visited,currentpath);
            }
        }
        for(int i=0;i<V;i++){
            if(currentpath[i]==0){
                safenodes.push_back(i);
            }
        }
        return safenodes;
        
    }
};

```

