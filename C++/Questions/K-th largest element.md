

## *Problem statement*
https://leetcode.com/problems/kth-largest-element-in-an-array/submissions/1699971633/
## *Approach*
![[Pasted image 20250716162325.png]]
## *Code*
```cpp
#include<queue>
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        priority_queue<int,vector<int>,greater<int>>pq;
        for(int i=0;i<nums.size();i++){
            pq.push(nums[i]);
            if(pq.size()>k){
                pq.pop();
            }
        }
        return pq.top();
    }
};
```


