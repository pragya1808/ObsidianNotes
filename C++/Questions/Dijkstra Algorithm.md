

## *Problem statement*
**Dijkstra’s Algorithm** is a **shortest path algorithm** used to find the **minimum distance from a starting node to all other nodes** in a **weighted graph with non-negative edges**.
## *Approach*
![[Pasted image 20250613210505.png]]
pair me dist phle store krna hai so that priority queue me distance ke basis pr sort ho
![[Pasted image 20250719011151.png]]
## *Code*
```c++
#include <iostream>
#include <queue>
using namespace std;

class Solution {
  public:
    vector<int> dijkstra(int V, vector<vector<int>> &edges, int src) {
        // Code here
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;//min heap
//distance,node
        vector<vector<pair<int,int>>>graph(V);
        for(int i=0;i<edges.size();i++){
            int a = edges[i][0];
            int b = edges[i][1];
            int w = edges[i][2];
            graph[a].push_back({b,w});
            graph[b].push_back({a,w});
        }
    
    vector<int>distance(V,INT_MAX);
    distance[src]=0;
    pq.push({0,src});
    while(!pq.empty()){
        pair<int,int> f=pq.top();
        pq.pop();
        int src_dist=f.first;
        int node=f.second;
        for(auto &x:graph[node]){
            int nbr=x.first;
            int weight=x.second;
            
            int saved_dist=distance[nbr];
            int new_dist=weight+src_dist;
            if(new_dist<saved_dist){
                pq.push({new_dist,nbr});
                distance[nbr]=new_dist;
            }
        }
    }
        for(int i=0;i<V;i++){
            if(distance[i]==INT_MAX){
                distance[i]=-1;
            }
        }
    
    return distance;
    }
    
};
```
