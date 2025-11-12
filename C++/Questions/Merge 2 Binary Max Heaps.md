

## *Problem statement*

## *Approach*
###### ✅ Why Start at `n/2 - 1`?
Because:
- **Leaf nodes already satisfy** the heap property (no children to compare with).
- We only need to **heapify non-leaf nodes**.
- The last non-leaf node is at index `n/2 - 1`.
## *Code*
```c++
class Solution {
  public:
  
    void heapify(vector<int>& arr, int n, int i) {
        int largest = i;
        int l = 2 * i + 1;
        int r = 2 * i + 2;

        if (l < n && arr[l] > arr[largest]) largest = l;
        if (r < n && arr[r] > arr[largest]) largest = r;

        if (largest != i) {
            swap(arr[i], arr[largest]);
            heapify(arr, n, largest);
        }
    }
    vector<int> mergeHeaps(vector<int>& a, vector<int>& b, int n, int m) {
        // Step 1: Merge both arrays
        vector<int> merged = a;
        merged.insert(merged.end(), b.begin(), b.end());

        // Step 2: Build Max Heap
        int size = merged.size();
        for (int i = size / 2 - 1; i >= 0; i--) {
            heapify(merged, size, i);
        }

        return merged;
    }
        
};
```


