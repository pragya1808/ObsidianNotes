

## *Problem statement*
https://leetcode.com/problems/frequency-of-the-most-frequent-element/description/
## *Approach*
## *Code*
```cpp
//sliding window
class Solution {
public:
    int maxFrequency(vector<int>& nums, int k) {
        sort(nums.begin(),nums.end());
        int left=0;
        long long sum=0;
        int maxFreq=0;
        for(int right=0;right<nums.size();right++){
            sum+=nums[right];
            // Check if we can make all elements in window equal to nums[right]
            // Cost = nums[right] * windowSize - sum
            while((long long)nums[right] * (right - left + 1) - sum > k) {
                sum -= nums[left];
                left++;
            }
            maxFreq = max(maxFreq, right - left + 1);
        }
        return maxFreq;
    }
};
```


