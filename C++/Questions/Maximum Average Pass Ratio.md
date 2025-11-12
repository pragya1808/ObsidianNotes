

## *Problem statement*
https://leetcode.com/problems/maximum-average-pass-ratio/description/?envType=daily-question&envId=2025-09-01
## *Approach*
https://chatgpt.com/share/68b51777-83e8-8011-bed4-16b5540413c1
## *Code*
```cpp
#include<queue>
class Solution {
public:
    double gain(int pass,int total){
        return (double)(pass + 1) / (total + 1) - (double)pass / total;
    }
    double maxAverageRatio(vector<vector<int>>& classes, int extraStudents) {
        priority_queue<pair<double,pair<int,int>>>pq;
        for(int i=0;i<classes.size();i++){
            int pass=classes[i][0];
            int total=classes[i][1];
            pq.push({gain(pass,total),{pass,total}});
        }
        while(extraStudents--){
            pair<double,pair<int,int>> top=pq.top();
            pq.pop();
            int pas = top.second.first;
            int tot = top.second.second;
            pas++;
            tot++;
            pq.push({gain(pas, tot), {pas, tot}});
        }
        double result = 0.0;
        while (!pq.empty()) {
            auto cur = pq.top(); 
            pq.pop();
            result += (double)cur.second.first / cur.second.second;
        }
        return result / classes.size();
    }
};
```

