




## *Problem statement*
https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1
## *Approach*

https://www.geeksforgeeks.org/dsa/eulerian-path-and-circuit/
![[Pasted image 20250720200212.png]]
![[Pasted image 20250720204345.png]]
**Eulerian Circuit***
A graph has an Eulerian Cycle ****if and only if**** the below two conditions are ****true****
- All vertices with non-zero degree are part of a single connected component. (We ignore isolated vertices— those with zero degree — as they do not affect the cycle.)
- Every vertex in the graph has an even degree.
**Eulerian Path***
A graph has an Eulerian Path ****if and only if**** the below two conditions are ****true****
- All vertices with non-zero degree must belong to the same connected component. (Same as Eulerian Cycle)
- Exactly ****Zero or Two**** Vertices with ****Odd**** Degree:
## *Code*
```c++
class Solution {
  public:
    void dfs(int node, vector<int>&visited,vector<int>adj[]){
        visited[node]=1;
        for(int &nbr:adj[node]){
            if(!visited[nbr]){
                dfs(nbr,visited,adj);
            }
        }
    }
    int isEulerCircuit(int V, vector<int> adj[]) {
        // Code here
        vector<int>visited(V,0);
        int start=-1;
        //find the first node that has non zero degree
        for(int i=0;i<V;i++){
            if(adj[i].size()>0){
                start=i;
                break;
            }
        }
        // No edges: graph is trivially Eulerian
        if (start == -1) {
            return 2;
        }
        dfs(start,visited,adj);
        // Check if all non-zero degree vertices are connected
        for(int i=0;i<V;i++){
            if(adj[i].size()>0 && !visited[i]){
                return 0;
            }
        }
        int odd=0;
        for(int i=0;i<V;i++){
            if(adj[i].size()%2!=0){
                odd++;
            }
        }
        if(odd==0){
            return 2;
        }else if(odd==2){
            return 1;
        }else{
            return 0;
        }
    }
};
```



