

## *Problem statement*

## *Approach*
first approach: time complexity O(n)
👉 Key Idea:
- Since every number in `arr` is between `0` and `n-1` (assumption required for this trick), you can use the **array itself as a frequency counter**.
- `% n` is used to get the "original value" at `arr[i]`, even though `arr[i]` may have been increased earlier.
What happens:
- Each time a value `x` occurs, you add `n` at index `x`.
- So effectively, `arr[x] / n` tells how many times `x` appeared.
https://www.geeksforgeeks.org/dsa/duplicates-array-using-o1-extra-space-set-2/


second approach:
[[In-place Heap Sort]] with this time complexity will be O(nlogn)
then if `i==i+1` thene duplicates exist
## *Code*
by approach1:
```c++
// C++ code to find duplicates in an array
// in O(1) space

#include <bits/stdc++.h>
using namespace std;

vector<int> findDuplicates(vector<int> &arr) {
    int n = arr.size();
    // First check all the values that are
    // present in an array then go to that
    // values as indexes and increment by
    // the size of array
    for (int i = 0; i < n; i++) {   
        int index = arr[i] % n;
        arr[index] += n;
    }
    // Now check which value exists more
    // than once by dividing with the size
    // of array
    vector<int> result;
    for (int i = 0; i < n; i++) {
      
        if ((arr[i] / n) >= 2)
            result.push_back(i);
    }
    return result;
}
int main() { 
    vector<int> arr = {2, 3, 1, 2, 3, 1, 6};
    vector<int> duplicates = findDuplicates(arr);
    for (int element : duplicates) {
        cout << element << " ";
    }
    return 0;
}
```
by approach 2:
![[Pasted image 20250824001256.png]]

