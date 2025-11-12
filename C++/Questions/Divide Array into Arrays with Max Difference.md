

## *Problem statement*
https://leetcode.com/problems/divide-array-into-arrays-with-max-difference/solutions/4502722/divide-array-into-arrays-with-max-difference/?envType=daily-question&envId=2025-06-18
## *Approach*
![[Pasted image 20250618192643.png]]
![[Pasted image 20250618192702.png]]

## *Code*
```c++

class Solution {
public:
    vector<vector<int>> divideArray(vector<int>& nums, int k) {
        sort(nums.begin(), nums.end());
        vector<vector<int>>res;
        for(int i=0;i<nums.size();i+=3){
            if (i + 2 >= nums.size() || nums[i + 2] - nums[i] > k) {
                //i is the smallest in each grp and i+2 is largest
                return {};  // return empty 2D vector if group is invalid
            }
            res.push_back({nums[i], nums[i + 1], nums[i + 2]});

        }
        return res;
    }
};

```


