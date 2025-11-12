

## *Problem statement*
https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1
## *Approach*
https://www.geeksforgeeks.org/dsa/job-sequencing-problem/
## *Code*
naive(greedy+sorting) (O(n^2))
```c++
#include <bits/stdc++.h>
using namespace std;

vector<int> jobSequencing(vector<int> &deadline, vector<int> &profit) {
    int n = deadline.size();
    int max_deadline = *max_element(deadline.begin(), deadline.end());

    // Pair jobs with profit first for sorting
    vector<pair<int, int>> jobs;
    for (int i = 0; i < n; i++)
        jobs.push_back({profit[i], deadline[i]});

    // Sort jobs by descending profit
    sort(jobs.begin(), jobs.end(), greater<pair<int,int>>());

    vector<int> slot(max_deadline + 1, 0); // 1-based indexing
    int count = 0, total_profit = 0;
    for (int i = 0; i < n; i++) {
        int job_deadline = jobs[i].second;
        // Find the latest available slot before deadline
        for (int j = job_deadline; j >= 1; j--) {
            if (slot[j] == 0) {
                slot[j] = 1;
                count++;
                total_profit += jobs[i].first;
                break;
            }
        }
    }
    return {count, total_profit};
}
```

optimised approach (greedy+heaps+sorting) (O(nlogn))
```c++
class Solution {
  public:
    vector<int> jobSequencing(vector<int> &deadline, vector<int> &profit) {
        // code here
        int n=deadline.size();
        vector<int>ans={0,0};
        // pair the profit and deadline of all the jos together
        vector<pair<int, int>> jobs;
        for (int i = 0; i < n; i++) {
            jobs.push_back({deadline[i], profit[i]});
        }
        // sort the jobs based on deadline
        // in ascending order
        sort(jobs.begin(), jobs.end());
        // to maintain the scheduled jobs based on profit
        priority_queue<int, vector<int>, greater<int>> pq;
        for (const auto &job : jobs) {
           // if job can be scheduled within its deadline
           if (job.first > pq.size())
               pq.push(job.second); 
           // Replace the job with the lowest profit
           else if (!pq.empty() && pq.top() < job.second) {
               pq.pop();
               pq.push(job.second);
           }
        }
        while (!pq.empty()) {
           ans[1] += pq.top();
           pq.pop();
           ans[0]++;
        }
        return ans;
    }
};
```

