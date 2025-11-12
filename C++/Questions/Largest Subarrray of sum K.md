

## *Problem statement*
https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1
## *Approach*
https://www.youtube.com/watch?v=TfQPoaRDeMQ&list=PL_z_8CaSLPWeM8BDJmIYDaoQ5zuwyxnfj&index=8

https://chatgpt.com/share/6887c2e2-7b60-8011-b5ea-728c92b7c0f8
### 🧠 Key Idea:

We use:

- `sum`: to store the cumulative (prefix) sum.
    
- `prefixIndex`: a hashmap to remember **when we first saw a particular sum**.
    

Why?  
If at some index `i`, the total sum so far is `sum`, and we know that `sum - k` occurred at index `j`, then:

> Subarray from index `j+1` to `i` adds up to exactly `k`.
## *Code*
handles both positive and negative
```c++
int longestSubarray(vector<int>& arr, int k) {
    unordered_map<int, int> prefixIndex;  // sum -> first index where this sum appeared
    int sum = 0;
    int longest = 0;
    for (int i = 0; i < arr.size(); i++) {
        sum += arr[i];  // compute running sum
        if (sum == k) {
            longest = i + 1;  // from index 0 to i
        }
        // check if (sum - k) was seen before
        if (prefixIndex.find(sum - k) != prefixIndex.end()) {
            int len = i - prefixIndex[sum - k];
            longest = max(longest, len);
        }
        // store the first occurrence of sum only
        if (prefixIndex.find(sum) == prefixIndex.end()) {
            prefixIndex[sum] = i;
        }
    }
    return longest;
}
```
handles only positive:
```cpp
#include <vector>
#include <deque>
using namespace std;

class Solution {
  public:
    int longestSubarray(vector<int>& arr, int k) {
        int longest = 0;
        int sum = 0;
        int i = 0, j = 0;
        
        while (j < arr.size()) {
            sum += arr[j];
            
            while (sum > k && i <= j) {
                sum -= arr[i];
                i++;
            }
            
            if (sum == k) {
                longest = max(longest, j - i + 1);
            }

            j++;
        }

        return longest;
    }
};

```
