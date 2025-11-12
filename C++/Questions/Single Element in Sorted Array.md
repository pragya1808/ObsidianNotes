

## *Problem statement*
https://leetcode.com/problems/single-element-in-a-sorted-array/description/
## *Approach*
Because the array is sorted and pairs appear twice, they always occupy **even-odd indices** until the single element disrupts the pattern.

- Before the single element:
    - pairs start at **even** index (e.g., 0, 2, 4, ...)
- After the single element:
    - pairs start at **odd** index.
We can use this property to decide which half of the array to search.
## *Code*
```cpp
class Solution {
public:
    int singleNonDuplicate(vector<int>& nums) {
        int low = 0, high = nums.size() - 1;
        
        while (low < high) {
            int mid = low + (high - low) / 2;
            
            // Ensure mid is even
            if (mid % 2 == 1) mid--;
            
            if (nums[mid] == nums[mid + 1]) {
                // Pair is fine, unique element is on right
                low = mid + 2;
            } else {
                // Pair is broken, unique element is on left (including mid)
                high = mid;
            }
        }
        
        return nums[low];
    }
};
```


