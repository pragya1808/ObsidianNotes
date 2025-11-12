

## *Problem statement*
https://leetcode.com/problems/maximum-product-subarray/submissions/1810341107/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int n = nums.size();
        int ans = nums[0];
        int currMax = nums[0];
        int currMin = nums[0];

        for (int i = 1; i < n; i++) {
            if (nums[i] < 0)
                swap(currMax, currMin);  // sign flip

            currMax = max(nums[i], nums[i] * currMax);
            currMin = min(nums[i], nums[i] * currMin);

            ans = max(ans, currMax);
        }
        return ans;
    }
};
```
using dp
```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int n = nums.size();
        vector<int> dpMax(n), dpMin(n);
        
        dpMax[0] = dpMin[0] = nums[0];
        int ans = nums[0];

        for (int i = 1; i < n; i++) {
            dpMax[i] = max({nums[i], nums[i] * dpMax[i-1], nums[i] * dpMin[i-1]});
            dpMin[i] = min({nums[i], nums[i] * dpMax[i-1], nums[i] * dpMin[i-1]});
            ans = max(ans, dpMax[i]);
        }

        return ans;
    }
};

```
