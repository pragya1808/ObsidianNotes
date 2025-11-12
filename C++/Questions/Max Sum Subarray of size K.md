

## *Problem statement*
https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1
## *Approach*

## *Code*
```c++
#include <climits>
using namespace std;

class Solution {
  public:
    int maximumSumSubarray(vector<int>& arr, int k) {
        int i = 0, j = 0;
        int sum = 0, maxSum = INT_MIN;

        while (j < arr.size()) {
            sum += arr[j];

            // Check if window size is less than k
            //if (j - i + 1 < k) {
                
           // }
            // When window size is exactly k
            else if (j - i + 1 == k) {
                maxSum = max(maxSum, sum);

                // Slide the window
                sum -= arr[i];
                i++;
                
            }
            j++;
        }
        return maxSum;
    }
};

```


