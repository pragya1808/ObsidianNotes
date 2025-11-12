

## *Problem statement*
```
You are given with an integer k and an array of integers that contain numbers in random order. Write a program to find k smallest numbers from given array. You need to save them in an array and return it.  
1. Time complexity should be O(n * logk) and space complexity should not be more than O(k).
2. Order of elements in the output is not important.
```

## *Approach*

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
    int kSmallest(vector<int> &arr, int k) {
        priority_queue<int> maxHeap;
        for(int i=0;i<arr.size();i++){
            maxHeap.push(arr[i]);
            if(maxHeap.size()>k){
                maxHeap.pop();
            }
        }
        vector<int>res;
        while(!pq.empty()){
            res.push_back(maxHeap.top());
            maxHeap.pop();
        }
        return res;
    }
};
```




