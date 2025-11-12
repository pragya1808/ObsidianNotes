

## *Problem statement*
https://www.geeksforgeeks.org/problems/kth-smallest-element5635/1
## *Approach*
default priority queue is max heap for min heap we need to specially declare in the below format
## *Code*
```c++
// User function template for C++
#include <iostream>
#include <queue>
#include <vector>

using namespace std;
class Solution {
  public:
    // arr : given array
    // k : find kth smallest element and return using this function
    int kthSmallest(vector<int> &arr, int k) {
        priority_queue<int> maxHeap;
        for(int i=0;i<arr.size();i++){
            maxHeap.push(arr[i]);
            if(maxHeap.size()>k){
                maxHeap.pop();
            }
        }
        return maxHeap.top();
    }
};
```



