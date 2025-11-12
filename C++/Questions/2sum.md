

## Problem statement
https://leetcode.com/problems/two-sum/submissions/1809356950/
## Approach
Iterate two loops through the array
choose the first element 
if first element+(next element,or, 3rd element,..,last element) of the array=target then they are the first  pair
repeat with next elements and count the number of pairs

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp; // value -> index

        for (int i = 0; i < nums.size(); i++) {
            int complement = target - nums[i];
            // Check if the complement exists in map
            if (mp.find(complement) != mp.end()) {
                return {mp[complement], i}; // found the pair
            }
            // Store the current number and its index
            mp[nums[i]] = i;
        }
        return {}; // Just in case (problem says there's exactly one solution)
    }
};

```


https://chatgpt.com/share/67e58e55-6fac-8011-88ed-fb55fb0b6f49
optimal case