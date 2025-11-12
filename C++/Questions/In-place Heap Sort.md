

## *Problem statement*
https://www.geeksforgeeks.org/problems/heap-sort/1
## *Approach*
https://chatgpt.com/share/68769ae5-f9d0-8011-a7fe-39fe6a95b86b
## *Code*
```c++
class Solution {
  public:
    // Function to sort an array using Heap Sort.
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

void heapSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = n -1; i >= 0; i--) heapify(arr, n, i);//building max heap
    for (int i = n - 1; i > 0; i--) {
        swap(arr[0], arr[i]);//sorting in ascending order
        heapify(arr, i, 0);
    }
}
};
```


