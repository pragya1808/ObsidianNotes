

## Problem statement
You have been given a random integer array/list(ARR) of size N. Write a function that rotates the given array/list by D elements(towards the left).

## Approach
USE CONCEPT OF CIRCULAR ARRAY WITH COMPLEXITY O(n)
![[Pasted image 20250423173529.png]]
## Code

###### ✅ **Approach 1: Using Extra Array (Simple & Clear)**
```c++
#include <bits/stdc++.h>
using namespace std;

void rotate(vector<int>& nums, int k) {
    int n = nums.size();
    k = k % n;  // handle case when k > n
    vector<int> temp(n);

    for (int i = 0; i < n; i++) {
        temp[(i + k) % n] = nums[i];
    }
    nums = temp;  // copy back to original
}

int main() {
    vector<int> nums = {1, 2, 3, 4, 5, 6, 7};
    int k = 3;
    rotate(nums, k);
    for (int num : nums) cout << num << " ";
}

```

###### ⚙️ **Approach 2: In-place (Optimal O(1) Space)**

This uses the **reversal algorithm** — no extra space needed.

```c++

void reversePart(vector<int>& nums, int start, int end) {
    while (start < end) {
        swap(nums[start], nums[end]);
        start++;
        end--;
    }
}

void rotate(vector<int>& nums, int k) {
    int n = nums.size();
    k = k % n;

    // Step 1: Reverse entire array
    reversePart(nums, 0, n - 1);
    // Step 2: Reverse first k elements
    reversePart(nums, 0, k - 1);
    // Step 3: Reverse remaining n-k elements
    reversePart(nums, k, n - 1);
}
```
### 🧮 Complexity

|Method|Time|Space|
|---|---|---|
|Extra Array|O(n)|O(n)|
|Reversal (Optimal)|O(n)|O(1)|

