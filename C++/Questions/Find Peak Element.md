

## *Problem statement*
https://leetcode.com/problems/find-peak-element/description/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int findPeakElement(vector<int>& nums) {
        int low = 0, high = nums.size() - 1;
    
        while (low < high) {
            int mid = low + (high - low) / 2;
    
            if (nums[mid] < nums[mid + 1]) {
                // If mid < mid+1, peak lies on the right side
                low = mid + 1;
            } else {
                // If mid >= mid+1, peak lies on the left side (or mid itself)
                high = mid;
            }
        }   
        return low; // low == high -> index of a peak element
    }

};
```


