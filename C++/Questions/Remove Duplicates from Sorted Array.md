

## *Problem statement*
https://leetcode.com/problems/remove-duplicates-from-sorted-array/submissions/1808828792/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        if (nums.empty()) return 0;

        int i = 0;  // pointer for last unique element
        for (int j = 1; j < nums.size(); j++) {
            if (nums[j] != nums[i]) {
                i++;
                nums[i] = nums[j];
            }
        }
        return i + 1;
    }
};
```


