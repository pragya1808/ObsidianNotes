

## *Problem statement*

## *Approach*
https://chatgpt.com/share/68aabad0-a0a4-8011-82e3-43f3e10455fb

We can solve this problem by making a small change to Quick Sort. Let us assume that we pick the last element as the pivot, say it is a nut. Compare the nut with only bolts as we walk down the array. This will partition the array for the bolts. Every bolt less than the partition nut will be on the left. And every bolt greater than the partition nut will be on the right. While traversing down the list, find the matching bolt for the partition nut. Now we do the partition again using the matching bolt. As a result, all the nuts less than the matching bolt will be on the left side and all the nuts greater than the matching bolt will be on the right side. Recursively call on the left and right arrays.
## *Code*
```c++
class Solution {
public:
    // Partition function
    int partition(char arr[], int low, int high, char pivot) {
        int i = low;
        for (int j = low; j < high; j++) {
            if (arr[j] < pivot) {
                swap(arr[i], arr[j]);
                i++;
            } else if (arr[j] == pivot) {
                swap(arr[j], arr[high]);
                j--; // recheck swapped element
            }
        }
        swap(arr[i], arr[high]);
        return i;
    } 
    // QuickSort based matching
    void quickSort(char nuts[], char bolts[], int low, int high) {
        if (low < high) {
            // Choose last nut as pivot & partition bolts
            int pivotIndex = partition(bolts, low, high, nuts[high]);

            // Now use matched bolt as pivot to partition nuts
            partition(nuts, low, high, bolts[pivotIndex]);

            // Recurse left and right
            quickSort(nuts, bolts, low, pivotIndex - 1);
            quickSort(nuts, bolts, pivotIndex + 1, high);
        }
    }  
    void matchPairs(int n, char nuts[], char bolts[]) {
        quickSort(nuts, bolts, 0, n - 1);
    }
};

```


