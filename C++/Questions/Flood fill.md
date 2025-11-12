

## *Problem statement*
https://leetcode.com/problems/flood-fill/description/ 
## *Approach*
https://youtu.be/ExyjnY_dU1c?si=4lT1cck2ji5q8cJU
![[Pasted image 20250611180152.png]]
![[Pasted image 20250611180442.png]]
![[Pasted image 20250611180656.png]]
if the colour to be changed is the same as original colour then no need to call 
## *Code*

using dfs
```c++
class Solution {

public:

int temp[4][2]={{-1,0},{1,0},{0,-1},{0,1}};

int row,column;

  

void dfs (vector<vector<int>>& image,int i,int j,int original,int newcolour){

if(i<0||i>=row||j<0||j>=column||image[i][j]!=original){

return;

}

image[i][j]=newcolour;

for(int k=0;k<4;k++){

int ii=i+temp[k][0];

int jj=j+temp[k][1];

dfs(image,ii,jj,original,newcolour);

}

}

vector<vector<int>> floodFill(vector<vector<int>>& image, int sr, int sc, int color) {

row=image.size();

column=image[0].size();

int original=image[sr][sc];

if(original==color){

return image;

}

dfs(image,sr,sc,original,color);

return image;

}

};
```
using bfs:
```c++
class Solution {
public:
    vector<vector<int>> floodFill(vector<vector<int>>& image, int sr, int sc, int color) {
        int row = image.size();
        int column = image[0].size();
        int original = image[sr][sc];

        if (original == color) return image;

        queue<pair<int, int>> q;
        q.push({sr, sc});
        image[sr][sc] = color;

        int directions[4][2] = {{-1,0},{1,0},{0,-1},{0,1}};

        while (!q.empty()) {
            auto [i, j] = q.front();
            q.pop();

            for (int k = 0; k < 4; ++k) {
                int ii = i + directions[k][0];
                int jj = j + directions[k][1];

                if (ii >= 0 && ii < row && jj >= 0 && jj < column && image[ii][jj] == original) {
                    image[ii][jj] = color;
                    q.push({ii, jj});
                }
            }
        }

        return image;
    }
};

```
![[Pasted image 20250611192905.png]]
![[Pasted image 20250611192917.png]]
