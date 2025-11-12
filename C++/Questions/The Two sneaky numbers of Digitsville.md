

## *Problem statement*
https://leetcode.com/problems/the-two-sneaky-numbers-of-digitville/description/?envType=daily-question&envId=2025-11-04
## *Approach*

## *Code*
```cpp
class Solution {
public:
    vector<int> getSneakyNumbers(vector<int>& nums) {
        vector<int> result;
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            int idx = nums[i] % n;  // get original number even if it's been marked

            if (nums[idx] >= n * 2) continue; // already counted twice, skip

            if (nums[idx] >= n) {
                // second time seeing this index -> duplicate found
                result.push_back(idx);
            }

            nums[idx] += n; // mark visited
        }

        return result;
    }
};
```
 


