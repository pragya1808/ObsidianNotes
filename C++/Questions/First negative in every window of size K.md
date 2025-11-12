

## *Problem statement*
https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1
## *Approach*

## *Code*
```c++
#include <queue>
class Solution {
  public:
    vector<int> firstNegInt(vector<int>& arr, int k) {
        deque<int> dq;
        vector<int> res;
        int i = 0, j = 0;
        while (j < arr.size()) {
            if (arr[j] < 0) {
                dq.push_back(arr[j]);
            }
            if (j - i + 1 < k) {
                j++;
            } else if (j - i + 1 == k) {
                // Window hit size k
                int num = dq.empty() ? 0 : dq.front();
                res.push_back(num);
                if (!dq.empty() && arr[i] == dq.front()) {
                    dq.pop_front();
                }
                i++;
                j++;
            }
        }
        return res;
    }
};
```


