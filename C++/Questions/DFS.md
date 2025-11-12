```c++
void dfs(int node,unordered_map<int,vector<int>>graph,int n,vector<int>&visited){
    cout<<node<<" ";
    visited[node]=1;
    for(int nbr:graph[node]){
        if(!visited[nbr]){
            dfs(nbr,graph,n,visited);
        }
    }
}
int main(){
    vector<vector<int>>edgelist={
    {0,1},{1,4},{1,2},{2,3}
    };
    int n=5;
    unordered_map<int,vector<int>>graph;
    for(int i=0;i<edgelist.size();i++){
        int a=edgelist[i][0],b=edgelist[i][1];
        graph[a].push_back(b);
        graph[b].push_back(a);
    }
    cout<< " DFS order: ";
    vector<int>visited(n);
    dfs(0,graph,n,visited);
}
```

![[Pasted image 20250602192648.png]]

