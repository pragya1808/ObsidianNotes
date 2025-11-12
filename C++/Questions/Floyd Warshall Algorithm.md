

## *Problem statement*
The **Floyd-Warshall algorithm** is a classic algorithm in graph theory used to find the **shortest paths between all pairs of vertices** in a weighted graph.
- Works for **directed** or **undirected** graphs.
- Handles **positive and negative** edge weights.
- Time complexity: **O(V³)** (where V = number of vertices).
- Space complexity: **O(V²)**.
## *Approach*
![[Pasted image 20250615000919.png]]
v^3
time complexity
![[Pasted image 20250615141259.png]]
![[Pasted image 20250615141722.png]]


## *Code*

```c++
class Solution {
  public:
    void floydWarshall(vector<vector<int>> &dist) {
        int n=dist.size();
        for(int k=0;k<n;k++){
            for(int i=0;i<n;i++){
                for(int j=0;j<n;j++){
                    if(dist[i][k] == 1e8 || dist[k][j] == 1e8){
                        continue;
                    }
                    if(dist[i][k]+dist[k][j]<dist[i][j]){
                        dist[i][j]=dist[i][k]+dist[k][j];
                    }
                }
            }
        }  
    }
};
```

