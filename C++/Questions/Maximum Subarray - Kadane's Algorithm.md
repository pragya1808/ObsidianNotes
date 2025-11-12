

## *Problem statement*
https://leetcode.com/problems/maximum-subarray/
## *Approach*
Kadane’s Algorithm is one of the most famous **Dynamic Programming** algorithms — used to find the **maximum sum of a contiguous subarray** within a one-dimensional array of numbers.

Let’s break it down step-by-step 👇
You move through the array while **keeping track of the current subarray sum**.  
If the current sum becomes negative, you **reset it to 0**, since starting fresh will yield a larger sum later.

- Initialize two variables:
    - `maxSum = INT_MIN` (to store the result)
    - `currentSum = 0` (to store ongoing subarray sum)
- Traverse the array:
    - Add the current element to `currentSum`
    - Update `maxSum = max(maxSum, currentSum)`
    - If `currentSum < 0`, reset `currentSum = 0`
- After the loop ends, `maxSum` contains the maximum subarray sum.

###### 🔧 Modified Kadane’s Algorithm (with Subarray Printing)

###### 🧩 Logic Additions:
1. Keep track of:
    - `start` → start index of the current subarray
    - `end` → end index of the best subarray
    - `s` → temporary start index (used when we reset)
2. Whenever we **reset** the current sum (`currentSum < 0`),  
    set `s = i + 1` — meaning the next element could start a new subarray.
3. When we find a **new maxSum**, update:
    - `start = s`
    - `end = i`
## *Code*
```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int mxsum=INT_MIN;
        int current=0;
        for(int i=0;i<nums.size();i++){
            current+=nums[i];
            mxsum=max(mxsum,current);
            if(current<0){
                current=0;
            }
        }
        return mxsum;
    }
};
```


dp implementation
```c++
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        vector<int> dp(n);
        
        dp[0] = nums[0];
        int maxSum = dp[0];
        
        for (int i = 1; i < n; i++) {
            dp[i] = max(nums[i], dp[i - 1] + nums[i]);
            maxSum = max(maxSum, dp[i]);
        }
        
        return maxSum;
    }
};

```

to print the subarray
```c++
#include <bits/stdc++.h>
using namespace std;

void maxSubArray(vector<int>& nums) {
    int n = nums.size();
    int maxSum = INT_MIN, currentSum = 0;
    int start = 0, end = 0, s = 0;

    for (int i = 0; i < n; i++) {
        currentSum += nums[i];

        // Update max sum and subarray indices
        if (currentSum > maxSum) {
            maxSum = currentSum;
            start = s;
            end = i;
        }

        // Reset current sum if it becomes negative
        if (currentSum < 0) {
            currentSum = 0;
            s = i + 1;
        }
    }

    cout << "Maximum Subarray Sum = " << maxSum << endl;
    cout << "Subarray elements: ";
    for (int i = start; i <= end; i++)
        cout << nums[i] << " ";
    cout << endl;
}

int main() {
    vector<int> nums = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    maxSubArray(nums);
    return 0;
}

```