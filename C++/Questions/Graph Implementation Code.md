###### AdjacencyMatrix
```c++
void printgraph(vector<vector<int>>adjacencymatrix){
    for(int i=1;i<=4;i++){
        cout<<"Node: "<<i<<", Neighbours: ";
        for(int j=1;j<=4;j++){
            if(adjacencymatrix[i][j]==1){
                cout<<j<<" ";
            }
        }
        cout<<endl;
    }
}
int main(){
    vector<vector<int>>edgelist={
    {1,2},{2,3},{3,4},{4,2},{1,3}
    };
    int n=5;
    vector<vector<int>>adjacencymatrix(5,vector<int>(5,0));
    for(int i=0;i<edgelist.size();i++){
        int a=edgelist[i][0],b=edgelist[i][1];
        adjacencymatrix[a][b]=1;
        adjacencymatrix[b][a]=1;
    }![[Pasted image 20250604143948.png]]
    printgraph(adjacencymatrix);
}
```
###### AdjacencyList
```c++
void printgraph(unordered_map<int,vector<int>>graph){
    for(auto x:graph){
        cout<<"Node: "<<x.first<<",Neighbors: ";
        for(int node:x.second){
            cout<<node<< " ";
	    }
	    cout<<endl;
    }
}
int main( ){
    vector<vector<int>>edgelist={
    {1,2},{2,3},{3,4},{4,2},{1,3}
    };
    unordered_map<int,vector<int>>graph
    for(int i=0;i<edgelist.size();i++){
        int a=edgelist[i][0],b=edgelist[i][1];
        graph[a].push_back(b);
        graph[b].push_back(a);
    }
    printgraph(graph);
}
```

