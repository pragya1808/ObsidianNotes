

## *Problem statement*
return list containing vertices in topological sort
must be directed acyclic graph ie not contain any cycles
## *Approach*
zero indegree means zero dependency
![[Pasted image 20250607153658.png]]
![[Pasted image 20250607155206.png]]
![[Pasted image 20250607154910.png]]
traverse the zero indegree node first and with each traversal of such node reduce the indegree of the nodes depending on it by one. if after reducing, dependency=0 then add it to the queue.
![[Pasted image 20250607155433.png]]
we don't need a visited array -if there is no cycle it will be handled due to the levelwise traversal of queues
even if there is a cycle,that will be handled by the queue
if there is a cycle degree of neighbour will never be zero and it will not be added in the queue
this can also be used for cycle detetion using bfs, after loop in the indegree array if any of the node has non-zero indegree then a cycle exists
finding indegree;
![[Pasted image 20250607210317.png]]

## *Code*
```c++
#include<queue>
class Solution {
  public:
    vector<int> topoSort(int V, vector<vector<int>>& edges) {
        vector<vector<int>>graph(V);
        vector<int>indegree(V,0);
        vector<int>ans;
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0];
            int b=edges[i][1];
            graph[a].push_back(b);
        }
        for(int i=0;i<V;i++){
            for(int &x:graph[i]){
                indegree[x]+=1;
            }
        }
        queue<int> q;
        for(int i=0;i<V;i++){
            if(indegree[i]==0){
                q.push(i);
            }
        }
        
        while(!q.empty()){
            int f=q.front();
            q.pop();
            ans.push_back(f);
            for(int x:graph[f]){
                indegree[x]--;
                if(indegree[x]==0){
                    q.push(x);
                }
            }
        }
        return ans;
    }
};
```

![[Pasted image 20250718212713.png]]