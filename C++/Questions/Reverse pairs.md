

## *Problem statement*
https://leetcode.com/problems/reverse-pairs/submissions/1810329541/
## *Approach*
https://chatgpt.com/share/68fb7818-a174-8011-8262-c8c82c891a9e
## *Code*
```cpp
class Solution {
public:
    int mergeAndCount(vector<int>& arr, int left, int mid, int right) {
        int count = 0;
        int j = mid + 1;

        // Step 1: Count reverse pairs
        for (int i = left; i <= mid; i++) {
            while (j <= right && (long long)arr[i] > 2LL * arr[j]) {
                j++;
            }
            count += (j - (mid + 1));
        }

        // Step 2: Merge the two sorted halves
        vector<int> temp;
        int i = left;
        j = mid + 1;

        while (i <= mid && j <= right) {
            if (arr[i] <= arr[j])
                temp.push_back(arr[i++]);
            else
                temp.push_back(arr[j++]);
        }
        while (i <= mid) temp.push_back(arr[i++]);
        while (j <= right) temp.push_back(arr[j++]);

        // Step 3: Copy back to original array
        for (int i = left; i <= right; i++) {
            arr[i] = temp[i - left];
        }

        return count;
    }

    int mergeSortAndCount(vector<int>& arr, int left, int right) {
        if (left >= right) return 0;
        int mid = left + (right - left) / 2;
        int count = 0;
        count += mergeSortAndCount(arr, left, mid);
        count += mergeSortAndCount(arr, mid + 1, right);
        count += mergeAndCount(arr, left, mid, right);
        return count;
    }

    int reversePairs(vector<int>& nums) {
        return mergeSortAndCount(nums, 0, nums.size() - 1);
    }
};
```


