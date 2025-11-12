

## *Problem statement*

## *Approach*
[[Stacks & Queues]] [[Nearest Smaller to Left]]
https://chatgpt.com/share/68600376-c218-8011-bf2d-63ae50de02b3
![[Pasted image 20250628174320.png]]
push second in vector
![[Pasted image 20250628181832.png]]
![[Pasted image 20250628191030.png]]
![[Pasted image 20250629163426.png]]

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
                right[i]=n;//index,height pair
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
    
    int largestRectangleArea(vector<int>& heights) {
        vector<int> width;
        vector<int> leftarr=left(heights);
        vector<int> rightarr= right(heights);
        for(int i=0;i<heights.size();i++){
            width.push_back(rightarr[i]-leftarr[i]-1);
        }
        vector<int> area;
        for(int i=0;i<heights.size();i++){
            area.push_back(heights[i]*width[i]);
        }
        int max=0;
        for(int i=0;i<area.size();i++){
            if(area[i]>max){
                max=area[i];
            }
        }
        return max;
    }
    
};
```



