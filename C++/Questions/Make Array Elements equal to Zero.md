

## *Problem statement*
https://leetcode.com/problems/make-array-elements-equal-to-zero/description/?envType=daily-question&envId=2025-10-27
## *Approach*
https://chatgpt.com/share/6900dbd6-18f0-8011-96fe-a161fb4e3f82
## *Code*
optimal:
```cpp
class Solution {
public:
    int countValidSelections(vector<int>& nums) {
        int n = nums.size();
        int ans = 0;
        int sum = accumulate(nums.begin(), nums.end(), 0);
        int leftSum = 0;
        int rightSum = sum;
        for (int i = 0; i < n; i++) {
            if (nums[i] == 0) {
                if (leftSum - rightSum >= 0 && leftSum - rightSum <= 1) {
                    ans++;
                }
                if (rightSum - leftSum >= 0 && rightSum - leftSum <= 1) {
                    ans++;
                }
            } else {
                leftSum += nums[i];
                rightSum -= nums[i];
            }
        }
        return ans;
    }
};
```
simulation:
```cpp
class Solution {
public:
    int countValidSelections(vector<int>& arr) {
        int n = arr.size();
        int count = 0;

        for (int i = 0; i < n; i++) {
            if (arr[i] == 0) {
                // Try both directions: 1 = right, 0 = left
                for (int lefttoright = 0; lefttoright <= 1; lefttoright++) {
                    vector<int> nums = arr;
                    int curr = i;
                    int dir = lefttoright ? 1 : -1;

                    while (curr >= 0 && curr < n) {
                        if (nums[curr] == 0) {
                            curr += dir;
                        } else {
                            nums[curr]--;
                            dir = -dir;  // reverse direction
                            curr += dir;
                        }
                    }

                    bool allZero = true;
                    for (int x : nums) {
                        if (x != 0) {
                            allZero = false;
                            break;
                        }
                    }
                    if (allZero) count++;
                }
            }
        }

        return count;
    }
};
```

