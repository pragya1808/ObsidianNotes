

## *Problem statement*
https://www.geeksforgeeks.org/problems/smallest-number-on-left3403/1
## *Approach*

we use a stack and push elements in it starting from index 0, if stack is empty thhat means the NSL at that index is -1. else if the top of stacp is less than the current element that we are at then that is the NSL otherwise if top of stack is greater then pop from stack until the top element becomes smaller 

in nearest smaller to right we will start loop from n-1
in smaaler to left we will start loop from 0
![[Pasted image 20250628142401.png]]
## *Code*
```c++
#include<stack>
class Solution {
  public:
    vector<int> leftSmaller(vector<int> arr) {
        // code here
        int n=arr.size();
        stack<int> a;
        vector<int> res(n);
        for(int i=0;i<n;i++){
            if(a.empty()){
                res[i]=-1;
            }else if(!a.empty() && a.top()<arr[i]){
                res[i]=a.top();
            }else if(!a.empty() && a.top()>=arr[i]){
                while(!a.empty() && a.top()>=arr[i]){
                    a.pop();
                }
                if(a.empty()){
                    res[i]=-1;
                }else{
                    res[i]=a.top();
                }
            }
            a.push(arr[i]);
        }
        return res;
    }
};
```

