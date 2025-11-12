

## *Problem statement*
https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1
## *Approach*
![[Pasted image 20250627183006.png]]
![[Pasted image 20250627184250.png]]

## *Code*
```c++
#include<stack>
class Solution {
  public:
    vector<int> nextLargerElement(vector<int>& arr) {
        // code here
        stack<int> a;
        int n=arr.size();
        vector<int>res(n);
        for(int i=n-1;i>=0;i--){
            if(a.empty()){
                res[i]=-1;
            }
            else if(!a.empty() && a.top()>arr[i]){
                res[i]=a.top();
            }else if(!a.empty() && a.top()<=arr[i]){
                while(!a.empty() && a.top()<=arr[i]){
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


