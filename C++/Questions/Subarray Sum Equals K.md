

## *Problem statement*
https://leetcode.com/problems/subarray-sum-equals-k/
## *Approach*
https://chatgpt.com/share/68fa73c6-6f1c-8011-b3ea-d1a8f7e96e26
## *Code*
```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> prefixCount;
        prefixCount[0] = 1;  // Base case

        int prefixSum = 0, count = 0;
        for (int num : nums) {
            prefixSum += num;

            // Check if prefixSum - k exists
            if (prefixCount.find(prefixSum - k) != prefixCount.end()) {
                count += prefixCount[prefixSum - k];
            }

            // Store current prefixSum count
            prefixCount[prefixSum]++;
        }
        return count;
    }
};
```


