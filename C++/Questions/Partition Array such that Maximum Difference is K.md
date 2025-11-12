 

## *Problem statement*
https://leetcode.com/problems/partition-array-such-that-maximum-difference-is-k/description/?envType=daily-question&envId=2025-06-19
## *Approach*
https://chatgpt.com/share/6853d021-2ce4-8011-8b54-b429cb3cc4a2
## *Code*
```cpp
class Solution {
public:
    int partitionArray(vector<int>& nums, int k) {
        //since we don't have to return the actual subsequence
        //we just have to return the min. no. of subsequence formed
        //so the order in wich we group them does not matter so we can sort them
    //just assume that the groups are being formed according to their subsequence
        sort(nums.begin(),nums.end());
        int ans=1;
        int index=nums[0];
        for(int i=1;i<nums.size();i++){
            if(nums[i]-index>k){
                ans++;
                index=nums[i];
            }
        }
        return ans;
    }
};
```


