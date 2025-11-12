

## *Problem statement*
You are given an integer array `nums`.

A **special triplet** is defined as a triplet of indices `(i, j, k)` such that:
- `0 <= i < j < k < n`, where `n = nums.length`
- `nums[i] == nums[j] * 2`
- `nums[k] == nums[j] * 2`
Return the total number of **special triplets** in the array.

Since the answer may be large, return it **modulo** `109 + 7`.
## *Approach*
![[Pasted image 20250615124154.png]]
![[Pasted image 20250615124213.png]]
![[Pasted image 20250615124406.png]]
![[Pasted image 20250615124447.png]]
![[Pasted image 20250615124513.png]]

## *Code*
#### Unoptimised Code
```c++
class Solution {
public:
    int specialTriplets(vector<int>& nums) {
        int n = nums.size();
        int counter = 0;
        for (int j = 1; j < n - 1; j++) {
            int find_val = nums[j] * 2;
            int left = 0, right = 0;
            for (int i = 0; i < j; i++) {
                if (nums[i] == find_val) left++;
            }
            for (int k = j + 1; k < n; k++) {
                if (nums[k] == find_val) right++;
            }
            counter += left * right;
        }
        return counter;
    }
};
```
#### Optimised Code
```c++
#include <vector>
#include <unordered_map>
using namespace std;
class Solution {
public:
    int specialTriplets(vector<int>& nums) {
        int n = nums.size();
        unordered_map<int, int> left, right;
        // Count frequency of all elements to the right initially
        for (int val : nums) {
            right[val]++;
        }
        int count = 0;
        for (int j = 0; j < n; j++) {
            int curr = nums[j];
            right[curr]--;  
            // We're processing this element, so reduce count from right
            int target = 2 * curr;
            
            if (left.count(target) && right.count(target)) {
                count += left[target] * right[target];
            }
            left[curr]++;  // Add this element to the left map
        }
        return count;
    }
};
```