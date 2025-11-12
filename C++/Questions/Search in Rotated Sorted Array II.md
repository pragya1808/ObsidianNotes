

## *Problem statement*
https://leetcode.com/problems/search-in-rotated-sorted-array-ii/description/
## *Approach*
[[Search in Rotated Sorted Array I]]
## *Code*
```cpp
class Solution {
public:
    bool helper(vector<int>& arr, int low, int high, int target) {
        if (low > high) return false;

        int mid = low + (high - low) / 2;
        if (arr[mid] == target) return true;

        // ⚠ Handle duplicates at the boundaries
        if (arr[low] == arr[mid] && arr[mid] == arr[high]) {
            // shrink both ends
            return helper(arr, low + 1, high - 1, target);
        }

        // left half sorted
        if (arr[low] <= arr[mid]) {
            if (arr[low] <= target && target < arr[mid])
                return helper(arr, low, mid - 1, target);
            else
                return helper(arr, mid + 1, high, target);
        } 
        // right half sorted
        else {
            if (arr[mid] < target && target <= arr[high])
                return helper(arr, mid + 1, high, target);
            else
                return helper(arr, low, mid - 1, target);
        }
    }

    bool search(vector<int>& nums, int target) {
        return helper(nums, 0, nums.size() - 1, target);
    }
};
```


