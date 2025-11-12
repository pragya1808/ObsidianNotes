

## *Problem statement*
https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/description/
## *Approach*
- ![[Pasted image 20250723235540.png]]
## *Code*
```cpp
#include <climits>
#include <unordered_set>
class Solution {
public:
    long long maximumSubarraySum(vector<int>& arr, int k) {
        long long mx=INT_MIN;
        unordered_set<int>s;
        int i=0,j=0;
        long long sum=0;
        while(j<arr.size()){
            // If current element already in set, shrink window from left
            //until we lose that element
            while(s.find(arr[j])!=s.end()){
                s.erase(arr[i]);
                sum-=arr[i];
                i++;
            }
            s.insert(arr[j]);
            sum+=arr[j];
            // If window size becomes k
            if (j - i + 1 == k) {
                mx = max(mx,sum);
                // Shrink from left to slide the window
                s.erase(arr[i]);
                sum -= arr[i];
                i++;
            }
            j++;
        }
        return mx == INT_MIN ? 0 : mx;   
    }
};
```


