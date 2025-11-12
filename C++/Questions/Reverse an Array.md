

## *Problem statement*
https://takeuforward.org/plus/dsa/problems/reverse-an-array
## *Approach*

## *Code*
```cpp
class Solution{
public:
    void reverse(int arr[], int n){
        if(n <= 1){
            return;
        }
        swap(arr[0], arr[n-1]);
        reverse(arr+1, n-2);  // Should be n-2, not n-1
    }
};
```


