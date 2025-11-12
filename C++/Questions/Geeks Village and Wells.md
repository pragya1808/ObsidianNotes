

## *Problem statement*
https://www.geeksforgeeks.org/problems/geeks-village-and-wells--170647/1
## *Approach*
![[Pasted image 20250611224602.png]]
![[Pasted image 20250611225431.png]]
![[Pasted image 20250611225646.png]]
MULTI SOURCE BFS
![[Pasted image 20250611225659.png]]
![[Pasted image 20250611230310.png]]
multi source bfs from well
![[Pasted image 20250611231011.png]]
## *Code*

```c++
// User function Template for C++
#include<queue>
class Solution {
  public:
    vector<vector<int>> chefAndWells(int n, int m, vector<vector<char>> &c) {
        // Code here
        vector<vector<int>> temp = {
            {1,0},{-1,0},{0,1},{0,-1}
        };
        vector<vector<int>> result(n,vector<int>(m,0));
        queue<pair<int,int>> pq;
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                if(c[i][j]=='W'){
                    pq.push({i,j});
                }   
            }
        }
        int counter=1;
        while(!pq.empty()){
            int sze=pq.size();
            while(sze--){
                pair<int,int> p=pq.front();
                pq.pop();
                for(int k=0;k<4;k++){
                    int ii=p.first+temp[k][0];
                    int jj=p.second+temp[k][1];
                    if(ii>=0 && ii<n &&jj>=0 && jj<m &&(c[ii][jj]=='.'||c[ii][jj]=='H')){
                        if(c[ii][jj]=='H'){
                            result[ii][jj]=2*counter;
                        }
                        c[ii][jj]='X';
                        pq.push({ii,jj});
                    }
                }
                
            }
            counter++;
        }
        
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                if(c[i][j]=='H'){
                    result[i][j]=-1;
                }
            }
        }
        return result;
    }
};
```

