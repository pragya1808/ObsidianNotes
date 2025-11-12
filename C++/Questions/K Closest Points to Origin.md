

## *Problem statement*
https://leetcode.com/problems/k-closest-points-to-origin/submissions/1700104520/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
        priority_queue<pair<int , pair<int,int>>> maxHeap;
        vector<vector<int>> ans;

        for(int i=0; i<points.size(); i++){
            int x = points[i][0];
            int y = points[i][1];
            int dis = x*x + y*y;

            maxHeap.push({dis, {x,y}});

            if(maxHeap.size() > k){
                maxHeap.pop();
            }
        }
        while(!maxHeap.empty()){
            ans.push_back({maxHeap.top().second.first , maxHeap.top().second.second});
            maxHeap.pop();
        }
        return ans;
    }
};
```


