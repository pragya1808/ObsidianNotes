

## *Problem statement*
https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1
## *Approach*
![[Pasted image 20250615165314.png]]
## *Code*
```c++
class Solution {
  public:
    
    bool helper(vector<int>&arr,int index){
        if(index>=arr.size()-1){
            return true;
        }
        if(arr[index+1]<arr[index]){
            return false;
        }
        return helper(arr,index+1);
    }
    bool arraySortedOrNot(vector<int>& arr) {
        
        return helper(arr,0);
        
    }
};
```


