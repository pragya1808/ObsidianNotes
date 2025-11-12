

## Problem statement

You have been given an integer array/list(ARR) of size N which contains numbers from 0 to (N - 2). Each number is present at least once. That is, if N = 5, the array/list constitutes values ranging from 0 to 3 and among these, there is a single integer value that is present twice. You need to find and return that duplicate number present in the array.

## Approach
iterate 2 loops through the array, for each element , if there is another index containing the same element then return that index

## Code
approach 1: high time comlexity

![[Pasted image 20241222200804.png]]

approach 2: low time complexity
```cpp
class Solution {
public:
    int findDuplicate(vector<int>& nums) {
       int slow = nums[0];
        int fast = nums[0];
        
        // Phase 1: find intersection
        do {
            slow = nums[slow];
            fast = nums[nums[fast]];
        } while (slow != fast);
        
        // Phase 2: find entrance to cycle
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }
        
        return slow;
    
    }
};
```
