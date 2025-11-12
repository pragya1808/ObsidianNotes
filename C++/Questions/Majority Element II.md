

## *Problem statement*
https://leetcode.com/problems/majority-element-ii/description/
## *Approach*
https://takeuforward.org/data-structure/majority-elementsn-3-times-find-the-elements-that-appears-more-than-n-3-times-in-the-array/

https://www.youtube.com/watch?v=vwZj1K0e9U8&t=6s
### ❌ Issue in your code

You skipped the second verification loop.  
At the end of the first pass, `cnt1` and `cnt2` are _not_ the actual frequencies — they are just counters used for candidate elimination.

So this check:

`if (cnt1 >= mini) res.push_back(ele1); if (cnt2 >= mini) res.push_back(ele2);`

is **incorrect**.  
You must count occurrences again.
### 🧩 Problem source
In your code, these lines:

`if (cnt1 == 0) {     cnt1 = 1;     ele1 = nums[i]; } else if (cnt2 == 0) {     cnt2 = 1;     ele2 = nums[i]; }`

are placed **before** checking if `nums[i]` already equals `ele1` or `ele2`.  
That means when both counters are zero, it may assign a new candidate **without checking existing matches first**, leading to wrong candidates being chosen.
https://chatgpt.com/share/68fb3770-8778-8011-9a1d-e9274ba9625e
## *Code*
```cpp
class Solution {
public:
    vector<int> majorityElement(vector<int>& nums) {
        int cnt1 = 0, cnt2 = 0;
        int ele1 = INT_MIN, ele2 = INT_MIN;

        // Step 1: Find potential candidates
        for (int num : nums) {
            if (num == ele1) cnt1++;
            else if (num == ele2) cnt2++;
            else if (cnt1 == 0) {
                ele1 = num;
                cnt1 = 1;
            }
            else if (cnt2 == 0) {
                ele2 = num;
                cnt2 = 1;
            }
            else {
                cnt1--;
                cnt2--;
            }
        }

        // Step 2: Verify the candidates
        cnt1 = cnt2 = 0;
        for (int num : nums) {
            if (num == ele1) cnt1++;
            else if (num == ele2) cnt2++;
        }

        // Step 3: Collect valid results
        vector<int> res;
        int mini = nums.size() / 3;
        if (cnt1 > mini) res.push_back(ele1);
        if (cnt2 > mini) res.push_back(ele2);

        return res;
    }
};
```


