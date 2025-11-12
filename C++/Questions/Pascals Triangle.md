

## *Problem statement*
https://leetcode.com/problems/pascals-triangle/submissions/1810092235/
## *Approach*
![[Pasted image 20251024120446.png]]
## *Code*
memory optimised:
```cpp
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>>ans;

        for(int i=0;i<numRows;i++){
                vector<int>row(i+1,1);
                for(int j=1;j<i;j++)
                    row[j] = ans[i-1][j-1] + ans[i-1][j];
                ans.push_back(row);
            }
            return ans;
        }
};
```
first try:
```cpp
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>>pas(numRows,vector<int>(numRows,0));
        for(int i=0;i<numRows;i++){
            pas[i][0]=1;
            pas[i][i]=1;
        }
        for(int i=2;i<numRows;i++){
            for(int j=1;j<numRows && j!=i;j++){
                pas[i][j]=pas[i-1][j-1]+pas[i-1][j];
            }
        }
        vector<vector<int>>res(numRows);
        for(int i=0;i<numRows;i++){
            for(int j=0;j<numRows;j++){
                if(pas[i][j]!=0){
                    res[i].push_back(pas[i][j]);
                }
            }
        }
        return res;
    }
};
```


