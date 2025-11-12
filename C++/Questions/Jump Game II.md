

## *Problem statement*
https://leetcode.com/problems/jump-game-ii/description/
## *Approach*
This problem is a classic example of Dynamic Programming. Though we can solve this by brute-force, it would be complex. We can use the [[Longest Increasing Subsequence]] problem approach for solving this. As soon as we traverse the array, we should find the minimum number of jumps for reaching that position (index) and update our result array. Once we reach the end, we have the optimum solution at last index in result array.
## *Code*
dp code:
```cpp
class Solution {
public:
    int jump(vector<int>& nums) {
        int step=0, max= 0, pos=0;
        for(int i=0;pos<nums.size() && i<nums.size()-1; i++)
        {
            max= (i+nums[i]>max)? i+nums[i]: max;
            if(i == pos)
            {
                pos= max;
                step++;
            }
        }
        return step;
    }
};
```
better code:
```cpp
class Solution {
public:
    int jump(vector<int>& nums) {
        int step=0, max= 0, pos=0;
        for(int i=0;pos<nums.size() && i<nums.size()-1; i++)
        {
            max= (i+nums[i]>max)? i+nums[i]: max;
            if(i == pos)
            {
                pos= max;
                step++;
            }
        }
        return step;
    }
};
```


