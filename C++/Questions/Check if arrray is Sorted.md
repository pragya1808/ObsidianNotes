

## *Problem statement*
https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/description/
## *Approach*

###### 💡 Intuition
If the array was sorted and then rotated, there can be **at most one point** where the order decreases — that is, where `nums[i] > nums[i+1]`.

If there are **more than one** such decreases, it’s not a valid rotated sorted array.

Also, we need to check the **wrap-around** condition — the last element should not be greater than the first one if a rotation happened.
###### 🧠 Algorithm
1. Initialize a counter `count = 0`.
2. Traverse the array:
    - Whenever you find `nums[i] > nums[(i+1) % n]`, increment `count`.
3. If `count > 1`, return `false`.
4. Otherwise, return `true`.
## *Code*
```cpp
class Solution {
public:
    bool check(vector<int>& nums) {
        int count = 0;
        int n = nums.size();
        
        for (int i = 0; i < n; i++) {
            if (nums[i] > nums[(i + 1) % n]) {
                count++;
            }
            if (count > 1) return false;
        }
        
        return true;
    }
};
```



