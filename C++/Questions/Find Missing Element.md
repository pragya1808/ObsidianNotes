

## *Problem statement*

## *Approach*
###### 🚀 Optimal Solution (O(n) time, O(1) space)

Use **mathematical sum** or **XOR** approach.

 **✅ Method 1: Sum Formula**
![[Pasted image 20251023150342.png]]
## *Code*
my approach:
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        sort(nums.begin(),nums.end());
        for(int i=1;i<nums.size();i++){
            if(nums[i]!=nums[i-1]+1){
                return nums[i-1]+1;
            }
        }
        if(nums[0]!=0){
            return 0;
        }
        return nums[nums.size()-1]+1;
    }
};
```
optimal approach:
```c++
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        int n = nums.size();
        int expected_sum = n * (n + 1) / 2;
        int actual_sum = 0;
        for (int num : nums) actual_sum += num;
        return expected_sum - actual_sum;
    }
};
```


