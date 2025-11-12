

## *Problem statement*
https://leetcode.com/problems/sort-array-by-increasing-frequency/submissions/1700077938/
## *Approach*
![[Pasted image 20250716184128.png]]

## *Code*
```cpp
#include<unordered_map>
#include<queue>
struct Compare {
    bool operator()(pair<int, int>& a, pair<int, int>& b) {
        // If frequency is equal, higher number comes first
        if (a.first == b.first)
            return a.second < b.second; // Max value first
        return a.first > b.first; // Min frequency first
    }
};
class Solution {
public:
    vector<int> frequencySort(vector<int>& nums) {
        unordered_map<int,int>freq;
        priority_queue<pair<int,int>,vector<pair<int,int>>, Compare>pq;
        for(int i=0;i<nums.size();i++){
            freq[nums[i]]++;
        }
        for(auto &it:freq){
            pq.push({it.second,it.first});
        }
        vector<int>ans;
        while(!pq.empty()){
            int count=pq.top().first;
            while(count>0){
                ans.push_back(pq.top().second);
                count--;
            }
            pq.pop();
        }
        return ans;
    }
};
```


