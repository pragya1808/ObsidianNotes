

## *Problem statement*
https://leetcode.com/problems/rearrange-array-elements-by-sign/submissions/1809415627/
## *Approach*

## *Code*
optimal
```cpp
class Solution {
public:
    vector<int> rearrangeArray(vector<int>& nums) {
        int n = nums.size();
        vector<int> res(n);
        int posIndex = 0, negIndex = 1;
        
        for(int i = 0; i < n; i++)
        {
            if(nums[i] > 0)
            {
                res[posIndex] = nums[i];
                posIndex += 2;
            }
            else
            {
                res[negIndex] = nums[i];
                negIndex += 2;
            }
        }
        
        return res;
    }
};
```
mine
```cpp
class Solution {
public:
    vector<int> rearrangeArray(vector<int>& nums) {
        vector<int>positive;
        vector<int>negative;
        for(int i=0;i<nums.size();i++){
            if(nums[i]<0){
                negative.push_back(nums[i]);
            }else{
                positive.push_back(nums[i]);
            }
        }
        int i=0;
        vector<int>res;
        while(i<positive.size() && i<negative.size()){
            res.push_back(positive[i]);
            res.push_back(negative[i++]);
        }
        return res;
    }
};
```
