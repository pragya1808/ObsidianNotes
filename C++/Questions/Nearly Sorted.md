

## *Problem statement*

## *Approach*
https://www.youtube.com/watch?v=dYfM6J1y0mU&list=PL_z_8CaSLPWdtY9W22VjnPxG30CXNZpI9&index=4
![[Pasted image 20250716160905.png]]

## *Code*
```c++
#include <iostream>
#include <queue>
#include <vector>
#include <functional>

using namespace std;
class Solution {
  public:
    void nearlySorted(vector<int>& arr, int k) {
        int m=0;
        priority_queue<int, vector<int>, greater<int>> minHeap;
        for(int i=0;i<arr.size();i++){
            minHeap.push(arr[i]);
            if(minHeap.size()>k){
                arr[m++]=minHeap.top();
                minHeap.pop();
            }
        }
        while(!minHeap.empty()){
            arr[m++]=minHeap.top();
            minHeap.pop();
        }
    }
};
```


