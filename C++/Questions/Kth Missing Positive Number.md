

## *Problem statement*
https://leetcode.com/problems/kth-missing-positive-number/submissions/1825268132/
## *Approach*
![[Pasted image 20251109220849.png]]
![[Pasted image 20251109220901.png]]

## *Code*
```cpp
class Solution {
public:
    int findKthPositive(vector<int>& arr, int k) {
        int left = 0, right = arr.size() - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            int missing = arr[mid] - (mid + 1);
            
            if (missing < k)
                left = mid + 1;
            else
                right = mid - 1;
        }
        
        return left + k;
    }
};
```


