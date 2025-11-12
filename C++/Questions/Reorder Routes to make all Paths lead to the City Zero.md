

## *Problem statement*
https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/
## *Approach*
![[Pasted image 20250603214830.png]]

## *Code*

```c++
class Solution {
public:
void dfs(int node,vector<vector<int>>&forward_nbr,vector<vector<int>>&backward_nbr,int &ans,vector<int>&visited){

visited[node]=1;
for(int nbr:forward_nbr[node]){
if(!visited[nbr]){
ans+=1;
dfs(nbr,forward_nbr,backward_nbr,ans,visited);
}
}
for(int nbr:backward_nbr[node]){
if(!visited[nbr]){
dfs(nbr,forward_nbr,backward_nbr,ans,visited);
}
}
}
int minReorder(int n, vector<vector<int>>& connections) {

vector<vector<int>>forward_nbrs(n);

vector<vector<int>>backward_nbrs(n);

vector<int>visited(n);

for(int i=0;i<connections.size();i++){

int a=connections[i][0];

int b=connections[i][1];

forward_nbrs[a].push_back(b);

backward_nbrs[b].push_back(a);

}

int ans=0;

dfs(0,forward_nbrs,backward_nbrs,ans,visited);

return ans;

}

};
```
