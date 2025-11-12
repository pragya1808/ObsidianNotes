

## *Problem statement*
https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k3101/1
## *Approach*
https://www.youtube.com/watch?v=xFJXtB5vSmM&list=PL_z_8CaSLPWeM8BDJmIYDaoQ5zuwyxnfj&index=6
## *Code*
```c++
#include<queue>
class Solution {
  public:
    vector<int> maxOfSubarrays(vector<int>& arr, int k) {
        // code here
        deque<int>q;
        int i=0,j=0;
        vector<int>ans;
        while(j<arr.size()){
            while(!q.empty() && q.back()<arr[j]){
                q.pop_back();
            }
            q.push_back(arr[j]);
            if(j-i+1<k){
                j++;
            }else if(j-i+1==k){
                ans.push_back(q.front());
                if(q.front()==arr[i]){
                    q.pop_front();
                }
                i++;
                j++;
            }
        }
        return ans;
    }
}; 
```


