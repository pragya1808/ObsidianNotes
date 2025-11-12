

## *Problem statement*
https://leetcode.com/problems/koko-eating-bananas/submissions/1824307974/
## *Approach*
**Idea (short):** The minimum eating speed `k` lies between `1` and `max(piles)`. For a candidate speed `k`, compute the total hours needed as `sum( (p + k - 1) / k )` for every pile `p`. If total hours ≤ `h`, `k` is feasible — try smaller `k`. Otherwise raise `k`. Use binary search on `k`.

**Time complexity:** `O(n · log m)` where `n = piles.size()` and `m = max(piles)`.  
**Space complexity:** `O(1)`.
## *Code*
```cpp
class Solution {
public:
    long long hoursNeeded(const vector<int>& piles, long long k) {
        long long hours = 0;
        for (int p : piles) {
            // ceil(p / k) = (p + k - 1) / k
            hours += (p + k - 1) / k;
            // Early exit if hours grows beyond a large value (avoid unnecessary work)
            // but not strictly necessary
        }
        return hours;
    }
    int minEatingSpeed(vector<int>& piles, int h) {
        int lo = 1;
        int hi = 0;
        for (int p : piles) hi = max(hi, p);
        int ans = hi;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2; // candidate speed
            long long needed = hoursNeeded(piles, mid);
            if (needed <= h) {
                ans = mid;        // mid is feasible, try lower
                hi = mid - 1;
            } else {
                lo = mid + 1;     // mid too slow, increase speed
            }
        }
        return ans;
    }
};
```


