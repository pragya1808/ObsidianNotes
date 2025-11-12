

## *Problem statement*
https://leetcode.com/problems/top-k-frequent-elements/description/
## *Approach*
![[Pasted image 20250716174937.png]]
![[Pasted image 20250716181112.png]]
![[Pasted image 20250716181149.png]]

## *Code*
```cpp
#include<unordered_map>
#include<queue>
class Solution {
public:
    vector<int> topKFrequent(vector<int>& arr, int k) {
        unordered_map<int,int>map;
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        for(int i=0;i<arr.size();i++){
            // if(map.find(arr[i])!=map.end()){//key exists
            //     map[arr[i]]++;
            // }else{
            //     map[arr[i]]=1;
            // }
            map[arr[i]]++;
        }
        for (auto& it : map) {
            pq.push({it.second, it.first});  // {frequency, value}
            if (pq.size() > k) {
                pq.pop();
            }
        }
        vector<int>ans;
        while(!pq.empty()){
            ans.push_back(pq.top().second);
            pq.pop();
        }
        return ans;
    }
};
```

