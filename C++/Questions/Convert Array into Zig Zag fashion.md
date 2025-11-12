

## *Problem statement*
https://www.geeksforgeeks.org/problems/convert-array-into-zig-zag-fashion1638/1
## *Approach*

## *Code*
```c++
class Solution {
  public:
    void zigZag(vector<int> &arr) {
        // code here
        int n=arr.size();
        for(int i=1;i<n;i+=2){
            if(i>0 && arr[i-1]>arr[i]){
                swap(arr[i-1],arr[i]);
            }
            if(i<n-1 && arr[i+1]>arr[i]){
                swap(arr[i+1],arr[i]);
            }
        }
    }
};
```


