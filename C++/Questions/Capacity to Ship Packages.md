

## *Problem statement*
http://leetcode.com/problems/capacity-to-ship-packages-within-d-days/submissions/1825240103/
## *Approach*
 🔴 Problems in this function:
1. **The logic to count days is wrong.**
    - You only increment `countdays` when `cargo == weight`, but it’s possible to exceed the limit (`cargo + weights[i] > weight`) which should mean: start a new day.
    - Also, at the end, you don’t count the last day.
2. **The return type is `int`**, but it should be **`bool`** because it’s a yes/no question — “can we ship within `days`?”
🔴 Problems:
3. The search range (`low` to `high`) is **wrong**.
    - `low` should start from the **maximum single package weight** (`max(weights)`),  
        because ship capacity can’t be smaller than the heaviest item.
    - `high` should be the **sum of all weights**, because in the worst case, you ship all in one day.
4. The helper function name doesn’t match (`canship` vs `canShip`).
---
## *Code*
```cpp
class Solution {
public:
    bool canShip(vector<int>& weights, int days, int capacity) {
        int current = 0;
        int neededDays = 1;

        for (int w : weights) {
            if (w > capacity) return false;

            if (current + w > capacity) {
                neededDays++;
                current = 0;
            }
            current += w;
        }

        return neededDays <= days;
    }

    int shipWithinDays(vector<int>& weights, int days) {
        int low = *max_element(weights.begin(), weights.end());
        int high = accumulate(weights.begin(), weights.end(), 0);
        int ans = high;

        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (canShip(weights, days, mid)) {
                ans = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        return ans;
    }
};
```
