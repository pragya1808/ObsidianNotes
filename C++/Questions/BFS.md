[bfs on adjacency matrix](https://www.geeksforgeeks.org/dsa/implementation-of-bfs-using-adjacency-matrix/)
- we use queues for implementation
```c++
void bfs(int source, unordered_map<int, vector<int>>graph,int n){
    queue<int> q;
    vector<int>visited(n+1);
    
    q.push(source);
    visited[source]=1;
    while(!q.empty()){
        int f=q.front();
        q.pop();
        cout<<f<<" ";
        for(int nbr:graph[f]){
            if(!visited[nbr]){
                visited[nbr]=1;
                q.push(nbr);
            }
        }
    } 
}
```
![[Pasted image 20250602182417.png]]
![[Pasted image 20250602182447.png]]![[Pasted image 20250602183527.png]]