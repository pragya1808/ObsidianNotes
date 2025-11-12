

## *Problem statement*

## *Approach*
![[Pasted image 20250716170244.png]]
![[Pasted image 20250716170217.png]]
## *Code*
1. 
```cpp
#include<queue>
class Solution {
public:
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        priority_queue<pair<int,int>>maxHeap;
        for(int i=0;i<arr.size();i++){
            maxHeap.push({abs(arr[i]-x),arr[i]});
            if(maxHeap.size()>k){
                maxHeap.pop();
            }
        }
        vector<int>res;
        while (!maxHeap.empty()) {
        res.push_back(maxHeap.top().second);
        maxHeap.pop();
       }
         sort(res.begin(), res.end()); // final result must be in ascending order
    return res;
    }
};
```
better solution-
2. 
```cpp
class Solution {
public:
    //array i sorted
    vector<int>twoPointer(vector<int>& arr, int k, int x){
        int end=arr.size()-1;
        int start=0;
        vector<int>ans;
        while(end-start>=k){
            if(abs(arr[start]-x)>abs(arr[end]-x)){
                start++;
            }else{
                end--;
            }
        }
        for(int i = start; i <= end; i++) {
            ans.push_back(arr[i]);
        }
        return ans;
    }
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        return twoPointer(arr,k,x);
    }
};
```



