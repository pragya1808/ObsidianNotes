

## *Problem statement*
https://leetcode.com/problems/3sum-closest/description/
## *Approach*
[[3Sum]]
## *Code*

```c++
int threeSumClosest(vector<int>& arr, int target) {
    sort(arr.begin(), arr.end()); // Sort first
    int n = arr.size();
    int result = arr[0] + arr[1] + arr[2];  // Now it's safe

    for (int i = 0; i < n - 2; i++) {
        int left = i + 1;
        int right = n - 1;

        while (left < right) {
            int sum = arr[i] + arr[left] + arr[right];

            // If current sum is closer, update result
            if (abs(target - sum) < abs(target - result)) {
                result = sum;
            }

            // Move pointers
            if (sum > target) {
                right--;
            } else if (sum < target) {
                left++;
            } else {
                // Perfect match
                return target;
            }
        }
    }
    return result;
}

```

