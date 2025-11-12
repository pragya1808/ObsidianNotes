

## *Problem statement*
https://leetcode.com/problems/merge-intervals/description/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {

        sort(intervals.begin(), intervals.end(),
             [](const vector<int>& a, const vector<int>& b) {
                 return a[0] < b[0];
             });

        int index = 0;
        for (int i = 1; i < intervals.size(); i++) {
            if (intervals[i][0] <= intervals[index][1]) {
                intervals[index][1] = max(intervals[index][1], intervals[i][1]);
            } else {
                intervals[++index] = intervals[i];
            }
        }
        intervals.resize(index + 1);
        return intervals;
    }
};
```

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
    // Step 1: Sort intervals by start time
    sort(intervals.begin(), intervals.end());
    
    vector<vector<int>> merged;
    
    for (auto interval : intervals) {
        // if merged is empty or no overlap
        if (merged.empty() || merged.back()[1] < interval[0]) {
            merged.push_back(interval);
        } 
        else {
            // overlap: merge by updating the end
            merged.back()[1] = max(merged.back()[1], interval[1]);
        }
    }
    
    return merged;
    }
};
```


