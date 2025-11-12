

## *Problem statement*
https://leetcode.com/problems/max-consecutive-ones/description/
## *Approach*

## *Code*
optimal code:
```cpp
class Solution {
public:
    int findMaxConsecutiveOnes(vector<int>& nums) {
        int count = 0;     // current streak of 1s
        int maxCount = 0;  // maximum streak found

        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] == 1) {
                count++;                    // extend current streak
                maxCount = max(maxCount, count);
            } else {
                count = 0;                  // reset streak when 0 appears
            }
        }
        return maxCount;
    }
};

```
my code:
```cpp
class Solution {
public:
    int findMaxConsecutiveOnes(vector<int>& nums) {
        int i=0;
        int maxfreq=0;
        while(i<nums.size()){
            int count=0;
            if(nums[i]==1){
                while(i<nums.size() && nums[i]==1){
                    i++;
                    count++;
                }
                maxfreq=max(maxfreq,count);
            }else{
                i++;
            }
        }
        return maxfreq;
    }
};
```


