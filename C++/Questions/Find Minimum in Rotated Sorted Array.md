

## *Problem statement*
https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/
## *Approach*

In a rotated sorted array:

- One half (either left or right of `mid`) will **always be sorted**.
- The **minimum element lies in the unsorted half**.
- Exception: if the whole segment is sorted, the **first element** is the minimum in that segment.
## *Code*

```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int start = 0;
        int end = nums.size() - 1;
        int mini = INT_MAX;

        while (start <= end) {
            int mid = start + (end - start) / 2;

            // If the segment [start..end] is already sorted
            if (nums[start] <= nums[end]) {
                mini = min(mini, nums[start]);
                break; // because everything is sorted, smallest is at start
            }

            // Left half is sorted
            if (nums[start] <= nums[mid]) {
                mini = min(mini, nums[start]); // smallest could be in left part
                start = mid + 1;               // move right to find smaller one
            }
            // Right half is sorted
            else {
                mini = min(mini, nums[mid]);   // mid might be minimum
                end = mid - 1;                 // search left side
            }
        }

        return mini;
    }
};
```
memory optimised:
```cpp
class Solution {
public:
    int findMin(vector<int>& arr) {
  
        int n=arr.size();
        int s=0;
        int e=n-1;
        int ans=arr[0];
        while(s<=e){
            int mid=s+(e-s)/2;
            if(arr[mid]>=arr[0]){
                //right mai jao
                s=mid+1;
            }
            else{
                //line 2 par ho tum 
                //store and compute bcoz L2 kai piche element ho bhi skta
                //hai aur nhi bhi ho skta hai
                ans=arr[mid];
                e=mid-1;
            }
        }
        return ans;
    }
};
```