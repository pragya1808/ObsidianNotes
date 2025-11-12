

## *Problem statement*
https://leetcode.com/problems/path-with-minimum-effort/description/
## *Approach*
![[Pasted image 20250613225839.png]]
![[Pasted image 20250613225910.png]]
![[Pasted image 20250613234749.png]]
![[Pasted image 20250613234859.png]]
![[Pasted image 20250614002814.png]]

## *Code*

```cpp
#include<queue>
#include<climits>
class Solution {
public:
    int temp[4][2]={
        {-1,0},{1,0},{0,-1},{0,1}
    };
    
    int minimumEffortPath(vector<vector<int>>& heights) {
      int n=heights.size();
      int m=heights[0].size();
      priority_queue<vector<int>,vector<vector<int>>,greater<vector<int>>>pq;
      vector<vector<int>>dist(n,vector<int>(m,INT_MAX));  
      pq.push({0,0,0});//dist and coordinates
      dist[0][0]=0;
      while(!pq.empty()){
        vector<int> pr=pq.top();
        pq.pop();
        
        int dist_pr=pr[0];
        int x=pr[1],y=pr[2];
        
        for(int i=0;i<4;i++){
            int xx=x+temp[i][0];
            int yy=y+temp[i][1];
            
            if(xx<0 || yy<0 || xx>=n || yy>=m){
                continue;
            }//to minimize the max absolute dist
            //ie id the new max absolute diff is < than the saved max absolute diff update
            int new_dist=max(dist_pr,abs(heights[x][y]-heights[xx][yy]));
            if(new_dist<dist[xx][yy]){
                dist[xx][yy]=new_dist;
                pq.push({new_dist,xx,yy});
            }
        }
      }
      return dist[n-1][m-1];
    }
};
```

## DRY RUN


| 1   | 2   | 3   |
| --- | --- | --- |
| 3   | 8   | 4   |
| 5   | 3   | 5   |
start from (0,0) after level 1 traversal
dist matrix will be

| 1   | 1   | inf |
| --- | --- | --- |
| 2   | inf | inf |
| inf | inf | inf |
after level 2

| 1   | 1   | 1   |
| --- | --- | --- |
| 2   | 5   | inf |
| 2   | inf | inf |
after level 3

| 1   | 1   | 1   |
| --- | --- | --- |
| 2   | 5   | 1   |
| 2   | 5   | inf |
final level

| 1   | 1   | 1   |
| --- | --- | --- |
| 2   | 5   | 1   |
| 2   | 5   | 1   |
so final output =1;


