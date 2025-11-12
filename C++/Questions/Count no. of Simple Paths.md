

## *Problem statement*
https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1
## *Approach*
[[Find if path exists]]
![[Pasted image 20250720003217.png]]
![[Pasted image 20250720003228.png]]
![[Pasted image 20250720003239.png]]

## *Code*

```c++
class Solution {
  public:
  
    // Function to count paths between two vertices in a directed graph.
    void dfs(int node,vector<int>adj[],vector<int>&visited,int &count,int destination){
        visited[node]=1;
        if(node==destination){
            count+=1;
        }else{
             for(int &nbr:adj[node]){
            if(!visited[nbr]){
                dfs(nbr,adj,visited,count,destination);
               }
            }
        }
        visited[node]=0;//backtrack
    }
    int countPaths(int V, vector<int> adj[], int source, int destination) {
        // Code here
        int count=0;
        vector<int>visited(V,0);
        dfs(source,adj,visited,count,destination);
        return count;
    }
};
```

