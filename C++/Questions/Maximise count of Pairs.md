

## *Problem statement*
Given two [arrays](https://www.geeksforgeeks.org/introduction-to-arrays/) **arr1[]** and **arr2[]** of lengths **N** and **M** respectively, the task is to find the maximum number of pairs **(i, j)** such that **2 * arr1[i] ≤ arr2[j]** (**1 ≤ i ≤ N** and **1 ≤ j ≤ M**).
**Note:** Any array element can be part of a single pair.
https://www.geeksforgeeks.org/dsa/maximize-count-of-pairs-i-j-from-two-arrays-having-element-from-first-array-not-exceeding-that-from-second-array/
## *Approach*
https://www.geeksforgeeks.org/dsa/maximize-count-of-pairs-i-j-from-two-arrays-having-element-from-first-array-not-exceeding-that-from-second-array/
## *Code*
```c++
// C++ program for the above approach

#include <bits/stdc++.h>
using namespace std;

// Function to return the maximum
// number of required pairs
int numberOfPairs(int arr1[], int n,
                  int arr2[], int m)
{

    // Max Heap to add values of arar2[]
    priority_queue<int> pq;
    int i, j;

    // Sort the array arr1[]
    sort(arr1, arr1 + n);

    // Push all arr2[] into Max Heap
    for (j = 0; j < m; j++) {
        pq.push(arr2[j]);
    }

    // Initialize the ans
    int ans = 0;

    // Traverse the arr1[] in
    // decreasing order
    for (i = n - 1; i >= 0; i--) {

        // Remove element until a
        // required pair is found
        if (pq.top() >= 2 * arr1[i]) {
            ans++;
          
            pq.pop();
        }
    }

    // Return maximum number of pairs
    return ans;
}

// Driver Code
int main()
{
    // Given arrays
    int arr1[] = { 3, 1, 2 };
    int arr2[] = { 3, 4, 2, 1 };

    int N = sizeof(arr1) / sizeof(arr1[0]);
    int M = sizeof(arr2) / sizeof(arr2[0]);

    // Function Call
    cout << numberOfPairs(arr1, N,
                          arr2, M);
    return 0;
}
```
