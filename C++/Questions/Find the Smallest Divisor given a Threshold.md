

## *Problem statement*
https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/description/
## *Approach*
But that’s not what the problem asks.
We don’t want to **minimize the difference** between `sum` and `threshold` —  
We want to find the **smallest divisor** such that:
![[Pasted image 20251109122059.png]]

So, instead of minimizing the difference, you should:
- If `sum <= threshold`: divisor works → try smaller divisor (`high = mid - 1`)
- Else: divisor too small → try larger divisor (`low = mid + 1`)

3. **`maxsum` variable not needed**
You don’t need to track `maxsum` or use `abs(sum - threshold)` at all.
Just maintain an answer `ans` and update it when you find a valid divisor.
## *Code*
```cpp
class Solution {
public:
    int smallestDivisor(vector<int>& nums, int threshold) {
        int low = 1;
        int high = *max_element(nums.begin(), nums.end());
        int ans = high;

        while (low <= high) {
            int mid = low + (high - low) / 2;
            int sum = 0;

            // Compute sum of ceil(nums[i] / mid)
            for (int i = 0; i < nums.size(); i++) {
                sum += (nums[i] + mid - 1) / mid;
            }

            if (sum <= threshold) {
                ans = mid;         // mid works, try smaller divisor
                high = mid - 1;
            } else {
                low = mid + 1;     // sum too large, need bigger divisor
            }
        }

        return ans;
    }
};
```



