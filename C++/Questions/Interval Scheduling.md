

## *Problem statement*
Given a set of n intervals S = {(starti, endj)|1 ≤ i ≤ n}. Let us assume that we want to find a maximum subset S′ of S such that no pair of intervals in S′ overlaps. Check whether the following algorithm works or not.
## *Approach*
## *Code*
```c++
#include <bits/stdc++.h>
using namespace std;

// Function to find the maximum number of non-overlapping intervals
int maxNonOverlappingIntervals(vector<pair<int, int>> &intervals) {
    // Step 1: Sort by end time
    sort(intervals.begin(), intervals.end(),
         [](pair<int,int> a, pair<int,int> b) {
             return a.second < b.second;
         });

    int count = 0;
    int last_end = INT_MIN;
    // Step 2: Greedily pick intervals
    for (auto interval : intervals) {
        if (interval.first >= last_end) {
            count++;
            last_end = interval.second;
        }
    }
    return count;
}
int main() {
    vector<pair<int, int>> intervals = {{1, 3}, {2, 5}, {4, 6}, {6, 8}};

    cout << "Maximum non-overlapping intervals = "
         << maxNonOverlappingIntervals(intervals) << endl;

    return 0;
}

```


```c++
#include <bits/stdc++.h>
using namespace std;

// Function to select maximum number of non-overlapping classes
int activitySelection(vector<int> &Start, vector<int> &Finish) {
    int n = Start.size();

    // Step 1: Create array of (finish, start) pairs for sorting
    vector<pair<int, int>> activities;
    for (int i = 0; i < n; i++) {
        activities.push_back({Finish[i], Start[i]});
    }

    // Step 2: Sort by finish time
    sort(activities.begin(), activities.end());

    // Step 3: Greedy selection
    int count = 0;
    int last_finish = -1;

    for (int i = 0; i < n; i++) {
        int finish = activities[i].first;
        int start  = activities[i].second;

        if (start >= last_finish) {   // no conflict
            count++;
            last_finish = finish;
        }
    }

    return count;
}

int main() {
    vector<int> Start  = {1, 3, 0, 5, 8, 5};
    vector<int> Finish = {2, 4, 6, 7, 9, 9};

    cout << "Maximum number of non-overlapping classes = "
         << activitySelection(Start, Finish) << endl;

    return 0;
}
```