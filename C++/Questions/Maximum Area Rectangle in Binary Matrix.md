

## *Problem statement*
https://leetcode.com/problems/maximal-rectangle/description/
## *Approach*
[[Maximum Area Histogram]]
![[Pasted image 20250628214658.png]]
NSL
NSR
width=right-left-1

## *Code*
```cpp
class Solution {
public:
    vector<int> left (vector<int> &heights){
        int n = heights.size();
        vector<int> left;
        stack<pair<int,int>>s;
        for(int i=0;i<n;i++){
            if(s.empty()){
                left.push_back(-1);
            }else if(!s.empty() && s.top().second<heights[i]){
                left.push_back(s.top().first);
            }else if(!s.empty() && s.top().second>=heights[i]){
                while(!s.empty() && s.top().second>=heights[i]){
                    s.pop();
                }
                if(s.empty()){
                    left.push_back(-1);
                }else{
                    left.push_back(s.top().first);
                }
            }
            s.push({i,heights[i]});
        }
        return left;
    }
    vector<int> right(vector<int> &heights){
        int n = heights.size();
        vector<int> right(n);
        stack<pair<int,int>>stk;
        for(int i=n-1;i>=0;i--){
            if(stk.empty()){
                right[i]=n;
            }else if(!stk.empty() && stk.top().second<heights[i]){
                right[i]=stk.top().first;
            }else if(!stk.empty() && stk.top().second>=heights[i]){
                while(!stk.empty() && stk.top().second>=heights[i]){
                    stk.pop();
                }
                if(stk.empty()){
                    right[i]=n;
                }else{
                    right[i]=stk.top().first;
                }
            }
            stk.push({i,heights[i]});
        }
        return right;
    }
    
    int MAH(vector<int>& heights) {
        vector<int> width;
        vector<int> leftarr=left(heights);
        vector<int> rightarr= right(heights);
        for(int i=0;i<heights.size();i++){
            width.push_back(rightarr[i]-leftarr[i]-1);
        }
        int maxArea = 0;
        for (int i = 0; i < heights.size(); i++) {
            int area = heights[i] * width[i];
            maxArea = std::max(maxArea, area);
        }
        return maxArea;
    }
    
    int maximalRectangle(vector<vector<char>>& matrix) {
        vector<int> v;
        int n=matrix.size();
        int m=matrix[0].size();
        for(int j=0;j<m;j++){
            v.push_back(matrix[0][j]-'0');
        }
        int mx=MAH(v);
        for(int i=1;i<n;i++){
            for(int j=0;j<m;j++){
                if(matrix[i][j]=='0'){
                    v[j]=0;
                }else{
                    v[j]+=(matrix[i][j]-'0');
                }
            }
            mx=max(mx,MAH(v));
        }
        return mx;
    }
};
```



