

## *Problem statement*
https://leetcode.com/problems/search-in-rotated-sorted-array/description/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int helper(vector<int>&arr,int low,int high,int target){
        if(low>high){
            return -1;
        }
        int mid = low+(high-low)/2;
        if(arr[mid]==target){
            return mid;
        }else if(arr[low]<=arr[mid]){//eft half sorted;
            if(arr[low]<=target && target<arr[mid]){
                return helper(arr,low,mid-1,target);
            }else{
                return helper(arr,mid+1,high,target);
            }
        }else{
            if(arr[mid]<target && target<=arr[high]){
                return helper(arr,mid+1,high,target);
            }else{
                return helper(arr,low,mid-1,target);
            }
        }
    }
    int search(vector<int>& nums, int target) {
        return helper(nums,0,nums.size()-1,target);
    }
};
```


